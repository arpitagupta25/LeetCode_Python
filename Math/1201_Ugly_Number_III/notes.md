# Ugly Number III

## Difficulty

Medium

## Pattern

Binary Search on Answer / Mathematical Counting

## Concepts Used

- Binary Search
- GCD (Greatest Common Divisor)
- LCM (Least Common Multiple)
- Inclusion-Exclusion Principle
- Counting Multiples
- Search Space Reduction

## Approach

Instead of generating every ugly number one by one, use Binary Search to find the nth ugly number efficiently.

An ugly number is a positive integer divisible by at least one of `a`, `b`, or `c`.

- First, calculate the LCM of every pair: `LCM(a,b)`, `LCM(b,c)`, and `LCM(a,c)`.
- Calculate the LCM of all three numbers: `LCM(a,b,c)`.
- Use the Inclusion-Exclusion Principle to count how many numbers from `1` to a given number `mid` are divisible by at least one of `a`, `b`, or `c`.
- Initially, count multiples of `a`, `b`, and `c` separately.
- Subtract the common multiples using pairwise LCM values to avoid double-counting.
- Add the multiples of the LCM of all three numbers because they were subtracted more than once.
- Apply Binary Search on the answer to find the smallest number for which the count of ugly numbers is greater than or equal to `n`.
- If the count is less than `n`, search the right half.
- Otherwise, search the left half.
- When `low` becomes equal to `high`, that value is the nth ugly number.

## Time Complexity

Overall = O(log M), where M = 2 × 10⁹.

Each Binary Search iteration performs a constant number of GCD, LCM, and counting operations.

## Space Complexity

O(1)

Only a fixed number of variables are used.

## Mistakes I Made

- Initially tried to generate ugly numbers one by one using a `for` loop.
- Used `range(2, b+c)`, assuming the answer would be within that range.
- Checked `n == 0` before decrementing it, which caused an incorrect output.
- Did not consider that the nth ugly number could be much larger than `b+c`.
- Initially thought LCM would determine the maximum number up to which I needed to search.
- Found the LCM but didn't initially understand how to use it to count overlapping multiples.
- Didn't account for duplicate counting when a number was divisible by more than one of `a`, `b`, and `c`.
- Initially overlooked the Inclusion-Exclusion Principle.
- Learned that Binary Search can be applied directly to the answer instead of searching through an array.

## Similar Questions

- Ugly Number II
  
