# Day 2

Hope you're ready for some math!

## Part 1

First, let's get our input into a string: 

```js
// Convert input program into a string.
const PROGRAM = document.querySelector("pre").innerText.trim();
```

Something I'd like to do for this solution is make it generic, so if the order or set of color waypoints were to change, our solution would still work. This'll removes some "magic numbers" from our code! Start by defining the instruction set and a more readable name for its size: 

```js
const INSTRUCTION_SET = "roygbv";
const BASIS = INSTRUCTION_SET.length;
```

For solving Part 1, no matter what, we have to iterate through the whole input at least once. So if we're going to be iterating, why don't we just keep a running total of the distance covered as we see each step? This'll get us our answer in *O(n)* linear time, and we've already established there's no faster way of getting all the input, so it's already optimal!

Now we need a way of determining how far each subsequent instruction takes us. Of note is that the index of each instruction in our instruction set is *almost* the distance it'd take us if we are on Red: Red takes us 6 steps (though its index is 0), and Orange through Violet take us 1 through 5 steps (same as their indices), respectively. The only snag is we need to also consider which color we're stepping from.

The most straightforward solution is probably to track which color we're on and have some mapping from `(CurrentColor, NextColor) -> Distance`. But we don't need to even keep track of our current color! The modulus `TotalDistance % InstructionSetSize` yields 0 through 5, again an index, this time representing the color we're currently on... which happens to also represent how much *less* distance we can cover based on an instruction's index (e.g., where Red (index 0) to Violet (index 5) travels 5, Orange (index 1) to Violet travels 4 like `EndIndex - StartIndex`).

So vaguely (as long as we wrap 0's to 6's), we can represent our step size as `StepSize = (StepIndex - CurrentIndex) % InstructionSetSize`, again using a modulus to wrap negative values to positive. Combined, that's: `StepSize = (StepIndex - (TotalDistance % InstructionSetSize)) % InstructionSetSize`. But when it comes to moduli, doing it twice is ultimately redundant. This simplifies to: `StepSize (StepIndex - TotalDistance) % InstructionSetSize`.

