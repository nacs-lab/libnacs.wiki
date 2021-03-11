# Requirement

* Control flow in the sequence
* Changing the sequence value/time/flow using external values
* Conditionally enable/disable steps/pulses
* Use values of a channel at a given time to compute other values to create the sequence
* Execute arbirary code at control flow point
* Precomputable as much as possible
* Determine computability independent of optimization

# Sequence representation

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

## Time unit

In the MATLAB code, the time is recorded in seconds using float64.
However, since we often use smaller time units in the sequence like miliseconds and microseconds
it is sometime inconvenient when, e.g., a wait of 2us and a wait of 5us
does not exactly equal to a wait of 7us.
For this reason, we'll define the time to be a multiple of a small unit,
e.g. `1ps` and record the times using 64bit integers instead.

## Sequence length

An easy bug to have, and one that we have had before with the FPGA backend,
is that the sequence length is not entirely defined by the pulses in the sequence.
There can be wait times that has no pulses following it.
Moreover, iterating over the pulse times is a very inefficient way
to determine the sequence length for two reasons,

1. The timing is actually determined by the steps and not the pulses.

    Time step groups pulses on multiple channels together
    which is an abstraction that's unnecessary/add complexity when computing the values.
    There can be many pulses attached to the same step so scanning through the pulses
    will repeat the same time point multiple times.

2. Many pulses have known timing relation with each other.

    Since the pulses are added in the sequence one after another.
    In fact, for most common sequences,
    there should be very little ambiguity what is the last sequence time.
    While we may still need to scan every pulses on each channel,
    we can save some time by skipping most of the time points
    when determining the sequence length.

It's also worth noting that the total sequence time isn't something
that can be used to construct the sequence since it'll create a dependency loop.
However, the length of the sequence **at a certain point during construction**
can be used to construct later pulses.

# Transformation and optimization

## Dependency loop check and prevention

For global variables with explicit assignment,
dependency loop isn't a problem since it's always time ordered.

For sequence and pulse parameters,
there are two different orders that can help us eliminating loops.

1. The order of evaluation.

    The value created at an earlier time when creating the sequence cannot possibly rely on
    a value created at a later time. The user could use an earlier value to program a pulse
    that happens at a later time. However, this does not really create a real dependency
    between the two pulses. Instead, pulses parameters depends on the evaluation of all values
    but there isn't any back action from the pulse parameter back to the values.

2. The order of execution/output.

    The back action can happen for user of basic sequence values
    that derives from the value of a channel.
    This may create a real dependency between pulses.
    In general, we should make sure that we can determine the evaluation order
    without evaluating anything or equivalently be sure that evaluation is possible
    at compile time without optimization.

    Given our target usecase though, we could simply require the user of the pulse value
    at a given time to be known to happen no earlier than the time of the pulse value.
    This will block some possible usage but I do not expect this to be a huge limitation
    while simutaneously significantly simplifies the loop detection logic.

## Ordering of overlapping/simultaneous outputs/events

In the sequence, the user may inevitably specifying multiple events to happen at the same time
on the same channel. Examples of this include,

1. One ramp in `[t1, t2]` followed by another ramp in `[t2, t3]`,
   the latter should be responsible for the value at `t2` but it should take the old value
   being the value of the previous pulse at `t2`, i.e. the value at `t2` for the first pulse
   will be calculated but won't be used for output.

2. An output and a measure (taking the value of the value at a certain time)
   at exactly the same time.

    In the sequence, this could happen in the code as, e.g.

    ```
    v = s.currentValue(channel1);
    s.add(channel1, v2);
    ```

    or

    ```
    s.add(channel1, v2);
    v = s.currentValue(channel1);
    ```

    I think we should make the two return different values,
    which means that we should also record the order when each events are created in the code.

## Value sorting

