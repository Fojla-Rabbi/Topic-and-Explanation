# Stars and Bars: From Non-Negative to Positive Solutions

## Table of Contents

1. [First, understand the basic problem](#1-first-understand-the-basic-problem)
2. [Now, what changes when xᵢ ≥ 1?](#2-now-what-changes-when-xᵢ--1)
3. [The beautiful generalization](#3-the-beautiful-generalization)

---

## 1. First, understand the basic problem

Suppose we want to find the number of non-negative integer solutions of:

```math
x_1+x_2+\cdots+x_k=n
```

where:

```math
x_i\geq 0
```

We have $n$ identical stars and need to distribute them among $k$ distinct groups.

We need $k-1$ bars to separate the groups.

Therefore, we have $n+k-1$ total positions, and we choose $k-1$ positions for bars.

```math
\boxed{\binom{n+k-1}{k-1}}
```

That's our base formula.

---

## 2. Now, what changes when $x_i\geq 1$?

Consider:

```math
x_1+x_2+x_3+x_4=10
```

with:

```math
x_1,x_2,x_3,x_4\geq 1
```

The important difference is that every group must receive at least one star.

Think about it:

* Group 1 must receive at least 1 star.
* Group 2 must receive at least 1 star.
* Group 3 must receive at least 1 star.
* Group 4 must receive at least 1 star.

So, before distributing anything, reserve one star for each group.

### Step 1: Reserve one star for every group

| Group   | Star | Status   |
|---------|:----:|----------|
| Group 1 |  ★   | Reserved |
| Group 2 |  ★   | Reserved |
| Group 3 |  ★   | Reserved |
| Group 4 |  ★   | Reserved |

### Step 2: How many stars remain?

```
10 − 4 = 6
```

We have already distributed 4 stars, one to each group. Only 6 stars remain.

### Step 3: Distribute the remaining 6 stars freely

Now each group can receive zero or more additional stars.

This is exactly the same as solving:

```math
y_1+y_2+y_3+y_4=6
```

where:

```math
y_i\geq 0
```

**Why?**

Because we can define:

```math
\begin{aligned}
y_1&=x_1-1\\
y_2&=x_2-1\\
y_3&=x_3-1\\
y_4&=x_4-1
\end{aligned}
```

Substituting:

```math
(y_1+1)+(y_2+1)+(y_3+1)+(y_4+1)=10
```

Therefore:

```math
y_1+y_2+y_3+y_4=10-4
```

In general:

```math
\boxed{y_1+y_2+\cdots+y_k=n-k}
```

And now we can use our original non-negative formula!

```math
=\binom{(n-k)+k-1}{k-1}
```

Simplifying:

```math
\boxed{\binom{n-1}{k-1}}
```

That's where the positive-integer formula comes from.

---

## 3. The beautiful generalization

You don't actually need separate formulas for every minimum.

Suppose:

```math
x_1+x_2+\cdots+x_k=n
```

and every variable has a minimum requirement:

```math
x_i\geq a_i
```

Simply reserve $a_i$ stars for group $i$.

The remaining stars are:

```math
N=n-\sum_{i=1}^{k}a_i
```

Now distribute these remaining stars freely.

Therefore:

```math
\boxed{\binom{n-\sum a_i+k-1}{k-1}}
```

provided $n\geq\sum a_i$.



# Combination with Repetition = Stars and Bars

Suppose we want to select $k$ objects from $n$ distinct types, where repetition is allowed and order doesn't matter.

Let:

- $n$ = number of distinct types.
- $k$ = total number of objects selected.

Define:

- $x_1$ = number of objects selected from type 1.
- $x_2$ = number of objects selected from type 2.
- $\vdots$
- $x_n$ = number of objects selected from type $n$.

Then:

```math
x_1+x_2+\cdots+x_n=k
```

Since repetition is allowed:

```math
x_i\geq 0
```

This is exactly a Stars and Bars problem.

We have:

- $k$ stars.
- $n-1$ bars.

Therefore, total positions:

```math
k+n-1
```

We choose $n-1$ positions for bars, or equivalently, choose $k$ positions for stars.

Hence:

```math
\boxed{\binom{n+k-1}{n-1}}
```

Or, using your preferred representation:

```math
\boxed{\binom{n+k-1}{k}}
```

Both are equivalent, but the first directly represents choosing the separators.

---

## Final formula reference

| Problem                     | Equation                                   | Answer                                         |
|-----------------------------|--------------------------------------------|------------------------------------------------|
| Combination with repetition | $x_1+\cdots+x_n=k,\ x_i\geq0$              | $\displaystyle\binom{n+k-1}{n-1}$              |
| Positive integer solutions  | $x_1+\cdots+x_n=k,\ x_i\geq1$              | $\displaystyle\binom{k-1}{n-1}$                |
| Minimum constraints         | $x_1+\cdots+x_n=k,\ x_i\geq a_i$           | $\displaystyle\binom{k-\sum a_i+n-1}{n-1}$     |

One notation to consistently remember:

```math
\boxed{x_1+x_2+\cdots+x_n=k}
```

```math
\boxed{\text{Answer}=\binom{n+k-1}{n-1}}
```
