---
layout: post
title:  "Shrinking Ruby Memory Part 3: Line Numbers"
date:   2026-12-30 11:00:00 +0100
categories: ruby performance
published: true
---

[In the previous post](/ruby/performance/2026/12/26/shrinking-memory-iseq-constant-body.html) I covered how I reduced the size
of the main Instruction Sequence (ISeq) structure: `rb_iseq_constant_body`.
But as I mentioned, this is just the "parent" struct. A lot of data is stored in side buffers. Now that the body struct
was noticeably smaller, thinning it further wasn't necessarily what would give me the biggest bang for my buck, hence I started
looking at these child buffers.

![](/assets/articles/iseq-memory/iseq-memory-by-buffer.svg)

## Word Size Bytecode

Seeing `iseq_encoded` at the top of the chart wasn't too much of a surprise, given how it is laid out.
The Ruby Virtual Machine (also known as YARV) uses word-aligned, variable-length bytecode.
This means every instruction (opcode) and every operand (instruction argument) is the size of a machine word, which on modern computers means 64 bits (or 8 bytes).

Given how many instructions even a simple piece of code can generate, that can add up quickly.
For instance, a script as simple as `["a", "b", "c"].join`:

```ruby
>> puts RubyVM::InstructionSequence.compile('["a", "b", "c"].join').disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,20)>
0000 dupchilledstring                       "a"                       (   1)[Li]
0002 dupchilledstring                       "b"
0004 dupchilledstring                       "c"
0006 newarray                               3
0008 opt_send_without_block                 <calldata!mid:join, argc:0, ARGS_SIMPLE>
0010 leave
```

The numbers shown on the left are the instruction offsets.
In this case, the `leave` instruction is at offset 10.
Each YARV instruction takes a defined number of operands. As of today, the largest opcodes take 3 operands,
but that's just the state of things. We could very well introduce larger ones in the future.

Since the `leave` instruction doesn't take any arguments, we can deduce that for this ISeq, the `iseq_encoded` buffer is 88 bytes (or actually 96 if we account for the jemalloc slack).

That's the downside of YARV's current bytecode encoding. It's quite memory hungry, especially now that almost every CPU has 64-bit words,
which I believe wasn't so common when YARV was designed.

As an aside, you can often hear rants about how modern software hogs memory, and that "back in my day" it used to be much more nimble.
And while it's true that the hardware constraints of the time likely resulted in more optimization work being performed,
what many people don't necessarily realize is that these old programs would probably use way more memory if they were recompiled to run on 64-bit
CPUs instead of the 32- or even 16-bit architectures they originally ran on.

Think about it, every pointer that used to be 2 or 4 bytes is now 8 bytes, and the same applies to many other types such as `long`, `size_t` etc.
So modern software has to use noticeably more complex designs to store the same data as efficiently as before.
But anyways.

One upside of having word-sized operands is that the bytecode can directly contain object references, like you can see
with the `dupchilledstring` instructions: their operand is the address of a Ruby string in memory.
If the operand size were smaller, it would have to be an offset into a side array.
Having it inline like this results in better data locality. The Virtual Machine doesn't have to look things up in tables elsewhere, which can be slow.

Another upside is that instead of storing the actual opcode, the Ruby VM directly stores the pointer to where the opcode handler is located.
Instead of having to go through a jump table or a `switch/case` to dispatch every instruction, the VM directly jumps to the handler (with a `goto`).
That's what is called [Direct Threading](https://en.wikipedia.org/wiki/Threaded_code#Direct_threading), and it makes the VM noticeably faster.

As always, it's all tradeoffs.
Other popular virtual machines use different encodings.

For instance, CPython uses a fixed-length[^1], 16-bit encoding, with 8 bits used to encode the opcode, and the other 8 bits to be used as the operand.
One instruction uses much less memory, but it is also much more limited in what it can do, so the compiler generates way more of them.

[^1]: To be very pedantic, it can also be considered variable-length in a way, given it has an `EXTENDED_ARG` opcode for when a 1-byte operand would overflow.

It's somewhat similar to the difference between CISC (many specialized instructions) and RISC (few simple instructions) processor architectures.

Another example is HotSpot (the reference Java VM), which is variable-length like YARV, but uses 1-byte opcodes, with operands of 1 to 4 bytes.

All this to say, I briefly considered working on a more compact YARV bytecode, but that wasn't a reasonable endeavor this close to the final release,
as it's a major decision with many ramifications and many different solutions all with their pros and cons.

I do have a few ideas of what we could do though, and that's something I'd like to chat about with other committers and work on in 2027 if I can find the time for it.
I have a day job after all 😂.

Because of that, I decided to leave `iseq_encoded` alone.
Well, almost.

## Insn Info