For the optimization of values, it is useful to sort them by their dependencies
(i.e. topological sorting), e.g., in order to optimize them in the correct order.
Since the optimizations also generally maintains this order,
we can simply require the values to be sorted on construction
without having to worry about ever sorting them.
Because of this, we'll use the construction order of a value
and we'll require each value to only refer to values that are created before itself.
This requirement is equivalent to the existance of a topological order
and is therefore equivalent to the dependency being loopless.
Therefore, this should not cause any additional requirement then what we need already.
Since the values we have are created by walking the reference chain of objects
created in MATLAB, we should be able to create this order fairly easily.

It is slightly more complicated for the dependency of the values
caused by the dependency between pulses.
The value order still matters here since,
before the optimization, we would like to create placeholder values representing
the value on each channels (i.e. measurements) that are used to compute other values
and we'd like to replace them with concrete values/expressions if the optimizer can do so.
Since we would like an optimization-independent way to determine
the looplessness of the dependency, this is almost equivalent to being able to
determine a unique evaluation order beforehand.
Unfortunately, this is in general impossible.
For example, say we have a measurement `M1` used by a pulse `P1` that's known to be after `M1`,
and another measurement `M2` used by a pulse `P2` that's known to be after `M2`
but we do not know the time ordering between `M1`/`P2` or `M2`/`P1`.
In this case, depending on the timing, the evaluation order may have to be `M1 -> P1 -> M2 -> P2`
or  `M2 -> P2 -> M1 -> P1`
(i.e. there may be a dependency between `M1` and `M2` in either direction).
Since optimization may be able to infer the time order with additional information
and may want to replace either `M1` or `M2` with a more concrete value
that may depend on any of the other values, we cannot set a order from the start.

Because of this, if we want to support optimization of measured values,
we'll have to support sorting of the values.
On the other hand, since we don't need to worry about "getting the order right"
before constructing the values, we can do most of the verification
(e.g. loop detection) of the sequence after we've constructed it in our final representation.

# Error reporting

## General strategy

1. For errors that can be caused by the user input
   (and if we are not expecting to catch it in MATLAB),
   we should be able to raise an error with source code location information.
2. For errors that may be caused by invalid serialized sequence
   but if it is something that the MATLAB code is expected to handle,
   we should raise a error instead of crashing but no detailed debug info is necessary.
3. For errors that should have been caught at an earlier state in the C++ code,
   we can just use an assertion.

## Compile time check

At compile time, we need to check if the requirement listed above are satisfied.
These are checks to make sure the sequence is computable.
This includes,

1. No dependency loop between values (this should be the case by construction)
2. Local values (measurements) are not accessed from a different basic sequence.
3. Measurements are used only by pulses after themselves.

## Runtime check

We already know that the sequence is computable,
but we still need to make sure that the values falls in the correct range.
These checks can only be done at runtime.
These are basically the time assumptions that we use to sort the pulses.
In the real sequence, this would come from two requirements,

1. wait time is (by default) non-negative.
2. step time is positive.

## Context reporting

It is very expensive or even impossible to check for all the violations
while constructing the sequence.

1. The runtime checks are in general impossible to do when global variables are used
2. We'll either need to implement the check in MATLAB
   or to make a roundtrip to C++ on every check, both of which are expensive.
3. Even an incremental check may require repeated walking of the sequence/value structure

Because of this, most of the checks needs to be done after the sequence have been contructed,
which lacks the context information for the origin of the error/violation.
In order to report the error with line numbers/backtraces etc,
we need to record the context during construction and use an ID in the C++ code
to inform the MATLAB code the context of the error.
This requires capturing backtraces for calls that do not error
so we should disable this by default and maybe suggest the user to enable it
to get a better error report.

# Frontend and sequence contruction

When we construct the sequence in MATLAB, the sequence and pulses themselves are
well structured (actually more structured than what we need) and can be easily simplified
to the format we need for optimization and compilation.
However, the values used in these sequences and pulses are represented by a graph of objects.
These includes arguments, constants, local or global variables and values computed from these.
For values that does not reference any arguments, they can be easily translated to `Var`s
(and the optimization will take cares of merging intermediate computations that isn't used by
anyone else). For values that do reference arguments, however, they cannot be individually
translated (since the `Var` format does not allow a value to reference multiple other
functions). Instead, we need to translate a whole tree of objects that is references by
a pulse to a single function. Any node in the tree that does not reference any object
will simply use the corresponding `Var` whereas other nodes will be translated to an instruction
in the function.

