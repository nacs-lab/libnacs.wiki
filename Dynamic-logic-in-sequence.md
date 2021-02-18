# Requirement

* Control flow in the sequence
* Changing the sequence value/time/flow using external values
* Conditionally enable/disable steps/pulses
* Use values of a channel at a given time to compute other values to create the sequence
* Execute arbirary code at control flow point
* Precomputable as much as possible
* Determine computability independent of optimization

# Design

## Basic Sequence

Our current sequence can only be used to represent a straight line sequence of pulses.
This is the case even if we parameterize the sequence such that some parameter
may only be determined before the sequence runs rather at compile/generation time.
The fundamental reason is that the timing of each pulse is exactly determined.

In order to make the sequence interact with arbitrary other code,
which we have no idea about the timing,
and to make it possible to create a loop in the sequence (i.e. a pulse may run multiple times)
we need to extend concept of sequence. Following the approach in compilers,
we'll call the sequence we have currently basic sequence and allow control flow
and also execution of arbitrary code in between basic sequences.

## Scope of values

In order to support logic and vary the value/time of the pulses,
we need to introduce the concept of variables in the sequence.
This brings the question of when and where should these variables be accessible,
or the scope of the variable.

Two obvious choices of the scope are,

1. Global, i.e. accessiable from any part of the sequence.

    Can be assigned by user and to be used to pass information between basic sequences
    but it is harder to infer about these values.

2. Basic Sequence.

    Since we do not allow running arbitrary code during the sequence in a way that affects
    the sequence running, variables with the scope of basic sequence must be fully controlled
    by us and cannot be assigned using arbitrary user code.

For external values, since they are assigned between and sometimes after each basic sequences,
it makes more sense to give these values global scope. Since the user has full control
on these values, the inability to infer these values isn't a problem.

For values that are computed from the property of a sequence,
e.g. the value of a channel at a given time, the scope should be the basic sequence
they are computed from.
This is especially important since we would like to allow
using these values to compute a pulse time/value at an earlier time in the sequence
as long as it doesn't create a dependency loop.
Since the assignment and use of these value isn't time ordered,
it is hard to have a semantics for them that can be generalized across basic sequence boundary.
If these values can only be access within the same basic sequence,
we can simply defined these values to be constant within each basic sequence.

# Implementation
