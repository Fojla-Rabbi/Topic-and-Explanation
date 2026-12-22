# Catalan Numbers — A Conceptual Guide for Competitive Programming

---

## 1. The Central Idea: Valid Arrangements

Imagine you have:

- 3 opening brackets: `(((`
- 3 closing brackets: `)))`

How many valid bracket sequences can you make?

Some possible sequences:

- `((()))` ✓
- `(()())` ✓
- `(())()` ✓
- `()(())` ✓
- `()()()` ✓

There are exactly **5**.

But consider:

- `())(()` ✗
- `())()(` ✗
- `)(()()` ✗

Why are they invalid?

A valid bracket sequence must satisfy two conditions:

1. At every point, the number of opening brackets must be at least the number of closing brackets.
2. At the end, both counts must be equal.

For example:

`(()())`

Track the balance:

| Character | ( | ( | ) | ( | ) | ) |
|---|---:|---:|---:|---:|---:|---:|
| Balance | 1 | 2 | 1 | 2 | 1 | 0 |

This is the first important observation:

**Catalan numbers count arrangements where a running balance must never become negative and must finish at zero.**

The first few Catalan numbers are:

| n | Catalan number |
|---:|---:|
| 0 | 1 |
| 1 | 1 |
| 2 | 2 |
| 3 | 5 |
| 4 | 14 |
| 5 | 42 |
| 6 | 132 |

We write them as $C_0,C_1,C_2,\ldots$.

---

## 2. Deriving the Catalan Formula

Now let's derive the formula instead of memorizing it.

We know we need to arrange $n$ opening and $n$ closing brackets.


## Part 1: Understanding Total Arrangements

Suppose we have 3 opening brackets and 3 closing brackets:

`(((` and `)))`

We need to arrange all 6 characters.

We only need to decide which 3 of the 6 positions will contain opening brackets. The remaining 3 positions automatically contain closing brackets.

For example:

`( ) ( ( ) )`

We can represent this as:

| Position | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Character | ( | ) | ( | ( | ) | ) |

So the number of possible arrangements is:

$$
\binom{6}{3}=\frac{6!}{3!3!}=20
$$

Why?

We have 6 positions and choose 3 positions for opening brackets.

There are 20 such choices.

Of these 20 arrangements, only 5 are valid.

Therefore:

$$
\text{Valid}=\text{Total}-\text{Invalid}
$$

Our entire task is now to count the invalid arrangements.

---

## Part 2: Understanding Invalid Arrangements

Let's define balance:

- Opening bracket `(` adds 1.
- Closing bracket `)` subtracts 1.

A valid sequence must never have negative balance.

Consider these examples:

### Example A: Valid

`(()())`

Balance:

$$
1 \rightarrow 2 \rightarrow 1 \rightarrow 2 \rightarrow 1 \rightarrow 0
$$

### Example B: Invalid

`())(()`

Balance:

$$
1 \rightarrow 0 \rightarrow -1 \rightarrow 0 \rightarrow 1 \rightarrow 0
$$

Balance becomes −1. This is invalid.

Now here's the key observation.

Every invalid sequence has a first position where its balance becomes negative.

At that position, the sequence has used one more closing bracket than opening bracket.

For example:

`( ) ) ( ( )`

The balance is:

