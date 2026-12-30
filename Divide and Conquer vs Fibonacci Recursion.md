# Divide and Conquer vs Fibonacci Recursion

> Both functions call themselves twice. Both draw a binary tree. Yet one runs in $O(n)$ time and the other in exponential time. **Why?**

---

## 0. The Whole Idea in One Formula

To find the complexity of any recursion, draw its tree and add up the cost level by level:

$$
\text{Total cost}=\sum_{\text{levels}}\Big(\text{number of nodes}\Big)\times\Big(\text{work per node}\Big)
$$

Everything below is just this formula applied to two different trees.

| | Divide and conquer (our code) | Fibonacci |
|---|---|---|
| Nodes per level | doubles | doubles |
| Work per node | **shrinks** (each node owns a smaller piece) | stays $O(1)$ |
| Work per level | **constant** | **doubles** |

---
- [Problem](https://codeforces.com/contest/2301/problem/C)
  
## 1. The Code

Given an array and an integer $k$, this code goes bit by bit from the highest bit to the lowest, splitting the numbers into those with the current bit `1` and those with the bit `0`.

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

int k;

ll f(vector<int> &v, int bit) {
    if(bit < 0) return 0;

    vector<int> zero, one;
    for(int i = 0; i < v.size(); i++) {
        if(v[i] >> bit & 1) {
            one.push_back(v[i]);
        }
        else zero.push_back(v[i]);
    }

    if(one.size() >= k && zero.size() >= k) {
        return min(f(one, bit - 1), f(zero, bit - 1));
    }
    if(one.size() >= k) {
        return f(one, bit - 1);
    }
    if(zero.size() >= k) {
        return f(zero, bit - 1);
    }
    else {
        return (1LL << bit) + f(v, bit - 1);
    }
}

void solve() {
    int n;
    cin >> n >> k;

    vector<int> a(n);
    for(int i = 0; i < n; i++) {
        cin >> a[i];
    }

    ll ans = f(a, 21);
    cout << ans << '\n';
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int t = 1;
    cin >> t;

    while(t--) {
        solve();
    }

    return 0;
}
```

Each call does one loop over its own array `v`, so **a node costs $O(\text{size of its array})$**.

---

## 2. The Recursion Tree of the Divide and Conquer

Take $n=16$ elements. Every node is written as `[how many elements it holds]`.

```text
                      [16]
            ┌───────────┴───────────┐
           [8]                     [8]
      ┌─────┴─────┐           ┌─────┴─────┐
     [4]         [4]         [4]         [4]
   ┌──┴──┐     ┌──┴──┐     ┌──┴──┐     ┌──┴──┐
  [2]   [2]   [2]   [2]   [2]   [2]   [2]   [2]
   ⋮     ⋮     ⋮     ⋮     ⋮     ⋮     ⋮     ⋮
```

- **Level 0:** 1 node × 16 elements = **16**
- **Level 1:** 2 nodes × 8 elements = **16**
- **Level 2:** 4 nodes × 4 elements = **16**
- **Level 3:** 8 nodes × 2 elements = **16**
- **And so on:** one level per bit (22 levels in total), and every level still costs **16**.

Read it row by row:

- **Nodes** double at every level: $1,2,4,8,\ldots$
- **Elements per node** halve at every level: $16,8,4,2,\ldots$
- Their product is **always 16**, so every level costs exactly $n$.

$$
\underbrace{2^{\ell}}_{\text{nodes at level }\ell}\ \times\ \underbrace{\frac{n}{2^{\ell}}}_{\text{work per node}}\ =\ n
$$

The nodes multiply, but each node gets lighter at exactly the same rate. They cancel out.

### But real inputs don't split evenly

The tree above is the clean picture. On a real input the split might be $7$ and $9$ instead of $8$ and $8$:

```text
              [16]
        ┌───────┴───────┐
       [7]             [9]
    ┌───┴───┐       ┌───┴───┐
   [3]     [4]     [5]     [4]
```

- **Level 0:** 16 = **16**
- **Level 1:** 7 + 9 = **16**
- **Level 2:** 3 + 4 + 5 + 4 = **16**

The shape changes, but **the total on each level is still 16**. This is the conservation law of divide and conquer:

> The children split the parent's elements between them. Nobody gets copied.

### Why can a level never cost more than $n$?

Look at the three branches of the code:

| Situation | What the code does | Total elements on the next level |
|---|---|---|
| both `one` and `zero` have at least $k$ elements | recurses into **both** | `one` + `zero` = `v` $\Rightarrow$ **unchanged** |
| only one side has at least $k$ elements | recurses into **that side** | at most `v` $\Rightarrow$ can only **shrink** |
| neither side has $k$ elements | recurses on the same `v` (adds $2^{bit}$) | exactly `v` $\Rightarrow$ **unchanged** |

In no case does the total grow. So **every level costs at most $n$**.

### How many levels are there?

Each call lowers `bit` by one, starting from `bit = 21` and stopping at `bit < 0`:

$$
21,\ 20,\ 19,\ \ldots,\ 1,\ 0\ \Longrightarrow\ 22\ \text{levels}
$$

The depth is decided by the **number of bits**, not by how the sizes split. Even if a node shrinks to a single element, it simply continues as a chain of one-element nodes, each costing $O(1)$ and still inside the "at most $n$ per level" budget.

### The complexity

$$
\text{Total}=\underbrace{22}_{\text{levels}}\times\underbrace{n}_{\text{work per level}}=22n
$$

$$
\boxed{O(nB)\quad\text{where }B=22\text{ is the number of bits, so it is }O(n)}
$$

---

## 3. The Recursion Tree of Fibonacci

```cpp
ll fib(int n) {
    if(n <= 1) return 1;
    return fib(n - 1) + fib(n - 2);
}
```

(The base case returns $1$ only so that every leaf is counted as one call.)

Here is the tree for `fib(5)`:

```text
                                   fib(5)
                       ┌──────────────┴───────────────┐
                    fib(4)                         fib(3)
              ┌────────┴────────┐               ┌─────┴─────┐
           fib(3)            fib(2)          fib(2)      fib(1)
        ┌─────┴─────┐       ┌───┴───┐       ┌───┴───┐
     fib(2)      fib(1)  fib(1)  fib(0)  fib(1)  fib(0)
    ┌───┴───┐
 fib(1)  fib(0)
```

- **Level 0:** 1 call × O(1) = **1**
- **Level 1:** 2 calls × O(1) = **2**
- **Level 2:** 4 calls × O(1) = **4**
- **Level 3:** 6 calls × O(1) = **6**
- **Level 4:** 2 calls × O(1) = **2**

Total number of calls: $1+2+4+6+2=15$. Level 3 has $6$ calls instead of $8$ because the `fib(1)` on level 2 is already a leaf and stops there.

Now look at the **content** of the nodes, not only the shape:

| Subproblem | Times it is computed |
|---|---:|
| `fib(5)` | 1 |
| `fib(4)` | 1 |
| `fib(3)` | **2** |
| `fib(2)` | **3** |
| `fib(1)` | **5** |
| `fib(0)` | **3** |

`fib(3)` appears under `fib(5)` **and** under `fib(4)`. The children of different nodes **overlap**, so the same work is done again and again.

### The complexity

Each call does $O(1)$ work, and the number of calls roughly doubles at every level, for about $n$ levels:

$$
1+2+4+8+\cdots+2^{n}=2^{n+1}-1\ \Longrightarrow\ O(2^n)
$$

The exact growth is slightly smaller, with $\varphi$ the golden ratio:

$$
T(n)=T(n-1)+T(n-2)+1\ \Longrightarrow\ \boxed{\Theta(\varphi^{n})},\qquad \varphi=\frac{1+\sqrt5}{2}\approx1.618
$$

To feel the difference: `fib(40)` makes $331{,}160{,}281$ calls, while the divide and conquer above on $n=2\times10^5$ numbers does about $22\times200000=4.4$ million loop steps.

---



So the sentence to remember is:

> **"Calls itself twice" does not mean exponential.**
> Ask what the two children receive. If together they receive **the parent's input once** (a partition), every level costs the same. If together they receive **more than the parent's input** (overlap), the levels get more and more expensive.

The same law explains the famous examples:

- **Merge sort**: halves of the array, work $n$ per level, $\log n$ levels, so $O(n\log n)$.
- **Binary search**: only one child, so $O(\log n)$.
- **Fibonacci**: overlapping children, so exponential. (Memoization removes the overlap and makes it $O(n)$.)

---

## 5. The One-Line Change That Would Make Our Code Exponential

Suppose a careless version sent the **whole array** to both children:

```cpp
return min(f(v, bit - 1), f(v, bit - 1));   // both children get ALL of v
```

Now nothing is partitioned, so every node keeps all $n$ elements:

```text
                       [n]
            ┌───────────┴───────────┐
           [n]                     [n]
      ┌─────┴─────┐           ┌─────┴─────┐
     [n]         [n]         [n]         [n]
   ┌──┴──┐     ┌──┴──┐     ┌──┴──┐     ┌──┴──┐
  [n]   [n]   [n]   [n]   [n]   [n]   [n]   [n]
   ⋮     ⋮     ⋮     ⋮     ⋮     ⋮     ⋮     ⋮
```

- **Level 0:** 1 node × n elements = **n**
- **Level 1:** 2 nodes × n elements = **2n**
- **Level 2:** 4 nodes × n elements = **4n**
- **Level 3:** 8 nodes × n elements = **8n**
- **And so on:** 16n, 32n, 64n, ... doubling for 22 levels.

$$
\text{Total}=n(1+2+4+\cdots+2^{21})\approx n\times2^{22}
$$

The code looks almost identical, but the cost jumps from $22n$ to about $4\times10^6 n$. The only thing that changed is **partition versus overlap**.

---

## 6. A 3-Question Checklist for Any Recursion

Before trusting a recursion, draw its tree and answer:

1. **How many nodes are on level $\ell$?** (usually $2^{\ell}$ for two calls)
2. **How much work does one node do?** Does it shrink with depth, or stay constant?
3. **How many levels are there?** ($\log n$, the number of bits, or $n$?)

Multiply the answers, then add up over the levels.

| Nodes $\times$ work per node | Per level | Typical result |
|---|---|---|
| $2^{\ell}\times\dfrac{n}{2^{\ell}}$ | $n$ | $O(n\times\text{levels})$ |
| $2^{\ell}\times1$ | $2^{\ell}$ | exponential |

---

## Summary

> In divide and conquer, **the children share the parent's elements**, so each level costs $n$ and the total is $n\times\text{levels}$.
> In Fibonacci, **the children repeat each other's work**, so each level costs twice the previous one and the total is exponential.
