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

## Runtime values

In order to support logic and vary the value/time of the pulses,
we need to introduce the concept of variables in the sequence.
We will allow runtime values to be created from two kinds of sources,

1. External values generated from arbitrary user code

    These values can be used to represent measurements results and can be assigned
    between basic sequence and be used to determine the control flow of the whole sequence.

2. Properties of the sequence

    In particular, I'd like to support getting the current value (i.e. value at a given time)
    of a channel. This would allow writing subsequences that depends on the old value
    of a channel which can be done currently only via a complex pulse
    and cannot be used on a different channel.
    It is of course already possible for the user code to keep track of this explicitly
    using custom logic so we don't necessarily have to satisfy all possible needs.
    However, we should allow it to be used in most "local" usecases.

## Scope of values

The introduction of runtime values brings the question of when and where
should these be accessible, or the scope of them.

Two obvious choices of the scope are,

1. Global, i.e. accessiable from any part of the sequence.

    Can be assigned by user and to be used to pass information between basic sequences
    but it is harder to infer about these values.

2. Basic Sequence.

    These values are created and accessed within each basic sequence.
    Since we do not allow running arbitrary code during the sequence in a way that affects
    the sequence running, assignment of values with the scope of basic sequence
    must be fully controlled and cannot be assigned using arbitrary user code.

For external values, since they are assigned between and sometimes after each basic sequences,
it makes more sense to give these values global scope. Since the user has full control
on these values, the inability to infer these values isn't a problem.

For values that are computed from the property of a sequence,
e.g. the value of a channel at a given time, the scope should be the basic sequence
they are computed from.
Since the assignment and use of these value isn't time ordered,
it is hard to have a semantics for them that can be generalized across basic sequence boundary.
If these values can only be access within the same basic sequence,
we can simply defined these values to be constant within each basic sequence.

The user may still want to use the basic sequence specific variables in other basic sequences.
We can support this by allowing assignment of their value to a global variable.
We can define the time where the assignment happens to be after the basic sequence finishes
which explicitly separates the two different evaluation order (time ordered vs simultaneously).

## Dependency loop check and prevention

For global variables with explicit assignment,
dependency loop isn't a problem since it's always time ordered.

For sequence and pulse parameters,
there are two different orders that can help us eliminating loops.

1. The order of evaluation.

    The value created at an earlier time when creating the sequence cannot possibly rely on
    a value created at a later time. The user could use an earlier value to program a pulse
    that happens at a later time. However, this does not really create a real dependency
    between the two pulses.

2. The order of execution/output.

    For user of basic sequence values that derives from the value of a channel,
    there could be a real dependency between pulses.
    In general, we should make sure that we can determine the evaluation order
    without evaluating anything or equivalently be sure that evaluation is possible
    at compile time without optimization.

    Given our target usecase though, we could simply require the user of the pulse value
    at a given time to be known to happen no earlier than the time of the pulse value.
    This will block some possible usage but I do not expect this to be a huge limitation
    while simutaneously significantly simplifies the loop detection logic.

# Implementation