The next big contributor to ISeq memory was `iseq_insn_info`.
I briefly talked about that structure in the previous post, but to go into a little bit more detail, its purpose is to encode
3 distinct pieces of information for every instruction in `iseq_encoded`:

  - Which line number the instruction maps to (in the source code).
  - Which AST node the instruction maps to.
  - Which tracepoint events the instruction should trigger.

For the line number, this is used when building an exception backtrace.
Ruby checks which instruction the VM is currently executing (the `pc` or program counter), and then looks up the associated line number in `iseq_insn_info`.

AST nodes are similar. They're only used when inspecting a backtrace location, which only a few debugging tools such as `error_highlight` do, so it's not considered a hot path.

Finally, tracepoint events are accessed quite a bit more frequently. When tracing is enabled,
the VM has to check each instruction to know if it should emit a tracepoint event.

For instance, in the disassembly I posted above, you can notice the `(   1)[Li]` marker, which signifies that this instruction should emit a `:line` event for line 1.

So conceptually, `iseq_insn_info` is just three arrays, one for each data type, each as large as there are instructions.

Of course that's not actually how it is encoded. That would be too wasteful.
A single line of code can result in dozens of instructions, so instead each instruction reuses the previous instruction's line number and events, unless they're different.
To look up where a given instruction stores its info, there's a [succinct bitvector](https://en.wikipedia.org/wiki/Succinct_data_structure) (stored in `succ_index_table`).