For easy deserialization and since the sequence is already capable of sorting the values
by their dependency, we'll store the reference to values using numerical ID instead of pointers.
This makes it much easier to construct from serialization.

# Sequence execution

In order to determine what we need to do to transform the sequence for final execution
we first need to determine what information we need at runtime.
At runtime, the computation we need to do can be divided into two categories,

1. Computing values, determining the timing and start values of pulses.

2. Ramp functions within each pulse.

The first should require less computational power and may involve inter-channel dependency
so it should in general be computed on the host machine in one go before passing the results
to different backends which may involve sending information to other machines/processes.
This computation is also harder to parallize (possible but may not worth the effort).

The second is channel (and therefore backend) specific
with no interaction/dependency between different channels.
More points needs to be computed and it can also be done in parallel for different backend
and potentially even for different channels in the same backend if allowed by the backend.

## Information passing

In order to pass the information between the two steps, we should use a global array of values.
This array will be referenced by the ramp functions as well as the pulses.
The first step will generate an update list that'll be send to each backends.
We may want to also create a pre-backend or pre-device array that is a subset of the global one
so that the backend does not need to store data that is not useful for itself.
For backends that always runs on the host (e.g. the FPGA backend)
we may allow it to simply use the global one without creating a copy.
This may be a decision we can simply let the backend to implement
(i.e. pass the reference of the array to the backend
 along with the marking of which ones it needs,
 and at after the first step computation, let the backend generate the update info itself).

## Value sharing between basic sequences