Again note that we still need to wrap 0's up to 6's (or generically, `InstructionSetSize`'s), which is most cleanly done by imperatively handling that case separately: `if StepSize <= 0: StepSize = StepSize + InstructionSetSize`. (This also handles the JavaScript-specific modulo behavior where it can return negative values -5 through -0 if the LHS is negative.)

One note about getting `StepIndex`: We could repeatedly search for an instruction's index in our instruction set, but that's a little wasteful! Let's establish a direct mapping from instruction to ID: 

```js
// Prep a mapping from instruction -> step size.
// Could just write this out manually, but it's nice to generalize!
// In this case, step size is also the 0-based index of the
//  instruction color in the repeating "roygbv" pattern.
const stepSizeMap = {};
for (let index = 0; index < BASIS; index++) {
    stepSizeMap[INSTRUCTION_SET[index]] = index;
}
```

And with that, we can apply our math to tally up our total distance: 

```js
// Step through the input program and add up the total distance covered.
// This doesn't rely on keeping track of which colored waypoint we're on at each step,
//  since the modulus of our total distance represents that information already!
// Note that JavaScript's modulo operator allows negative results, and moduli are
//  inherently 0-based, so if we're not careful we could get a step size from -5 through 0
//  (or even -0). To cover these cases, we just add another 6 if needed.
let totalDistance = 0;
for (const instruction of PROGRAM) {
    const stepSize = (stepSizeMap[instruction] - totalDistance) % BASIS;
    totalDistance += stepSize + (stepSize <= 0 ? BASIS : 0);
}
console.log("Part 1 answer:", totalDistance);
```

And that gets us our answer to Part 1!

## Part 2

Hoo boy, buckle up for a *bunch* of over-analysis! Now we need to optimize the order of our given program's instructions to maximize the distance covered. Thankfully, the problem explains overtly how to do this: Do all Red instructions first, then all Violet, then all Blue, then all Green, then all Yellow, and then all Orange. By repeating colors as much as possible (starting with Red because we start on Red), almost all steps go the maximal 6 distance. And by going in reverse order when changing instructions, all non-repeating steps go as far around the repeating "roygbv" pattern as possible at their transitions (usually a distance of 5).

[Joshua Chen's](https://joshcena.com/notes/aoc/2026/2/) writeup on his solution points out that this is a greedy algorithm, and interestingly the problem just tells you how to apply it without you needing to work it out yourself. Easier for us!

Now for Part 2, notice that we don't *actually* need to find the optimum instruction set, we just need to find the maximum distance we can go. This let's us do some math. :)

Almost all instructions can contribute their maximal distance of 6 when applied back-to-back, so at least all but one of each instruction's occurrences will add 6. However, when switching from one instruction to the next (e.g., Red to Violet), that transition step is slightly less than 6. But *how much* less? We didn't rely on tracking our current colored waypoint before, so we're sure not going to start now!

In general, we can assume that we'll have at least 1 of each instruction, and the first of each non-starting instruction will have to make a transition contributing a distance of 5 instead of 6. But if there's a gap from an instruction not appearing at all in the input, the next transition will be 1 less for each missing instruction. For example:
1. If we're only missing Violets, the transition from Reds has to be a step size of 4 from Red to Blue. That's 1 less than the maximal step size of 5 if we had a Violet.
2. If we're missing Violets and Blues, the transition from Reds will be a step size of 3 from Red to Green instead. That's 1 less for *each* missing instruction!

So, for all non-starting instructions that we need to transition to, we can prematurely assume they will contribute their optimal 5 distance. That is, we start by adding `5 * (InstructionSetSize - 1)`. ...But that 5 also happens to be defined as one less than the instruction set size, so even more generically, we add `(InstructionSetSize - 1)^2`.

Then, for each non-starting instruction we find 0 occurrences of, we remove that assumed 5 distance, plus another because it contributes to a later sub-maximal transition. That is, we subtract 6 (which is `InstructionSetSize`).

But doing this, you might find an answer that's 1-5 fewer than correct. Why? When subtracting 6 for a missing non-starting instruction, we assumed that the 6th extra distance would *always* come before a later instruction. But what if we've already factored all of the instructions? Then the current missing instruction should just remove 5 instead.

To do that though, we'd have to look ahead if there are no upcoming instructions, or keep a rolling count of how many trailing instructions are missing. But there's a slightly easier way.

All this arithmetic works identically no matter what order we handle the non-starting instructions, so we could go the other way (i.e., Orange through Violet rather than Violet through Orange)! This way, we can start by only removing 5 for each missing non-starting instruction, but after we've seen our first non-starting instruction, remove 6 for any missing instructions later on. And once more, note that 5 and 6 here are derived from `InstructionSetSize - 1` and `InstructionSetSize`, so we'll be using those for generality.

...Hopefully that all makes sense! Now let's apply it.

We'll need to count the occurrences of each color waypoint instruction, again iterating the input: 

```js
// Count the number of occurrences of each instruction.
// Again, could shape this object manually, but it's nice to generalize!
const instructionCountsMap = {};
for (const instruction of INSTRUCTION_SET) {
    instructionCountsMap[instruction] = 0;
}
for (const instruction of PROGRAM) {
    instructionCountsMap[instruction]++;
}

// We won't need to key off the instructions themselves later, just the counts
//  based on indices, so we move the counts into an array.
// We could've done this while iterating the input, but that's a *lot* more
//  repeated conversions from instruction to index, which is slightly slower.
const instructionCounts = [];
for (let index = 0; index < BASIS; index++) {
    instructionCounts.push(instructionCountsMap[INSTRUCTION_SET[index]]);
}
```

(We could modify our Part 1's iteration to do this at the same time, but for the sake of keeping Parts 1 and 2 cleanly separated, I'm choosing not to. This could also be written a little more concisely by jumping directly to constructing the `instructionCounts` array or by omitting the `for (const instruction of INSTRUCTION_SET)` loop and doing conditional addition in the `for (const instruction of PROGRAM)` loop, but as-is should be best for minimizing the work the biggest loop has to do each iteration.)

Now, let's apply our math and get our answer to Part 2!

```js
// Immediately add the starting instruction's contribution and step through
//  the non-starting instruction's contributions in reverse optimal order
//  (forwards, Orange through Violet), calculating the maximum possible distance.
let maximumDistance =
    BASIS * instructionCounts[0] // Starting instruction's contribution.
    + (BASIS - 1)**2; // Our assumed non-starting instructions' contributions at the transitions.
let yetToSeeNonStartingInstruction = true;
for (let index = 1; index < BASIS; index++) {
    const count = instructionCounts[index];

    // Because we already assume transition contributions, this handles: 
    //  1. Any repeated instructions' maximal 6 contributions (if count > 1).
    //  2. Not double-counting already-assumed transition contributions
    //     (if count >= 1).
    //  3. Removing erroneously-assumed transition contributions for missing
    //     instructions, and factoring the resulting offset effect for the
    //     next transition (if count == 0).
    maximumDistance += BASIS * (count - 1);

    // But if we do #3 and we've yet to see a non-starting instruction,
    //  we ought to have only removed 5, since there is no next transition to
    //  receive an offset effect. Let's add that back on if needed, and
    //  otherwise keep track if we've now seen a non-starting transition.
    if (yetToSeeNonStartingInstruction) {
        if (count) {
            yetToSeeNonStartingInstruction = false;
        } else {
            maximumDistance++;
        }
    }
}
console.log("Part 2 answer:", maximumDistance);
```
