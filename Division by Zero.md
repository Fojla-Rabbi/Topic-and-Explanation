# Handling Division by Zero

Whenever you have an equation like:

$$A \cdot B = C$$

and want to isolate $A$ by dividing both sides by $B$, **first consider the case where $B = 0$**.

## Case 1: $B \neq 0$

Division is valid, so:

$$A = \frac{C}{B}$$

## Case 2: $B = 0$

Go back to the original equation:

$$A \cdot 0 = C \implies 0 = C$$

Now there are two possibilities:

- If $C \neq 0$: **No solution exists.**
- If $C = 0$: **Every value of $A$ is a valid solution.**

## General Habit

Whenever you encounter division in an equation:

1. Identify the denominator.
2. First check whether the denominator can be zero.
3. If it is zero, substitute it into the original equation.
4. Determine whether there are no solutions or whether all values are valid.
5. If it is non-zero, proceed with the division.

> **Remember:** Never divide blindly. Always handle the zero-denominator case using the original equation before proceeding with division.

This pattern frequently appears in competitive programming, especially in algebra, number theory, and mathematical problem-solving.