After sequence optimization, all the values should either be constant
that are used directly in the sequence, which can be shared in the global array,
or ones that relies on global or local variables.
These non-const values are the ones we need to compute in step 1 and
they always needs recomputing for each basic sequences
(though if a global variable did not change,
 we don't need to recompute everything it depends on).
On the other hand, we should record whether any non-global values are used by each sequence
so that we can reduce the size of the global array by reusing slots that aren't used
in another sequence.

## Code sharing between the steps

Code sharing is in principle possible between the two steps for backends that execute
on the host machine. However, the set of function used in step 2 should not overlap
with that of step 1 so this should not be needed.
It is certainly possible to share the same LLVM execution context though.

## Evaluation order of step 1

Due to the dependencies between the values,
it is important to evaluate them in the correct order.
For simple value dependencies (i.e. the one tracked by `Env`/`Var`)
we can compute the dependency graph very easily.
Things can become more complicated for other implicit dependencies, i.e. for `extern` `Var`s,
This includes,

1. Global variables

    These values are set by the user code so they are not affected by any of our computation.
    Because of this, these should be very easy to deal with.
    The only complexity is that we may want to avoid recompute values
    if a global variable didn't change.

2. Local variables (measure)

    This is the difficult one. As shown in the [previous example](#value-sorting)
    the evaluation order cannot be statically determined in general.
    However, since the value of a measure can only be used pulses after the current one,
    we can garantee that if we evaluate everything else, the first yet-to-be-determined measure
    must not have any pulses before it (since any unknown pulse at this point
    depends on a measure either implicit or explicitly and must not come before
    the measure) so we can directly compute it's value.
    After evaluating each measure, we need to evaluate all the values that can now be
    evaluated before determining the value of the next measure.

3. Start values of a pulse

    These are similar to measures, in that this is also the value of a channel at runtime.
    Therefore, this has the same property that the first unknown start value
    can be directly evaluated without any possiblity of another pulse happens before it
    and changes it's value.
    Moreover, and different from measures, the start value cannot be used to compute the timing
    of any pulses directly (without going through a measure) so we can keep evaluating
    the start values until we hit the first measure.
    (Note though that this must be done simultaneously on all channels.
     A measure on a different channel may affect the start value of a pulse
     even if there is no measure on this channel).

    Implementation wise, we can create a slot for these values automatically
    similar to that for the measures. This way we can let the functions to load
    the values automatically similar to how we'll let them load other runtime values,
    without having to let the runtime code to check and pass in the values.

To summarize, the evaluation order we need to follow at runtime is,

1. Evaluate all the values that can be evaluated
2. Compute the start values from t=0 forward until we hit the first measure
3. Evaluate the measure and go back to 1
4. Repeat until all values used in the basic sequence are evaluated.

# Sequence compilation

The compilation step is necessary to translate the sequence from the format after optimization
to the format we need to do the runtime evaluation described above.
A few steps are needed.

1. Find values that are either constant or only depend on global variables

    Construct a dependency graph of these values.
    These will be evaluated first for each basic sequences and we can implement
    check to only re-evaluate values that has changed.
    Also perform constant merging in this step so that each unique constant value
    in ths sequence only occupy one slot.
    These slots are shared among all sequences.
    The constant value ones will be marked as such so that the backends
    can take advantage of it.

2. For each basic sequence

    All the values that have not been covered yet are basic sequence specific
    which means that they can reuse slots for other basic sequences
    and they are known to be used in the corresponding basic sequence
    and always needs to be reevaluated (i.e. we don't need to check if they are used).
    (Also note that it is possible that the value of some of these aren't being used
    but figuring that out requires looking into the functions
    which I don't really want to do. It should also be possible to keep track of changes
    of these values but that's also in general more complex than what I want to deal with...)

    1. Assign a local variable for each of the pulse start value needed.

        Do another round of pulse order optimization to find pulses and measures
        that are functions of these (i.e. ones with known time order).

    2. Given the known pulse order, identify all the values that can be computed from
       the start value of the sequence and assign each of them a slot.

        These values will be computed without looking at the pulse order.
        The order or compute these values can also be determined statically.

    3. Construct the dependency graph of the rest of the variables
       so that we can compute all the computable values when we determined the
       value of a local variable.

3. Construct the sequence for each backend/device.

    Each basic sequence consists of only output pulses with all the pulse parameter
    being references to the global array.
    The pulse value will either be a reference to the global array
    or an LLVM function pointer representing a ramp.
    The first argument of the LLVM function will be the time
    and the rest will be reference to the global array.
    The backend will be responsible to compile this function to an executable format,
    e.g. by passing the global array as a pointer and let the function load
    from the correct location from the global array.

## Dependency tracking

Based on the steps above, we need to track the following dependencies to be used at runtime,
(in addition to the dependency we can track at compile time and turn into an evaluation order)

1. Global values that dependents on certain global variables

    So that we'll only recompute ones that are changed.

2. Global values that are used in basic sequences

    So that we'll only recompute ones that are used.

3. The values that depends on measures and pulse start values.

    So that we can compute all the values that can be computed
    when we determine the value of each measure.

For each of these, we would like to precompute the order of evaluation
that will satisfy the dependency as much as possible.
We would also like to avoid having to iterate through the dependency tree recursively.

To achieve these goals, we can sort the values by their topological order
and always evaluate what we can evaluate in this order
(we may skip the ones that we can't evaluate yet or don't need).
This way, any used values that can be evaluated will always be evaluated
after all its dependencies.

For tracking changes of global variables we can assign each global variable
and global value an age as well as storing the global variable each global value depends on.
Between the basic sequences, if any global values are updated, the current age will be
increased by 1 and the age of all global values that are changed updated to this age.
We'll also store within each basic sequence the global values that is used.
When computing for a basic sequence, we will scan through this list in the topological order
(of the dependency tree), if the age of a value is less than one of its dependencies
it's value will be recomputed and it's age updated to the current one.

For local variables (measure and pulse start value) we will record all the values that depends
on them in the sorted order and count the number of incoming dependencies for each value.
At runtime, when the value of each local variable is known, we will scan through
the list of dependent in order and decrease the counter by 1, when the counter reaches 0
the value can be evaluated.
