# Introduction

This is the wiki for a C++ library named `petl`, short for **p**arser **e**xpression **t**emplate **l**ibrary.
`petl` tries to do what Boost.Spirit, and then mostly X3 to begin with, does, but better, more efficiently, and much more user-friendly.
If you're happy using Boost.Spirit, no reason to stop using it.
If you're tired of waiting for your grammar to compile, and deciphering the cryptic errors spewed by your compilers, you might want to have a go at `petl`.

`petl` is not borne of a deep understanding of formal parsers nor extensive experience writing or using them.
Instead, `petl` tries to solve a problem in a way that is (relatively) understandable, and somewhat effecient.
The problem `petl` tries to solve is describing the format of some input in C++ using some template and operator overloading magic to make the grammar of the input format fit as seamlessly in the rest of the C++ code as it can.
To make that useful, the crucial machinery to actually use this as a parser is also provided.
The great thing about this kind of approach is that transforming the input into an in-memory representation of C++ objects is facilitated through some helper constructs that can be readily applied to a user's objects.

`petl` leans heavily on new C++ language and library features, so expect to require a recent decent C++ compiler.
The README.md which is part of the sources will contain the current compatibility state of the `petl` code.

# Design overview

The library is split in three main user-facing parts, and two internal auxiliary bits of code that contains all the C++ template magic.

## User-facing parts

As a `petl` user, you will need to learn how these bits work, and how they are meant to work together.

### `expression`

This part contains the building blocks of your grammar and the means to form an expression grammar from them.
This includes somewhat a replication of what Boost.Spirit rules achieve, but in a different, more lightweight manner.
The intention is to keep this layer as light as possible, and not conflate it with actual parsing and handling of various run-time concepts.

### `view`

Where Boost.Spirit relies on Boost.Fusion to view anything as a sequence of objects where the parsed values can be stuffed in, `petl` attempts to use modern C++ template features to achieve this, hopefully resulting in a simple and efficient replacement for the heavyweight champion that Boost.Fusion is in the current context.

### `parser`

This part of `petl` provides the glue between the two other components.
The `parser` layer takes `expression`s and processes input according to the grammar they describe, transforming the input into whatever objects defined by the user-defined `view`s.

## Internal parts

These bits are intended to help write `petl` code.
If you are a `petl` user, you should never meet these unless you're doing weird stuff.
If you see any cryptic errors pointing to any of these, please file an issue so that the problematic code can be caught earlier and be presented as a descriptive `static_assert` helping the user find the mistake.

### Utility

These are small bits of code used by the rest of `petl` to be able to provide a simple user-facing API.

### Traits

No C++ template library would be complete without its traits.
These are purely functional and added/removed as needed by the rest of `petl`.
Some are more general than they should be, some are trivially specific and only exist to make the rest of the code a bit more readable.
Some exist just to make things work as they should.
These are probably the reason your old compiler cannot compile `petl`.

# Background

It is a work born from frustration with Boost.Spirit (X3).
That library is a true feat of engineering, but suffers from various small, but at the same time large issues.
If you ask anyone about their experience with Boost.Spirit, they will surely mention the long compile times and the extremely long compiler errors.
Both are things `petl` is trying to tackle, and time will tell if that will work out.

A second primary goal of `petl` is being a user-friendly, trivially simple way to write robust and efficient code to parse any form of input.

# Roadmap

## 0.1.x

Basic parser framework:
 - `expression`:
   - sequence
   - alternative
   - permutation
   - optional
   - repetition: kleene star and plus
   - delimited list
   - difference
   - basic parsers: literal, integer, double, character, string
 - `view`:
   - parse into a struct with `view::sequence`
   - parse into a container with `view::homogeneous_sequence`
 - `parser`:
   - couple all of the above together
   - provide _simple_ parse failure error handling

1.0.x

Achieve superficial feature parity with Boost.Spirit X3.