## How to Solve Problems

Solving a hard counting problem is less about knowing a trick and more about **where you start thinking**. Here is the whole thought process on a real problem, from the first idea to an accepted solution.

---

### The Problem: Codeforces 2069C

[Problem link](https://codeforces.com/contest/2069/problem/C)

You are given an array of $\large n$ integers, where every element is $\large 1$, $\large 2$ or $\large 3$. Count the subsequences that look like this:

- the **first** element is $\large 1$,
- the **last** element is $\large 3$,
- everything **in between** is $\large 2$, and there is **at least one** $\large 2$.

Print the answer modulo $\large 998244353$, with $\large n$ up to $\large 2\times10^5$.

It is a little tough for its rating, but a very nice problem. After thinking for a while you realize that you are counting sequences of this shape:

```text
1  2  2  2  ...  2  3
```

A $\large 1$ at the start, a $\large 3$ at the end, and at least one $\large 2$ in the middle. That is all.

---

### Step 1: Where Should You Start Thinking?

Don't try to count the whole sequence at once. **Fix the two ends first.**

Say you fix a $\large 1$ on the left at position $\large i$, and a $\large 3$ on the right at position $\large j$. Let $\large x$ be the number of $\large 2$'s between them.

Now the only thing left to choose is **which of those $\large x$ twos to take**:

- each of the $\large x$ twos is either taken or not, which gives $\large 2^x$ choices,
- we need at least one $\large 2$, so we remove the empty choice.

$$
\Large \boxed{\text{subsequences for this pair}=2^{x}-1}
$$

You have actually solved the problem now. Keep a prefix count of $\large 2$'s, loop over $\large i$ and $\large j$ in $\large O(n^2)$, and add everything up:

$$
\Large \text{Answer}=\sum_{i=1}^{n}\ \sum_{j=i+1}^{n}\left(2^{x}-1\right)\qquad\text{where }a_i=1,\ a_j=3
$$

Let `pref2` be the prefix count of $\large 2$'s, written $\large p_k$ for position $\large k$. Since $\large a_i$ and $\large a_j$ are not $\large 2$ themselves, the number of $\large 2$'s strictly between them is exactly

$$
\Large x=p_j-p_i
$$

So:

$$
\Large \text{Answer}=\sum_{i=1}^{n}\ \sum_{j=i+1}^{n}\left(2^{p_j-p_i}-1\right)
$$

### A Small Example

```text
position :  1  2  3  4  5  6  7
value    :  1  2  2  1  1  2  3
pref2    :  0  1  2  2  2  3  3
```

There is only one $\large 3$ (position $\large 7$), and three $\large 1$'s (positions $\large 1$, $\large 4$, $\large 5$):

| $\large i$ | $\large j$ | $\large x=p_j-p_i$ | $\large 2^x-1$ |
|:---:|:---:|:---:|:---:|
| 1 | 7 | $\large 3-0=3$ | 7 |
| 4 | 7 | $\large 3-2=1$ | 1 |
| 5 | 7 | $\large 3-2=1$ | 1 |
| | | **Total** | **9** |

---

### Step 2: Why It Is Too Slow

Looping over every pair $\large (i,j)$ takes $\large O(n^2)$.

With $\large n=2\times10^5$ that is around $\large 4\times10^{10}$ pairs, far too many. We need to get down to $\large O(n)$.

---

### Step 3: Here Comes the Magic

If you think only about the **raw count** of $\large 2$'s in the middle, you will be lost, because it looks like something you must recount for every pair.

But if you write the count as

$$
\Large \text{pref2}[j]-\text{pref2}[i]
$$

then the magic appears. You are now working with the **variables $\large i$ and $\large j$**, instead of a raw value.

Because we are fixing $\large i$ and $\large j$, it is a wonderful way of thinking to write the $\large 2$-count itself as an expression of $\large i$ and $\large j$. Then we only need to work with those two variables.

---

### Step 4: Split the Sum in Two

Start from

$$
\Large \sum_{i=1}^{n}\ \sum_{j=i+1}^{n}\left(2^{p_j-p_i}-1\right)
$$

and split the $\large -1$ away from the rest:

$$
\Large \underbrace{\sum\sum 2^{p_j-p_i}}_{\text{the hard part}}\ -\ \underbrace{\sum\sum 1}_{\text{the easy part}}
$$

**The easy part.** $\large \sum\sum 1$ is just the number of valid pairs $\large (i,j)$, meaning a $\large 1$ somewhere before a $\large 3$. Count it while scanning: every time you meet a $\large 3$, add the number of $\large 1$'s seen so far. We will finish this later, it is very easy.

**The hard part.** Use the rule $\large 2^{a-b}=\dfrac{2^{a}}{2^{b}}$:

$$
\Large \sum\sum 2^{p_j-p_i}=\sum\sum\frac{2^{p_j}}{2^{p_i}}
$$

---

### Step 5: The "Ending at $\large j$" Technique

Now this can also be solved very easily with the technique of **"ending at $\large j$"**: fix the right end $\large j$, and keep everything that depends only on the left side as a running total while you scan.

For the example above, $\large j=7$ is the $\large 3$, and the three $\large 1$'s at positions $\large 1$, $\large 4$, $\large 5$ all connect to it:

```text
value :  1  2  2  1  1  2  3
         │        │  │     ▲
         └────────┴──┴─────┘   every 1 on the left pairs with this 3
```

The contribution of this $\large 3$ is

$$
\Large 2^{p_7-p_1}+2^{p_7-p_4}+2^{p_7-p_5}
$$

Take $\large 2^{p_7}$ out as a common factor:

$$
\Large 2^{p_7}\left(\frac{1}{2^{p_1}}+\frac{1}{2^{p_4}}+\frac{1}{2^{p_5}}\right)
$$

Look at the bracket. It only depends on the $\large 1$'s **to the left of $\large j$**. So while scanning from left to right, you can carry

$$
\Large \left(\frac{1}{2^{p_1}}+\frac{1}{2^{p_4}}+\frac{1}{2^{p_5}}\right)
$$

**on the fly**. Every time you see a $\large 1$ at position $\large i$, add $\large \dfrac{1}{2^{p_i}}$ to it. Every time you see a $\large 3$ at position $\large j$, its contribution is simply $\large 2^{p_j}$ times this running sum.

---

### Step 6: Division Under a Modulus

The answer is taken modulo $\large 998244353$, which is a **prime**. So "divide by $\large 2^{p}$" means "multiply by its modular inverse", and Fermat's Little Theorem gives it:

$$
\Large \frac{1}{2^{p}}\equiv\left(2^{p}\right)^{M-2}\pmod{M},\qquad M=998244353
$$

This is computed with fast exponentiation (`binpow`), so `mod_inverse(a)` is just `binpow(a, M - 2)`.

---

### Step 7: The Algorithm

Scan $\large j$ from left to right, and keep four values:

| Variable | Meaning |
|---|---|
| `inverse_sum` | $\large \displaystyle\sum\frac{1}{2^{p_i}}$ over all $\large 1$'s seen so far |
| `cnt1` | how many $\large 1$'s were seen so far |
| `ans` | the sum of the "hard part" |
| `need_to_minus` | the "easy part": the number of valid $\large (i,j)$ pairs |

At each position $\large j$:

- if $\large a_j=1$: add $\large \dfrac{1}{2^{p_j}}$ to `inverse_sum`, and do `cnt1++`.
- if $\large a_j=3$: add $\large 2^{p_j}\times$ `inverse_sum` to `ans`, and add `cnt1` to `need_to_minus`.
- if $\large a_j=2$: nothing to do (it only changes `pref2`).

At the end:

**Answer = `ans` − `need_to_minus` (mod $\large M$)**

### Dry Run on the Example

Array `1 2 2 1 1 2 3`. The fractions are written as normal numbers to keep it readable (the code does the same thing modulo $\large M$):

| $\large j$ | $\large a_j$ | $\large p_j$ | `inverse_sum` | `cnt1` | `ans` | `need_to_minus` |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | $\large 1$ | 1 | 0 | 0 |
| 2 | 2 | 1 | $\large 1$ | 1 | 0 | 0 |
| 3 | 2 | 2 | $\large 1$ | 1 | 0 | 0 |
| 4 | 1 | 2 | $\large 1+\frac14=\frac54$ | 2 | 0 | 0 |
| 5 | 1 | 2 | $\large \frac54+\frac14=\frac32$ | 3 | 0 | 0 |
| 6 | 2 | 3 | $\large \frac32$ | 3 | 0 | 0 |
| 7 | 3 | 3 | $\large \frac32$ | 3 | $\large 2^3\times\frac32=12$ | 3 |

$$
\Large \text{Answer}=12-3=\boxed{9}
$$

This matches the table we built by hand in Step 1.

---

### The Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long

const int m = 998244353;

ll binpow(ll a, ll b) {
    ll res = 1;
    while(b > 0) {
        if(b & 1) {
            res = res * a % m;
        }
        a = a * a % m;
        b >>= 1;
    }

    return res;
}

ll mod_inverse(int a) {
    return binpow(a, m - 2);
}

void solve() {
    int n;
    cin >> n;

    vector<int> a(n);
    for(int i = 0; i < n; i++) {
        cin >> a[i];
    }

    vector<int> pref2(n);
    int cnt = 0;
    for(int i = 0; i < n; i++) {
        if(a[i] == 2) cnt++;
        pref2[i] = cnt;
    }

    ll ans = 0, inverse_sum = 0;
    ll cnt1 = 0, need_to_minus = 0;

    for(int j = 0; j < n; j++) {
        ll pw2 = binpow(2, pref2[j]);

        if(a[j] == 3) {
            ans += pw2 * (inverse_sum) % m;
            ans %= m;
            need_to_minus += cnt1;
            need_to_minus %= m;
        }
        if(a[j] == 1) {
            inverse_sum += mod_inverse(pw2);
            inverse_sum %= m;
            cnt1++;
        }
    }

    ans = (ans - need_to_minus + m) % m;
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

---

### Complexity and Things to Remember

- **One pass** over the array, so the number of steps is linear in $\large n$. Each step calls `binpow` (about 30 iterations), so the code as written runs in $\large O(n\log M)$.
- It can be made a pure $\large O(n)$ by precomputing $\large 2^k$ and $\large \left(2^{-1}\right)^k$ for $\large k=0,\ldots,n$, so no `binpow` is needed inside the loop.
- The modulus must be **prime** for the Fermat inverse to work.
- Don't forget the **easy part**: subtract `need_to_minus` at the end, and add $\large M$ before taking `% m` so the result never goes negative.

---

### The Lesson

**Fix the two ends, count what is between them, and write that count as an expression of the two ends.**

Once the inner count depends only on $\large i$ and $\large j$, the double sum splits into a part that depends on $\large j$ and a part that depends on $\large i$. Then you can carry the $\large i$-part on the fly while you scan.

**This pattern (fix $\large i$ and $\large j$, express everything in terms of them, then separate the variables and accumulate one side as a running sum) appears again and again in counting problems.**