| Position | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Character | ( | ) | ) | ( | ( | ) |
| Balance | 1 | 0 | -1 | 0 | 1 | 0 |

The first negative balance occurs at position 3.

At that point:

- Opening brackets used = 1
- Closing brackets used = 2

There is one extra closing bracket.

### The Reflection Trick

This is the clever part of the derivation.

Take the part of the sequence up to and including the first negative balance, and swap every bracket:

- `(` becomes `)`
- `)` becomes `(`

Our example:

Original:

`( ) ) | ( ( )`

Swap the first three brackets:

`) ( ( | ( ( )`

Result:

`)( ( ( ( )`

Or without spaces:

`)(((()`

Let's count the brackets in the resulting sequence:

- Opening brackets = 4
- Closing brackets = 2

Originally we had 3 of each. After swapping the prefix, we have one extra opening bracket.

So every invalid sequence can be transformed into a sequence containing:

- $n+1$ opening brackets
- $n-1$ closing brackets.

For $n=3$, that means 4 opening and 2 closing brackets.

How many such arrangements exist?

Choose 4 positions among 6:

$$
\binom{6}{4}=15
$$

Or equivalently:

$$
\binom{6}{2}=15
$$

**Why does this count exactly the invalid sequences?**

Because the transformation is reversible.

For any sequence with 4 opening and 2 closing brackets, find its first position where the balance reaches +1. Swap all brackets up to that position. You get exactly one invalid sequence, whose first negative balance occurs at that position.

So this is a one-to-one mapping, not just a similarity.

Therefore:

$$
\boxed{\text{Invalid arrangements}=\binom{2n}{n+1}}
$$

And hence:

$$
C_n=\binom{2n}{n}-\binom{2n}{n+1}
$$

For $n=3$:

$$
C_3=20-15=5
$$

That explains the invalid count.

---

## Part 3: Now the Catalan Formula Becomes Easy

We have:

$$
C_n=\binom{2n}{n}-\binom{2n}{n+1}
$$

Replace the second term using the identity:

$$
C_n=\binom{2n}{n}
-\binom{2n}{n}\frac{n}{n+1}
$$

Take the common factor:

$$
C_n=\binom{2n}{n}
\left(1-\frac{n}{n+1}\right)
$$

Inside the bracket:

$$
1-\frac{n}{n+1}=\frac{1}{n+1}
$$

Finally:

$$
\boxed{C_n=\frac{1}{n+1}\binom{2n}{n}}
$$

This is the Catalan number formula.

---


### The Catalan Formula

$$
\boxed{C_n=\frac{1}{n+1}\binom{2n}{n}}
$$

Or equivalently:

$$
\boxed{C_n=\frac{(2n)!}{n!(n+1)!}}
$$

For $n=3$:

$$
C_3=\frac{1}{4}\binom{6}{3}
=\frac{20}{4}=5
$$

That's where the formula comes from: total arrangements minus invalid arrangements.

---

## 3. Another Derivation: The Most Useful DP Recurrence

The formula is useful, but the recurrence is arguably even more important for problem-solving.

Consider a valid bracket sequence containing $n$ pairs.

It must start with an opening bracket `(`.

That opening bracket has a particular matching closing bracket `)`.

The sequence must therefore look like:

$$
(\quad A\quad )\quad B
$$

Here:

- $A$ is the valid sequence inside the first matching pair.
- $B$ is the valid sequence after that pair.

Suppose $A$ contains $i$ pairs.

Then $B$ must contain $n-1-i$ pairs.

How many possibilities?

- Ways to construct $A$: $C_i$
- Ways to construct $B$: $C_{n-1-i}$
- Combined ways: $C_i \times C_{n-1-i}$

Now $i$ can range from 0 to $n-1$.

Therefore:

$$
\boxed{
C_n=\sum_{i=0}^{n-1}C_iC_{n-1-i}
}
$$

With the base case:

$$
\boxed{C_0=1}
$$

This is called the **Catalan recurrence**.

### Let's Calculate $C_3$ Using the Recurrence

$$
C_3=C_0C_2+C_1C_1+C_2C_0
$$

We know:

$$
C_0=1,\quad C_1=1,\quad C_2=2
$$

Therefore:

$$
C_3=(1)(2)+(1)(1)+(2)(1)=5
$$

Notice something important: we don't need the closed formula to calculate Catalan numbers. We can calculate them using DP.

### C++ Implementation: Recurrence

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

const ll MOD = 1e9 + 7;

void solve() {
    int n;
    cin >> n;

    vector<ll> dp(n + 1, 0);
    dp[0] = 1;

    for(int i = 1; i <= n; i++) {
        for(int j = 0; j < i; j++) {
            dp[i] = (dp[i] + dp[j] * dp[i - 1 - j]) % MOD;
        }
    }

    cout << dp[n] << '\n';
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    solve();
    return 0;
}
```

- Time complexity: $O(n^2)$
- Space complexity: $O(n)$

This implementation is useful when $n$ is moderate and the problem naturally involves splitting something into two independent parts.

---

## 4. The Most Important Catalan Applications in CP

This is where learning Catalan numbers becomes powerful. Different-looking problems can have exactly the same mathematical structure.

### Application 1: Valid Parentheses

Question: How many valid sequences can be formed using $n$ pairs of parentheses?

Answer:

$$
C_n
$$

Examples:

- 1 pair: `()` → 1
- 2 pairs: `(())`, `()()` → 2
- 3 pairs → 5
- 4 pairs → 14

This is the classic Catalan problem.

### Application 2: Binary Search Tree Structures

Suppose you have the keys:

$$
1,2,3,\ldots,n
$$

How many structurally different binary search trees can you construct?

For a BST, if you select key $i$ as the root:

- There are $i-1$ smaller keys on the left.
- There are $n-i$ larger keys on the right.
- The left and right subtrees can be constructed independently.

So:

$$
dp[n]=\sum_{i=1}^{n}dp[i-1]\times dp[n-i]
$$

This is exactly the Catalan recurrence.

Therefore:

$$
\boxed{\text{Number of BST structures}=C_n}
$$

For 3 distinct keys, there are 5 different BST structures.

### Application 3: Full Binary Trees

A full binary tree is a binary tree in which every node has either:

- 0 children (leaf), or
- Exactly 2 children.

If there are $n$ internal nodes, the number of possible ordered full binary tree structures is:

$$
C_n
$$

Why?

The root has two subtrees. If the left subtree has $i$ internal nodes, the right one has $n-1-i$.

Again:

$$
dp[n]=\sum_{i=0}^{n-1}dp[i]dp[n-1-i]
$$

Same structure, same recurrence.

### Application 4: Polygon Triangulation

Question: In how many ways can you divide a convex polygon into triangles using non-crossing diagonals?

For a convex polygon with $m$ vertices:

$$
\boxed{\text{Triangulations}=C_{m-2}}
$$

Examples:

| Polygon | Number of vertices | Triangulations |
|---|---:|---:|
| Triangle | 3 | 1 |
| Quadrilateral | 4 | 2 |
| Pentagon | 5 | 5 |
| Hexagon | 6 | 14 |

The key is that choosing a diagonal splits the polygon into two smaller polygons. This creates the same independent-subproblem structure as the Catalan recurrence.

### Application 5: Stack Permutations

Suppose you push:

$$
1,2,3,\ldots,n
$$

into a stack in that order.

You can pop elements whenever you want, but you cannot change their order except through the stack.

How many different output permutations are possible?

$$
\boxed{C_n}
$$

The reason is that push/pop operations form a balanced sequence: every pop must have a previously unmatched push.

---

## 5. How to Recognize a Catalan Problem

This is probably the most useful section for your CP journey.

When you read a problem, look for these structures:

| Problem description | Possible Catalan connection |
|---|---|
| Balanced parentheses | Direct Catalan |
| Never let prefix balance become negative | Dyck paths |
| Build a BST using ordered keys | Catalan |
| Split a structure into left and right parts | Catalan recurrence |
| Full binary tree structures | Catalan |
| Triangulate a convex polygon | $C_{n-2}$ |
| Stack push/pop sequences | Catalan |
| Non-crossing pairings | Often Catalan |

### The Deeper Recognition Pattern

A structure has one distinguished first/root element. That element divides the remaining structure into two independent parts. You can choose the size of the first part in several ways, and multiply the number of ways to construct the two parts.

That often produces:

$$
dp[n]=\sum_{i=0}^{n-1}dp[i]dp[n-1-i]
$$

This is the signature Catalan recurrence.

But don't assume every problem involving two subproblems is Catalan. You must establish a one-to-one correspondence with a Catalan structure or derive the recurrence with the correct base cases.

---

## 6. Efficient Calculation in CP

For large $n$, the $O(n^2)$ recurrence may be too slow.

Use the closed formula:

$$
C_n=\frac{(2n)!}{n!(n+1)!}
$$

When working modulo a prime $MOD$, division means multiplication by a modular inverse:

$$
C_n=(2n)!\times (n!)^{-1}\times ((n+1)!)^{-1}
\pmod {MOD}
$$

For a prime modulus, Fermat's Little Theorem gives:

$$
a^{-1}\equiv a^{MOD-2}\pmod {MOD}
$$

### C++ Template: Factorial and Inverse Factorial

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

const ll MOD = 1e9 + 7;
const int N = 400005;

ll fact[N], invfact[N];

ll binpow(ll a, ll b) {
    ll res = 1;

    while(b > 0) {
        if(b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }

    return res;
}

void precompute() {
    fact[0] = 1;

    for(int i = 1; i < N; i++) {
        fact[i] = fact[i - 1] * i % MOD;
    }

    invfact[N - 1] = binpow(fact[N - 1], MOD - 2);

    for(int i = N - 2; i >= 0; i--) {
        invfact[i] = invfact[i + 1] * (i + 1) % MOD;
    }
}

ll catalan(int n) {
    ll ans = fact[2 * n];
    ans = ans * invfact[n] % MOD;
    ans = ans * invfact[n + 1] % MOD;

    return ans;
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    precompute();

    int n;
    cin >> n;

    cout << catalan(n) << '\n';
    return 0;
}
```

- Precomputation: $O(N+\log MOD)$
- Each Catalan query: $O(1)$
- Memory: $O(N)$

**Important:** If the modulus is not prime, or if $2n$ is at least the modulus, this inverse-factorial method needs additional care. Also, if the problem asks for many values of $n$ up to a moderate limit, the recurrence DP can be simpler.

---

## 7. Let's Check Whether You've Understood the Concept

I don't want you to just memorize the formula. Let's see whether you can derive it.

Consider this problem:

You have 4 pairs of parentheses. How many valid sequences can you construct?

Instead of using the closed formula immediately, use the recurrence:

$$
C_4=C_0C_3+C_1C_2+C_2C_1+C_3C_0
$$

You already know:

$$
C_0=1,\quad C_1=1,\quad C_2=2,\quad C_3=5
$$

What is $C_4$?

---

## 8. Your Catalan Learning Roadmap

I'd recommend learning it in this order:

1. **Balanced parentheses:** understand prefix balance and invalid sequences.
2. **Catalan formula:** understand total arrangements minus invalid arrangements.
3. **Catalan recurrence:** understand splitting into two independent structures.
4. **BST counting:** derive the recurrence from the choice of root.
5. **Polygon triangulation:** recognize the same recurrence in geometry.
6. **Stack permutations:** connect Catalan numbers with push/pop operations.
7. **Advanced problems:** use Catalan numbers in combinatorial DP and non-crossing structures.

My recommendation: don't move to advanced applications until you can independently derive both the closed formula and the recurrence.

The one sentence I want you to remember is:

**Catalan numbers often count structures that can be decomposed into two independent smaller structures, with every possible split considered.**

Once this idea becomes intuitive, Catalan problems become much easier to recognize.
