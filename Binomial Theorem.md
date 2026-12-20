# Intuition Behind the Binomial Theorem

Consider the expansion:

$$(a+b)^n = \underbrace{(a+b)(a+b)\cdots(a+b)}_{n\text{ times}}$$

When expanding this expression, we choose **exactly one term from each parenthesis**. Every resulting term therefore contains some number of $a$'s and some number of $b$'s, and their total number must be $n$.

Suppose we want to obtain the term:

$$a^{n-k}b^k$$

This means we need exactly $n-k$ copies of $a$ and $k$ copies of $b$.

There are two intuitive ways to see why its coefficient is $\binom{n}{k}$.

---

## 1. Combination / Choosing Positions

We have $n$ parentheses, and we need to choose exactly $k$ of them from which we take $b$. The remaining $n-k$ parentheses contribute $a$.

Since we are only choosing positions, the order of selection does not matter. Therefore, the number of possible ways is:

$$\boxed{\binom{n}{k}}$$

Each of these choices produces the same term $a^{n-k}b^k$. Hence, its coefficient is $\binom{n}{k}$.

### Example

For $(a+b)^4$, to obtain $a^2b^2$ we need to choose $b$ from exactly 2 of the 4 parentheses. The number of ways is:

$$\binom{4}{2} = 6$$

Therefore, the coefficient of $a^2b^2$ is **6**.

---

## 2. Permutation of Identical Objects

Another way to understand the same thing is through permutations with repetition.

To obtain $a^{n-k}b^k$, we need to arrange:

- $n-k$ identical copies of $a$
- $k$ identical copies of $b$

If all $n$ objects were distinct, the number of permutations would be $n!$.

However, the copies of $a$ are identical, so swapping them does not create a new arrangement. Similarly, swapping copies of $b$ does not create a new arrangement. Therefore, we divide by $(n-k)!$ and $k!$ to remove these duplicate arrangements.

The number of distinct arrangements is:

$$\boxed{\frac{n!}{(n-k)!\,k!}}$$

This is exactly the definition of a combination:

$$\boxed{\frac{n!}{(n-k)!\,k!} = \binom{n}{k}}$$

### Example

To obtain $a^2b^2$, we need to arrange two identical $a$'s and two identical $b$'s. The number of distinct arrangements is:

$$\frac{4!}{2!\,2!} = 6$$

Again, the coefficient is **6**.

---

## 3. Final Result: Binomial Theorem

Both interpretations count the same thing, so the coefficient of $a^{n-k}b^k$ is $\binom{n}{k}$. Therefore:

$$\boxed{(a+b)^n = \sum_{k=0}^{n} \binom{n}{k}\, a^{n-k} b^k}$$

> **Key takeaway:** The binomial coefficient appears because expanding a product of sums is equivalent to either:
>
> 1. Choosing which $k$ positions contribute $b$ out of $n$ positions, or
> 2. Arranging $k$ identical $b$'s and $n-k$ identical $a$'s.
>
> Both approaches lead to exactly the same counting formula:
>
> $$\boxed{\binom{n}{k} = \frac{n!}{k!\,(n-k)!}}$$
