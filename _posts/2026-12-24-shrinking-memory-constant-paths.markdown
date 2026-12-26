---
layout: post
title:  "Shrinking Ruby Memory Part 1: Constant Paths"
date:   2026-12-25 11:00:00 +0100
categories: ruby performance
published: true
---

If you follow Ruby-related news, you have likely seen Peter’s blog post about [Ruby 4.1 being the most memory-efficient version of Ruby so far](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/).
The post covers [my changes to reduce Hash memory usage](/ruby/performance/2026/08/05/shrinking-ruby-hashes.html), plus a handful of changes Peter and Luke made to make instruction sequences smaller.
But between November and December, I also merged about 90 patches to shrink instruction sequences and associated structures, and I’d like to go into more detail here.

## Nerd Snipping

That stream of patches started with a good old [nerd snipe](https://xkcd.com/356/), when Richard Desmarais, who works at Gusto, opened [an issue on the Ruby tracker](https://bugs.ruby-lang.org/issues/22625)
to get some feedback on a handful of pull requests he created with Claude, aiming at reducing the footprint of instruction sequences.

This quickly piqued my curiosity because, having worked on very large Ruby applications for way over a decade, and with memory usage being one of my areas of concern,
I had long identified instruction sequences as a major contributor to Ruby memory usage, and tried various ways to shrink them, with only limited success.

Back in 2020, I created [the `heap-profiler` gem](https://github.com/Shopify/heap-profiler) to get an overview of what Shopify’s monolith heap was comprised of,
and instruction sequences were the single biggest contributor to the heap size. I don’t remember the exact amount, and anyway it kept growing, but if I remember correctly,
it was close to a gigabyte of memory.

The application I now work on is about half the size, but there too, instruction sequences (`iseq`) top the leaderboard:

```
Ruby 4.0.10
Total: 1.35 GB (6751061 objects)

memory by class
-----------------------------------
 575.27 MB  <iseq> (IMEMO)
 163.49 MB  Hash
 127.54 MB  String
 ...
```

So while the Fin/Intercom monolith isn't particularly memory-constrained, I figured I could justify spending a few days delving into this again.
At least long enough to start hitting diminishing returns.

A bit of a spoiler: I didn't hit diminishing returns as fast as I thought, and the couple of days turned into a couple of weeks, and I stopped more because of the approaching 4.1 release,
rather than because of diminishing returns.
In the end, on Ruby 4.1, the ISeq memory footprint is almost 50% smaller, and overall memory usage is ~28% smaller for our application:

```
Ruby 4.1.0
Total: 969.42 MB (6565507 objects)

memory by class
-----------------------------------
 298.80 MB  <iseq> (IMEMO)
 106.89 MB  String
  98.92 MB  Hash
...
```

But it's important to note that this is only for a single process. Since Ruby is predominantly deployed with preforking servers, a significant part of that
memory ends up being shared across processes, so in terms of actual memory usage in production, it can vary widely.

In the example above, we use ~363MiB less, but if that memory was perfectly shared with Copy-on-Write, the actual memory saving for a deployment using
64 workers would only be roughly 6MiB, much less impressive.
At least initially, ISeqs were designed to be Copy-on-Write (CoW) friendly, in practice, though, since CoW works with a granularity of a single memory page (typically 4KiB)
and since you have no control over how allocations are placed on the heap, at least some ISeqs would end up copied over simply because they'd be located in the same
page as some other mutable allocation.

But I keep mentioning ISeqs, and I didn't even take the time to explain what they are.

## What Are ISeqs?

Instruction Sequences are the Ruby name for what many other languages refer to as "bytecode".
In order to execute source code, Ruby first parses it, then compiles it into bytecode that targets the Ruby Virtual Machine.
Each executable unit (method, proc, etc.) is turned into an ISeq object:

```ruby
>> iseq = RubyVM::InstructionSequence.compile("1 + 1")
=> <RubyVM::InstructionSequence:<compiled>@<compiled>:1>
>> puts iseq.disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,5)>
0000 putobject_INT2FIX_1_                                             (   1)[Li]
0001 putobject_INT2FIX_1_
0002 opt_plus                               <calldata!mid:+, argc:1, ARGS_SIMPLE>[CcCr]
0004 leave
```

But these objects don't only hold the bytecode, they also keep quite a lot of metadata about it, such as how many arguments are accepted, the source code path and line number, etc.
For smaller methods, the metadata actually uses way more memory than the actual bytecode.

For example, on Ruby 4.0, the smallest possible ISeq, an empty script, only has two instructions (so 16B), but with the metadata that totals to 464B.
```ruby
>> iseq = RubyVM::InstructionSequence.compile('')
>> puts iseq.disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,0)>
0000 putnil                                                           (   1)
0001 leave
>> ObjectSpace.memsize_of(iseq)
=> 464
```

And even that is underestimating the actual memory usage, because the bytecode might reference some other objects.
For instance, if the method calls other methods, each call might have an associated "call info" and "call cache" object that `ObjectSpace.memsize_of` doesn't account for.

This is why ISeqs are such a large portion of big applications' heap, as you add more code, directly in the application or via dependencies, you fill the heap with lots of ISeq objects.
And since Ruby is a dynamic language, it can't perform dead code elimination, so regardless of whether the code is used or not, it has to be in memory.

To give you an idea of the sheer amount of data Ruby keeps even for an empty method, here's a schema of the C structs that compose an ISeq.
Don't worry, there's no need to understand any of it, I'll explain the purpose of each field as needed when we come to it.

![](/assets/articles/iseq-memory/iseq-layout.svg)

Another reason why `ObjectSpace.memsize_of` is underestimating the actual memory usage is because it only accounts for the memory that was requested from `malloc`, but allocators almost always need more memory than
what is requested.
Either because they keep some metadata around to be able to later free that memory, or because they round up the requested size so it fits from predetermined sizes.
So when a C structure like Ruby's ISeq is split across multiple mallocs, the allocator "waste" can add up quickly.

Now let's dig into the first patch.

## Constant References

The [first patch from Richard I reviewed](https://github.com/ruby/ruby/pull/20076) had to do with constant references.

Since Ruby 3.2, when you reference a constant, the compiler generates an `opt_getconstant_path` instruction:

```ruby
>> puts RubyVM::InstructionSequence.compile('Foo::Bar::Baz').disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,18)>
0000 opt_getconstant_path                   <ic:0 Foo::Bar::Baz>      (   1)[Li]
0004 leave
```

That's an optimized instruction [that was introduced by John Hawthorn](https://github.com/ruby/ruby/pull/6187).
Prior to it, every reference would generate `2 + 2 * N` instructions, with N being the number of segments:

```ruby
puts RubyVM::InstructionSequence.compile('Foo::Bar::Baz').disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,13)> (catch: FALSE)
0000 opt_getinlinecache                     17, <is:0>                (   1)[Li]
0003 putobject                              true
0005 getconstant                            :Foo
0007 putobject                              false
0009 getconstant                            :Bar
0011 putobject                              false
0013 getconstant                            :Baz
0015 opt_setinlinecache                     <is:0>
0017 leave
```

So John coalesced these into a single instruction, and stored the constant path (`Foo::Bar::Baz`) as a NULL-terminated
list referenced by the constant cache (`<ic:0>` / `struct iseq_inline_constant_cache`):

![](/assets/articles/iseq-memory/constant-cache.svg)

The main motivator for that change was performance, not memory.
In terms of memory, it was mostly neutral. The actual bytecode shrank significantly, but these new `segments` buffers made it roughly even, at 8B per segment, plus 8B for the NULL terminator.

What Richard identified was that it's fairly common for the same constant reference to be repeated many times, hence, deduplicating them could save a significant amount of memory,
so what they suggested was "simply" to deduplicate them.

When parsing and compiling a constant reference in Ruby code, instead of immediately allocating a new `segments` buffer, we'd first look into a global hash, and if we found an existing equal buffer,
we'd increment its counter and reference it directly.

I must say I wasn't a big fan of this solution.

It was effective at reducing memory usage, of course, but a bit too narrow-minded and unimaginative, which I must say is quite typical of (non-trivial) LLM patches I receive on my projects.
Don't get me wrong, what LLMs can get done is nothing short of impressive, but I think this is a good example of how they still fall short,
because they essentially have tunnel vision on the goal they've been given and won't necessarily consider cross-cutting concerns unless prompted to do so, so you kinda still need someone with a good understanding in the loop.

But anyways, the problem with that solution, in my opinion, is that reference counting and interning are a pain when parallelism is involved, which is now something we have to concern ourselves with because of Ractors,
and you can see [in the first version of the patch](https://github.com/ruby/ruby/pull/20076/changes/18845e9594db67405b4c0c18b0d172ce35a93f09), that it had to acquire the VM lock every time a constant segment was allocated.

Not that it was the end of the world, but if you've read my posts about unlocking Ractors, you know the path forward is to reduce the number of `RB_VM_LOCKING()` blocks, not add more.

So I went through a few rounds of review, suggesting turning these `const_segment` structs into Ruby objects so that they'd be managed by the GC rather than being reference counted.
I also suggested an old idea I had a few years back, which was that instead of being NULL-terminated lists, constant references should be nodes in a tree, exactly like what we do for object shapes,
the assumption being that many constant references share the same prefixes.

But ultimately, these rounds of review felt like vibecoding with extra steps, so I figured it was better to work on an acceptable solution myself than to continue wasting Richard's time.

## Short IDs

Concurrently with Richard's pull requests, I was working on a small patch to make object shapes smaller, by compressing IDs.

The `ID` type is the internal VM counterpart to Ruby Symbols.
Whenever a Symbol is used internally in the VM, e.g., as a class or method name, its associated `ID` is created, making the symbol immortal.

An `ID` is 8 bytes (64 bits) large, but in practice only 36 bits are used, and out of these, 4 are just tag bits that can be recomputed or retrieved elsewhere.

![](/assets/articles/iseq-memory/id-bits.svg)

The only really important part is the 32 bit `serial`, which is just a monotonically increasing index into a global array:

```ruby
def SYM2ID(symbol)
  $ids[symbol] ||= begin
    serial = $next_serial
    $next_serial += 1
    serial
  end
end
```

An `ID` only contains that 32-bit serial number, and then 1 bit to tell whether that ID was created from a dynamic symbol (`"foo".to_sym`) or a static one (`:foo`),
as it is required to be able to turn an `ID` back into a `Symbol` instance.

The 3 other bits of tagging are just denormalization. The VM often needs to check if an `ID` adheres to some rules such as being a valid constant name, or a valid instance variable name.
This saves having to look up the actual Ruby string that is backing the Symbol. Instead, we can just check if a certain bit is set on the ID.

At that point, shapes were 32B large, but with 5B of padding:

![](/assets/articles/iseq-memory/shape-before.svg)

So if I could reclaim 3B somewhere, I could shrink them to 24B.

That's where I figured [I could only store the `serial` instead of the entire `ID`, saving a full 4B](https://github.com/ruby/ruby/pull/20171).
That meant being a bit slower when the full `ID` was needed, but in the case of shapes, it's only needed in rarely used code paths (e.g. `Object#instance_variables`):

![](/assets/articles/iseq-memory/shape-after.svg)

## Immediate Constant Paths

So what does this have to do with constant references?
Well, since that patch was fresh in my head, it gave me an idea.

In my experience, most constant references only have a few segments. e.g., `Rails.something` is much more common than `A::B::C::D.something`,
but rather than spend time implementing a patch based solely on my assumption, I figured it would be better to validate it first.

That's where I figured there wasn't much value in me spending a couple of hours writing a script to parse code and do statistics,
so I decided to finally give an LLM a try, so it could write that script for me, and indeed, a few minutes later I had my confirmation:

![](/assets/articles/iseq-memory/const-path-segments.svg)

In the Intercom application and its dependencies, half of the constant references contained a single segment, which means we allocated a full 16B buffer,
referenced by an 8B pointer, to store 4B of useful data. Quite a lot of waste.

The classic trick in this case, and you'll see it mentioned many, many times in further patches, is pointer tagging.
Because of alignment rules, the low 3 bits of pointers returned by `malloc` are guaranteed to be 0, so they can be used to "tag" the pointer
to indicate whether it's a real pointer to an allocated memory region, or an "immediate" value to be interpreted.

That's how Ruby objects are implemented in the VM: you have "real" objects like `Object.new` that are pointers to a memory region, and
"immediate" objects like `1` that are tagged as `(1 << 1) + 1 # => 3`.

In the case of constant paths, my idea was to directly store the single `ID` composing the constant path as a tagged pointer
instead of allocating the buffer, saving 16B per constant reference in the process.

But once I got that working, since constant paths with two segments were also quite common, I figured I could go a bit further,
and instead of storing each segment as an `ID`, I could store its serial.

But as mentioned, the problem with storing serials is that to get the original `ID` back, it costs a lookup in a table.
In many cases that's perfectly fine, but you'd rather not do this unless you are sure it's not going to be needed in a hot path.

But in the case of constant segments, 3 of the 4 metadata bits were always the same.
Because to be part of a constant segment, a symbol must be a valid constant name. Hence we know the 3 bits are set to `RUBY_ID_CONST`.

So that was a start, but if I wanted to pack two `ID` values in a tagged pointer, I needed to be able to fully pack an `ID` in just 31 bits (`31 * 2 + 2 => 64`).
The second free bit would be used to store whether the constant reference is relative (`Foo`) or absolute (`::Foo`).

So I needed to find a way to eliminate two more bits per `ID`.

In an early version of my patch, what I did was simply to only generate an immediate if the two IDs had their two most significant bits unset.
After all, before you'd get there, you'd need to generate over 1 billion symbols, and those symbols would need to be turned into an `ID`, meaning
used as a method name or something along those lines.

With a bit of napkin math, I figured to get there you'd need to use over 190GiB of memory, not quite a realistic use case, in the end,
I decided that reducing serials to 29 bits[^1] would entirely eliminate the deoptimization path, leading to much simpler code.

[^1]: If you wonder why 29 and not 30, that's a leftover from a previous version of the patch, I could have bumped it back to 30.

After that, "packed IDs" would be comprised of the ID's `static` bit and then the 29-bit serial, allowing two of them to be packed in a single tagged pointer.

![](/assets/articles/iseq-memory/const-path-bits.svg)

In addition, since after that change, all constant names could be packed in 4B, the original NULL-terminated list could also shrink from 8B per entry to just 4B.

In total, this set of patches reclaimed about 13.5 MiB of ISeq memory footprint for Intercom and its dependencies, with no extra locks or global tables.
For comparison, the initially proposed reference counting solution would have only saved 9 MiB.

That's why I called the original patch "unimaginative"[^2].
I'm far from an LLM connoisseur, so it's very possible another model or harness would have suggested a solution as good or better than mine,
but at least for now, I believe that there's still a lot of value in human experience and understanding of the problem.
They were definitely extremely valuable for my investigation, though.

[^2]: To be absolutely clear, this is not a dig at Richard. I understand why people do this sort of contributions, and it has some utility in shaking things up. But it's also important to understand why most of them don't directly lead to a merged patch.

## Side Benefits

Another side benefit of ensuring that serials always have a few free bits is that I was able to simplify and shrink a very important data structure in the Ruby VM: `id_table`.
It's used a **lot** across the VM, it's a fairly classic open addressed, unordered, hash-table, whose keys are IDs, and values are pointer sized (8B).

Since the table knows the keys are always IDs, it uses the same trick I used in shapes and in constant paths. It actually only stores the 32bit serial, making that hash table
more compact.

Since it's open addressed, it needs one bit per key to mark collisions, so its buffer was composed of three distinct regions: `values`, `keys` and `bitmap`.
At one bit per key, on paper that bitmap was very negligible in terms of memory usage, nothing to really care about.

But as I mentioned before, allocators don't always hand you the exact size that was requested. They round up.
And it turns out that when using the very popular jemalloc, this bitmap caused most instances of `id_table` to be promoted one size class higher:

![](/assets/articles/iseq-memory/id-table-before.svg)

But since now serials have some free bits, it was possible to get rid of the bitmap, and [directly store the collision bit in the key](https://github.com/ruby/ruby/pull/20493):

![](/assets/articles/iseq-memory/id-table-after.svg)

Overall, this small change saved ~9MiB on Intercom, and incidentally, it made the `id_table` implementation way simpler since that was already how `id_table` worked on 32 bit architectures,
where serials already had some free bits. So win-win.

## General 32bit IDs?

As a quick side note, while I was working on that patch, I kept thinking that it wouldn't be too hard to make `ID` always 4B.
That would only require limiting serials to 28 bits, hence only allowing ~268M distinct IDs, or reclaiming one of the tag bits somehow.

Since a lot of the VM internal structures store IDs, it could have some nice ripple effects.

But I didn't explore this much further, because that would have required a dev meeting discussion, and we were merely a month away
from the Ruby 4.1 release.
I'd like to explore it for 4.2 though.

## Reference Tree

Once that patch landed, all paths with up to 2 segments were essentially free, and larger paths were half as large as they used to be,
and given that paths with more than 2 segments are much less common, there wasn't a ton of memory to save in iterating further.

However, a nice consequence of turning constant paths into immediate values (or interning them), is that it makes them comparable by identity,
which is a property I had an idea how to leverage for another optimization I had in mind for years.

But this only has value if all constant paths were immediate, so I figured [I'd implement the prefix tree idea](https://github.com/ruby/ruby/pull/20259) I suggested to Richard.

There's not a ton to say about that patch. It's a classic prefix tree design, very similar to how object shapes work.

![](/assets/articles/iseq-memory/const-path-tree.svg)

The one thing to understand is that every node of the tree can be represented by a 32bit offset in a flat array, and that it naturally deduplicates constant paths.

Following that change, all constant paths were now either immediates or deduplicated, meaning you could tell whether two constant paths are equal, which is neat if you want to be able to
efficiently tell if two `opt_getconstant_path` instructions are referencing the same constant.

## Constant Cache Deduplication

An overly simplified Ruby version of `opt_getconstant_path` could look like this:

```ruby
InlineCache = Struct.new(:segments, :entry)
CacheEntry = Struct.new(:value)

$constant_caches = Hash.new { |h, k| h[k] = [] }

def opt_getconstant_path(ic)
  return ic.entry.value if ic.entry

  value = ic.segments.reduce(Object) { |scope, name| scope.const_get(name) }

  ic.segments.each { |segment| $constant_caches[segment] << ic }
  ic.entry = CacheEntry.new(value)
  value
end

def constant_redefined(segment)
  $constant_caches[segment].each { |ic| ic.entry = nil }
end
```

In short, when it's invoked, it has a pointer to a small memory region called an Inline Constant Cache (`IC`).
When the compiler generates an `opt_getconstant_path` instruction, it reserves some space in the ISeq for the associated `IC`.

The constant path is stored in the `IC`, and it also contains a reference to a "cache entry" that is lazily created when the cache is filled.
The first time that instruction is executed, it resolves the constant the slow way, and stores the result in a newly allocated "entry", so that
the next time it's executed, it can just return that again.

However, with Ruby being as dynamic as it is, someone could remove that constant, or replace it, or even define a new constant that would change what value this constant reference points to:

```ruby
Config = 1

module Foo
  def self.config = Config
end

Foo.config     # => 1
Foo::Config = 2
Foo.config     # => 2
```

So to handle that, whenever `opt_getconstant_path` fills a cache, it registers its associated IC in a global data structure,
and whenever a constant is added or removed, all the tracked inline caches that could potentially be impacted are cleared.

As you can imagine, in large codebases, that data structure can become pretty big, and since it's global, inserting into it requires
locking the whole VM.
Thankfully, well-behaved Ruby code doesn't define constants at runtime, so it's not too big of a problem in practice.

Still, it has always annoyed me that if you reference the same constant several times, you end up with one `IC` per reference:

```ruby
>> puts RubyVM::InstructionSequence.compile('[A, A, A, A, A]').disasm
== disasm: #<ISeq:<compiled>@<compiled>:1 (1,0)-(1,15)>
0000 opt_getconstant_path                   <ic:0 A>                  (   1)[Li]
0002 opt_getconstant_path                   <ic:1 A>
0004 opt_getconstant_path                   <ic:2 A>
0006 opt_getconstant_path                   <ic:3 A>
0008 opt_getconstant_path                   <ic:4 A>
0010 newarray                               5
0012 leave
```

You can tell from the disassembly because each `<ic:>` has its index number.
While it's not that common to reference the same constant multiple times within the same ISeq,
it's not that rare.

So [I changed the compiler to deduplicate ICs](https://github.com/ruby/ruby/pull/20277), now in Ruby 4.1 multiple `opt_getconstant_path` referencing the same constant
share their IC, meaning they use less memory and only have to do the slow resolution once.
It also means fewer ICs to track in the global table.

On Intercom, that only saved ~3MiB, but it made me feel better.

Also, in the future, I think this could be improved further, because while it's not that common to reference the same constant multiple times
in the same ISeq, it's very common to reference it multiple times in the same file.

Since all ISeqs of a file are compiled together, we could probably deduplicate ICs across all ISeqs in a compilation unit (i.e., a `.rb` file).
That's something I'd like to explore for Ruby 4.2, but thought it might be too invasive mere weeks before the 4.1 release.

## Pruning Stale ICs

But another problem with that global table of tracked ICs, beyond its memory usage, is that it makes defining constants slower.
Whenever you define a constant, you have to walk over a lot of previously warmed ICs to invalidate them, and even invalidated, the GC has to mark them.

Here again I had a bit of a hunch, and started to wonder how many of these ICs were actually stale, because a Ruby program behaves very differently
during boot and at runtime.
Generally speaking, these two phases tend to execute very different code paths, so I suspected there are a lot of ICs that were once primed and later invalidated
to never be filled again.

So here again, I asked an LLM, as it could give me the answer in minutes where it likely would have taken me a few hours.
And the answer was way worse than I expected.
It turns out that during boot, we'd walk over 4.6 million ICs to clear them, and that in 98% of cases, they were already cleared.
So pretty wasteful.

The fix was simple: [instead of just clearing the ICs, also untrack them](https://github.com/ruby/ruby/pull/20568).

Essentially, the `constant_redefined` method I described above became:

```ruby
def constant_redefined(segment)
  $constant_caches.delete(segment)&.each { |ic| ic.entry = nil }
end
```

This also resulted in many IC entries that would otherwise be useless being freed, saving another ~4.2 MiB.
Even though some of these may be recreated later at runtime, likely only a minority.

## To Be Continued

Since the post is already quite big, my schedule is a bit spotty during this period, and Ruby 4.1.0 was just released, I think I'll stop there.

I only mentioned a small fraction of all the changes I've made, though.

Next time I'll talk about the `rb_iseq_constant_body` struct, and how I shrank it by 50%, that's where the bigger gains were.

Happy Ruby release day!

Edit: [Part 2 is now available](/ruby/performance/2026/12/26/shrinking-memory-iseq-constant-body.html).