Even before I got to `iseq_insn_info`,
[Peter Zhu had already optimized its footprint by changing its layout a bit, and also by storing node ids as deltas](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/#instruction-info).
If you haven't read his blog post, I encourage you to, as I'm not going to re-explain it all here. That would be redundant.

At that point, `iseq_insn_info` structs looked like this:

![](/assets/articles/iseq-memory/insn-info-buffer.svg)

## Event Flags

The first thing that jumped out at me when looking at that struct was that `rb_event_flag_t` being 4 bytes seemed like a lot.
After a quick investigation, I found that while there are indeed 25 distinct event flags,
only 12 of them can possibly appear in `iseq_insn_info`. The other ones are either emitted from outside the bytecode (raise, threads, fibers, eval) or internal events for instrumenting the GC or the thread scheduler.
Hence by [just reordering these flags](https://github.com/ruby/ruby/pull/20342), `iseq_insn_info.events` could trivially be reduced to just 2 bytes.

In theory, since some flags are mutually exclusive, it would have been possible to make a bigger change to encode the flags in just one byte,
but I preferred not to complexify the code unless I was sure it was needed.

By itself this change didn't save any memory, as the two bytes did turn into padding, so now I had to look at the `line_no` field.

## Line Deltas

My first reaction was that a 4-byte `int` for line numbers seemed excessive.
Of course [Ruby is specified to be able to support very large source files](https://bugs.ruby-lang.org/issues/20488),
but a single ISeq spanning millions of lines isn't something we'd normally expect, so we could at least optimistically optimize for a more reasonable number.

Also, the ISeq already records its start line in `rb_iseq_constant_body.location.first_lineno`, the same value you can query from Ruby via the `source_location` method.
If instead of storing absolute line numbers, we only stored the delta from `location.first_lineno`,
surely in the overwhelming majority of cases, we'd fit in just one or perhaps two bytes.

If `line_no` and `events` could fit in 2 bytes each, then it would translate into real memory savings,
but before building anything, I checked how many ISeqs in the Intercom corpus would not qualify:

![](/assets/articles/iseq-memory/line-delta-distribution.svg)

Seeing 6 ISeqs not fitting in 2 bytes didn't surprise me too much. I expected it from large gems using code generators [like the `aws-sdk` gems](https://github.com/aws/aws-sdk-ruby/blob/111757d79ea8e9ca23590c54074de12ce74c7a10/gems/aws-sdk-ec2/lib/aws-sdk-ec2/types.rb).
But it really isn't a big deal, because these are fairly rare, and also because they're all "script" or "class body" ISeqs, meaning they are executed once and then garbage collected[^2].

[^2]: Well, except in some cases, but that will be the topic of a future post.

## Negative Deltas

What I definitely didn't expect was that some ISeqs had negative line deltas.
Surely `first_lineno` had to be the first line of an ISeq.

Ultimately that wasn't a massive problem, but the mere possibility of it meant that I had to either store these deltas as signed numbers,
hence losing almost half of the field capacity to handle edge cases, or deoptimize when encountering negative deltas.

After investigating these cases, most appeared to be pretty obvious compiler bugs, so [I directly fixed them](https://github.com/ruby/ruby/pull/20411).
However, there was one case that had [an associated test introduced by Nobu in 2013](https://github.com/ruby/ruby/commit/5cda4e90714fedc78abb0426c2ab932bf113fb2d):

```ruby
block = ->(
  a = 1,
  b = "2" + 3
) do # line 4 is here
  :noop
end
p block.source_location.last # => 4
block.call # TypeError lambda.rb:3
```

My personal opinion was that it was pretty clearly a bug, but it had been deliberately implemented that way and covered by a test.
I wasn't sure whether I could change it.

When this happens, the procedure is to [open a bug report and to get Matz's opinion](https://bugs.ruby-lang.org/issues/22709), which can take time.
In that case there was a developer meeting scheduled for the following week, a bit too long given the timeline[^3].

[^3]: Ultimately, Matz agreed it was a bug, so I fixed it, and as far as I know, it's no longer possible for an opcode to have a negative line delta.

This issue was a bit annoying, but not a total deal breaker. Whatever optimization I'd make would need to be able to fall back to supporting the whole `int` range anyway,
so I continued to pursue this without waiting for Matz's call.

## Smuggling Data in Opcodes

At first I was planning to just have two versions of `iseq_insn_info`, one for the common case using smaller line deltas, and when not possible, just deoptimize to the pre-existing layout.
That would have meant a significant amount of extra complexity in the code, a few more conditionals here and there, but given this information is mostly only queried from cold paths
such as when building a backtrace, it would have been acceptable.

But having previously explored the idea of making the bytecode encoding more compact, it got me thinking.
If every instruction has a `line_no` and an `events`, why not store that directly in the instruction itself?

As I mentioned, I wasn't willing to consider a new bytecode encoding so late in Ruby 4.1's release cycle.
However, making use of the wasted space in the current bytecode was much less of a concern to me.

As of today, there are only 113 distinct instructions supported by the virtual machine (or ~260 if we count the tracing and ZJIT profiling variants), so in theory they could easily be encoded in one or two bytes,
leaving way more than enough space to also store the associated `events` and `line_no`.
But of course, as I explained before, what's stored in the bytecode isn't the actual instruction number, but the address of its handler in memory,
so there isn't much free space.

Luckily, all the instruction handlers are located in a single C function, so they're not that far apart in memory.
Just like for line numbers, if instead of storing the absolute value, you only store the delta compared to a reference point,
in this case the start of the `vm_exec_core()` function, then an 8-byte address can be turned into a mere 2-byte offset.

It was almost just a one-line change, from:

```c
goto *GET_CURRENT_INSN();
```

To:

```c
goto *(BASE_LABEL + GET_CURRENT_INSN());
```

Pretty trivial.

Just to play it safe, [I kept 4 full bytes for it](https://github.com/ruby/ruby/commit/c488cca8426536e57de3d51d19d54a8bba46c8be), as I was worried that maybe with debug builds or some specific compiler options, 2 bytes might not be quite enough,
so it wasn't worth being too greedy given the other 4 bytes were more than enough to store what I wanted to store.

The other worry, of course, whenever touching a core part of the virtual machine like this, was that it might impact performance.
In this case, I ran the `ruby-bench` benchmark suite and couldn't measure any difference.
That one addition really isn't much overhead for a modern processor.

Now that I had 4 bytes of free space in every instruction, it was pretty trivial to just smuggle data in it:

![](/assets/articles/iseq-memory/opcode-word.svg)

In the end, instead of only halving the cost of storing instruction line numbers and events, I managed to essentially eliminate it,
including the memory used for the succinct bitvector, and also improved data locality for the VM loop when tracing is enabled.
On the ~510k ISeqs alive after Intercom boots, this change translated into a 58MiB reduction, about 13% of the total ISeq memory.

For the rare cases where this optimization can't be performed, I added a single-bit boolean in `rb_iseq_constant_body` to mark ISeqs that are still using the old format.

The one downside, though, is that if we do implement a more efficient encoding for the YARV bytecode next year, we'll probably have to roll that change back.
In the meantime, it's a nice win.

## Packing Node Ids

At that point, for the overwhelming majority of ISeqs, `insns_info` was now only holding the node ids, prefixed with an 8-byte length, so I started wondering what the size distribution was like.
Once again I asked my clanker:

![](/assets/articles/iseq-memory/node-ids-size-distribution.svg)

Since in so many cases the buffer was 8 bytes or less, allocating an external buffer just for that seemed wasteful, given we already pay 8 bytes for the pointer to the buffer.
So I used the usual trick of storing the data in the pointer itself when small enough, and for the `node_ids_size`, I made it into a 4-bit integer in `rb_iseq_constant_body`:

![](/assets/articles/iseq-memory/body-20524-diff.svg)

This change saved another ~6MiB.


## To Be Continued

Altogether, these changes reduced `iseq_insn_info` memory by 85%, or roughly 14% of overall ISeq memory.
For Intercom that meant a net ~64MiB reduction.
Not too shabby for simple struct packing changes that didn't use fancy data structures or anything particularly complex.
Instead, most of the work was data analysis and comparing that data with my expectation of what Ruby code actually looks like.

At that point, since I was still unwilling to make substantial changes to `iseq_encoded`, `rb_iseq_constant_body` was back to being the target of choice:

![](/assets/articles/iseq-memory/iseq-memory-by-buffer-after.svg)

But that's a story for the next part.
