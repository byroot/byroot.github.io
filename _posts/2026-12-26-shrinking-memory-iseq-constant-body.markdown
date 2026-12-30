---
layout: post
title:  "Shrinking Ruby Memory Part 2: ISeqs"
date:   2026-12-26 11:00:00 +0100
categories: ruby performance
published: true
---

[In the previous post](/ruby/performance/2026/12/25/shrinking-memory-constant-paths.html), I mentioned that the biggest contributor to Ruby memory usage was Instruction Sequences (ISeq)
and particularly, the `rb_iseq_constant_body` struct and the ones associated with it.

That struct was introduced by Koichi Sasada (ko1) [back in 2015](https://github.com/ruby/ruby/commit/0d775f2a3c).
Prior to that patch, most of the ISeq metadata was in a single struct, but since some properties are mutable and others constant, it wasn't very Copy-on-Write (CoW) friendly.
So Koichi decided to split it into two structs: `rb_iseq_constant_body` and `rb_iseq_variable_body`.
This was a neat idea to reduce the practical memory usage of that struct.
Making it constant made it much more likely to be shared with child processes, making it much cheaper (assuming a decent number of children).

Unfortunately, the name perhaps wasn't quite clear enough, because starting in Ruby 2.6, several mutable members were added when the first JIT compiler was introduced.
For instance, if you have YJIT or ZJIT enabled, whenever you call a method or a proc, its `jit_entry_calls` counter is incremented.
So if that ISeq was in shared memory, it's immediately invalidated. That's a significant part of the memory overhead caused by JITs.

So nowadays, that struct is only really shared for ISeqs that are never executed (assuming YJIT is enabled).

In addition, as time passed and more Ruby features were added, the struct grew significantly in size:

![](/assets/articles/iseq-memory/body-size-by-version.svg)

That's something I had been concerned about for years, and back when I was on Shopify's Ruby & Rails Infrastructure team, I tried a few times to bring attention to that problem
to get some help in shrinking it.
Unfortunately that never really happened, and my few attempts at doing it solo didn't lead to much.

The reason I wanted help from my team is that changing the layout of that struct is excruciatingly painful.
Any change potentially requires updating the two compilers (Prism and the older Parse.y), the interpreter as well as two JIT implementations (YJIT and ZJIT).
That's a lot of areas to understand correctly, and dozens and dozens of callsites to update in both C and Rust code (for the JITs).
And if you get even a small detail wrong, you're potentially due for several hours of debugging a memory corruption bug of some kind.
That's the sort of wall I hit a few years back and that made me give up several times.

But since I recently installed Claude Code, I figured I could do the actually meaningful part of changing the layout myself, and then get the machine to do the menial task of updating all the impacted code.
That made the project achievable even though I no longer have a team to help me.

## Allocator Slack

When I started digging into `rb_iseq_constant_body` in late November, both [Peter Zhu and Luke Gruber had already done a few changes to shrink that struct](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/#instruction-sequence)
from 360B to 320B.

![](/assets/articles/iseq-memory/body-size-4.0-before-series-sizeof.svg)

However as I mentioned in the previous post, that's only the size Ruby requests from the allocator.
Each allocator is different, but generally speaking they'll round up to a size they consider natural, and that's the size that really matters for real world memory usage.
Over the course of this project, I decided to always assume jemalloc was used, as I believe that in 2026, any Ruby user who cares about memory usage has it set up.

So if we account for jemalloc size classes, the above graph looks like this:

![](/assets/articles/iseq-memory/body-size-4.0-before-series.svg)

For buffers larger than 256B, jemalloc works in 64B increments (256, 320, 384, etc).
So Peter and Luke's patches only paid off once they reached the 320B mark. Before that the actual memory usage was left unchanged.

Hence in practice, they shrank that struct from 384B down to 320B, 64B per ISeq!
For an application like Intercom, which keeps ~510k ISeqs alive after boot, that's ~31MiB saved.

And if I wanted to make `rb_iseq_constant_body` smaller, I needed to shrink the struct by another 64 bytes to have a real impact and the payoff for Intercom would be another ~31MiB.
That's a lot of bytes to find, but I figured that if I were to try to devise a grand plan about how to get there, I'd probably give up.
So instead I decided to eat the elephant one bite at a time.

## Struct Packing

At that point, the struct layout looked like this:

![](/assets/articles/iseq-memory/body-before.svg)

The first thing you usually do when trying to shrink a C struct is to look for wasted space.

As you may be able to see, there were already 14 bytes of padding (`4 + 4 + 4 + 2`).
Padding is what we call the empty space that compilers leave between struct members to respect alignment rules.
In C, a given value can't just live at any given offset in a struct.

For example, in `rb_iseq_constant_body.insns_info`, there's `unsigned int size` (4B), followed by a `node_ids` pointer (8B), itself followed by another `unsigned int node_ids_size` (4B).
So you'd think all of this can fit in 16B, except it can't.

Alignment rules mandate that pointers are aligned on 8 bytes (their address must be divisible by 8), hence the compiler has no choice
but to leave 4 bytes unused after `size`.
And since the `iseq_insn_info` struct contains members that are aligned to 8 bytes, it must respect the same alignment, hence the compiler wastes
another 4 bytes at the end of the struct.

So just by swapping the order of `node_ids` and `node_ids_size`, I was able to save 8 bytes.

But there were still 6 wasted bytes. To reclaim them, I'd need to free two other bytes.

For that, I looked at the two `bool` members: `prism` that records whether the ISeq was built by the new Prism compiler or the old Parse.y one,
and `no_realpath`, which is just a marker for some ISeqs created from an `eval` call without providing a source path.

In C a `bool` is one full byte, but a boolean only has two possible values, so you can easily fit one in a single bit.
All I had to do was to find two free bits somewhere.

For that I didn't have to look far, just above `prism` there was `unsigned int builtin_attrs`, a bitmap that stores a few flags.
But after investigation, only 7 of its 32 bits could ever be used.

Hence I changed `builtin_attrs` from an `unsigned int` (4B) to an `unsigned char` (1B), and now I had another 8 free bytes.

![](/assets/articles/iseq-memory/body-20283-diff.svg)

Just with [this simple repacking](https://github.com/ruby/ruby/pull/20283), I already saved 16B.

## Rarely Used Members

After that, I looked for rarely used members that I could potentially store more efficiently or move elsewhere.
That was a perfect job for an LLM, so I asked for a distribution of how often each member was unused, and `mandatory_only_iseq` quickly showed up as the clear winner, by only being set on 6 ISeqs,
which in retrospect is unsurprising.

What this member does is keep a pointer to another ISeq that the interpreter can execute instead if the method was called with only the required arguments.
That feature is only usable by methods defined in Ruby inside core, and is a way to speed them up, e.g. `Kernel#Integer`:

```ruby
module Kernel
  def Integer(arg, base = 0, exception: true)
    if Primitive.mandatory_only?
      Primitive.rb_f_integer1(arg)
    else
      Primitive.rb_f_integer(arg, base, exception)
    end
  end
end
```

In that case, the `if Primitive.mandatory_only?` isn't a real call, it's sort of a DSL to generate two versions of the method.
In a way, it's a bit like method overloading in Java or C++.

Back in August, Luke had made the [`rb_iseq_variable` struct lazily allocated](https://github.com/ruby/ruby/pull/18334), since it only contained rarely used members, such as the ones needed to keep coverage information.
So my reasoning was that `mandatory_only_iseq` was a good fit to move there as well, as it would remove 8 bytes from every `rb_iseq_constant_body`, and only cause the allocation of 6 `rb_iseq_variable`, a pretty good deal.

![](/assets/articles/iseq-memory/body-20285-diff.svg)

## Param Counts

Next up, I set my sights on the `rb_iseq_parameters` sub-struct.
This one had annoyed me for a long time, as it's a whole 48 bytes, which always seemed excessive to me as its role is to encode method and block signatures.

Most of its members are indexes to tell Ruby how many mandatory positional parameters the method takes, then how many optional ones it accepts, etc.

For example, here's how `def m(a, b, c = 1, *d, e)` would be encoded:

![](/assets/articles/iseq-memory/iseq-params.svg)

In total, we had 7 integers, 4 bytes each so a total of 28 bytes, just to encode positional arguments.

My first thought was that 4 bytes for each of these fields was quite a lot, especially since according to my LLM, on the corpus of code used by Intercom,
not a single method needed more than 1 byte for these members.

But I couldn't just shrink those, as that would be a breaking change, so [I opened a feature request for this to be discussed at the next developer meeting](https://bugs.ruby-lang.org/issues/22667),
suggesting a clear upper limit for how many arguments a method could accept, with a preference for 255, though 65535 would already be good.

But in the meantime, I could still easily eliminate two of these: `rest_start` and `post_start`.

`rest_start` is always `lead_num + opt_num`, something a CPU can compute without breaking a sweat, so it's not worth using memory to precompute it.

Similarly, `post_start` is always `rest_start + has_rest`.

This change is a typical example of [a trivial refactoring made annoying because it requires updating both compilers and JIT](https://github.com/ruby/ruby/pull/20287).
It's for this kind of change that my LLM saved me a lot of annoying work.

But anyway, that was 8 more bytes easily saved, 32 more to go.

![](/assets/articles/iseq-memory/body-20287-diff.svg)

## Collocating Structs

After that, I took another look at the `iseq_insn_info` child struct, a whole 32 bytes.

Without going into too many details, the role of that structure is to encode the mapping between the instructions in the bytecode,
and the source code, both in terms of line numbers and AST nodes:

![](/assets/articles/iseq-memory/insns-info.svg)

My annoyance with it is that all this information was split into 3 distinct memory regions:

![](/assets/articles/iseq-memory/insn-info-struct.svg)

Having 3 small buffers means 3 times as many `malloc` and `free` calls, worse data locality,
potentially more allocator waste and 3 times 8 bytes to keep the 3 references.

So a technique I often used in the past is to collocate multiple small buffers in a single allocation:

![](/assets/articles/iseq-memory/body-20301-diff.svg)

Doing so shrank `rb_iseq_constant_body` by another 24 bytes, still 8 bytes short of the 256-byte target, so effectively
it didn't save any memory. Worse, for Intercom it actually increased memory usage by ~3.6MiB, because while for some ISeqs consolidating
the 3 buffers allowed it to make use of the allocator slack, for others it caused jemalloc to allocate in larger size classes.

But I decided to go with that change anyway, because if I could find another 8 bytes, I would more than make up for it.

## Once Inline Storage

Similar to parameter counts, the other members that were noticeably too large for my taste were the various inline storage entry sizes.

If you read the first part of this series, I talked at length about Inline Constant Caches (`IC`). Well, they're only one of the 4 types of "inline caches".
The other 3 are caches for instance variable access (`@ivar`), class variable access (`@@cvar`) and then for "once" operations.

All 4 are collocated in the same buffer, and `rb_iseq_constant_body` keeps a count for each type, to be able to address them individually:

![](/assets/articles/iseq-memory/is-entries.svg)

At that point you might wonder, what are these "once" caches for? Well they're used by two rarely used Ruby features.
Out of the hundreds of thousands of ISeqs in Intercom and its dependencies, only 53 of them (0.01%) actually had one or more "once" caches.

The two features in question are interpolated regexps with the `/o` modifier:

```ruby
foo =~ /a#{x}/o
```

And `END` blocks:

```ruby
END { puts 1 }
```

Both of these features are compiled using the `once` instruction, whose role is to evaluate a block of code only once and store its result.
To do that, the `once` instruction needs 16 bytes of memory: 8 bytes to be used as a mutex to ensure two threads won't compute the same value concurrently,
and 8 bytes to store the result of the computation.

That's why every `once` instruction gets an associated "inline cache".

But since both features are extremely rarely used, reserving 4 bytes in every ISeq for that seems wasteful.
Hence I decided to move that cache outside the ISeq, instead [I made them into standalone 32-byte objects](https://github.com/ruby/ruby/pull/20312/changes/6e8574d48244a55fc8d5413f0cef301d03cc7251).
As a result, every `once` instruction would use 16 more bytes, but every single ISeq would be 4 bytes smaller, quite a good deal.

The problem now is that I needed another 4 bytes to reach the 256-byte target.
I seriously considered doing the exact same thing with class variable caches, since class variables are quite rarely used because of their very wonky semantics.
According to my LLM, in Intercom, only 1,074 ISeqs (0.21%) had one or more class variable caches, so that would have been justifiable,
but I was a bit worried that perhaps they were still popular in other codebases.

Instead I searched for another member that could be made smaller, and I found `enum rb_iseq_type type`.
It had only 9 possible values, but was occupying 4 full bytes.
[So I shrank it to a single byte, and repacked the struct again to reclaim the final full byte](https://github.com/ruby/ruby/pull/20312/changes/9aa0275e090c6848e8e57ed3f3a5626d2f350ebe).

`rb_iseq_constant_body` was finally exactly 256 bytes, resulting in a net reduction of memory usage by ~27MiB for Intercom.

And to make sure someone else wouldn't inadvertently grow the struct back, I added an assertion in the code, to serve as a warning:

```c
#if defined(__linux__) || defined(__APPLE__)
// It's best if `rb_iseq_constant_body` remains 256B or smaller, because
// Ruby is very commonly used with jemalloc, and past 256B it uses 64B of spacing,
// so going just 1B over 256 would increase memory usage by 64B per iseq.
STATIC_ASSERT(sizeof_iseq_constant_body, sizeof(struct rb_iseq_constant_body) <= 256);
#endif
```

At that point I had reached the range where jemalloc uses 32-byte increments, so from now on, to bank some memory savings I'd only need to find 32 bytes.

![](/assets/articles/iseq-memory/jemalloc-size-classes.svg)

## To Be Continued

But of course I didn't stop there. In Ruby 4.1.0, the `rb_iseq_constant_body` struct is now just 144 bytes:

![](/assets/articles/iseq-memory/body-size-4.0-to-4.1.svg)

But that's a story for another time. I need to start packing for a trip, so part 3 might take a few days.

Edit: [Part 3 is now available](/ruby/performance/2026/12/30/shrinking-memory-line-numbers.html).
