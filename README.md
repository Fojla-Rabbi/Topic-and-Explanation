![Uploading cvhull.jpeg…]()
# Convex Hull in Competitive Programming

Let's learn Convex Hull in Competitive Programming from zero, but in a way that makes it intuitive rather than mathematical or complicated.

Since you want to learn how to actually use it in CP, we'll focus on three things:

1. Understand what Convex Hull is.
2. Learn the basic algorithm and how to implement it.
3. Learn when to recognize a Convex Hull problem in a contest.

We don't need to learn every advanced detail at once. First, let's build a strong foundation.

---

## Table of Contents

- [Lesson 1: What is a Convex Hull?](#lesson-1-what-is-a-convex-hull)
- [Lesson 2: How do we find the Convex Hull?](#lesson-2-how-do-we-find-the-convex-hull)
- [Lesson 3: When do we use Convex Hull in CP?](#lesson-3-when-do-we-use-convex-hull-in-cp)
- [What should you learn next?](#7-what-should-you-learn-next)
- [Quick understanding test](#8-lets-test-your-understanding)

---

## Lesson 1: What is a Convex Hull?

Imagine you have several nails hammered into a wooden board.

Now take a rubber band, stretch it around all the nails, and release it.

The shape formed by the rubber band is called the **Convex Hull** of those points.

<p align="center">
  <img src="images/convex-hull-rubber-band.svg" alt="Rubber band around nails forming a convex hull" width="500">
</p>

In simple words:

> **Convex Hull = The smallest convex polygon that contains all given points.**

Here:

- The given points are inside or on the boundary.
- The outermost points form the convex hull.
- Points inside the hull are not part of its boundary.

### 1. What does convex mean?

A polygon is **convex** if, whenever you choose any two points inside it, the straight line connecting them stays completely inside the polygon.

**Convex**

Every interior angle is less than 180°.

**Concave**

At least one interior angle is greater than 180°.

> Don't worry too much about the formal definition right now. Just remember: **a convex polygon has no inward dents.**

---

## Lesson 2: How do we find the Convex Hull?

There are several algorithms, but we'll start with **Andrew's Monotonic Chain Algorithm**.

Why this one?

- Easy to understand.
- Easy to implement.
- $O(n\log n)$ time complexity.
- Very commonly used in CP.

The basic idea is:

1. Sort all points.
2. Build the lower hull.
3. Build the upper hull.
4. Combine them.

Let's understand each step.

### 2. The most important mathematical concept: Cross Product

Before writing the algorithm, we need to understand just one thing: **Cross Product**.

Don't worry; you don't need advanced mathematics.

Suppose we have three points:

- A = (x1, y1)
- B = (x2, y2)
- C = (x3, y3)

We want to know whether we turn left or right when moving from A to B and then B to C.

We calculate:

```math
cross(A,B,C) = (x_2-x_1)(y_3-y_1) - (y_2-y_1)(x_3-x_1)
```

There are three possible results:

**Positive (+)**

Left turn (counterclockwise).

```
cross > 0
```

**Negative (-)**

Right turn (clockwise).

```
cross < 0
```

**Zero (0)**

All three points are collinear (on the same straight line).

```
cross = 0
```

This is the most important operation in Convex Hull.

Remember this:

| Cross product | Meaning       |
|---------------|---------------|
| `> 0`         | Left turn     |
| `< 0`         | Right turn    |
| `== 0`        | Straight line |

### 3. Understand the algorithm visually

Let's take these points:

<p align="center">
  <img src="images/lower-upper-hull.svg" alt="Points with upper hull in red and lower hull in gray" width="500">
</p>

First, sort all points by:

1. Increasing X coordinate.
2. If X is equal, increasing Y coordinate.

For example:

```cpp
sort(p.begin(), p.end());
```

If we use `pair<int,int>`, C++ automatically sorts by X first and then Y.

Now we construct two parts.

#### A. Lower Hull

We start from the leftmost point and move towards the rightmost point.

For every new point, we check the last two points already in our hull.

If they make a right turn or straight line, we remove the middle point.

Why?

Because that middle point cannot be a necessary corner of the lower convex boundary.

The important condition is:

```cpp
while(hull.size() >= 2 &&
      cross(hull[hull.size()-2], hull.back(), p[i]) <= 0) {
    hull.pop_back();
}
```

Notice the `<= 0`.

It removes:

- Right turns.
- Collinear middle points.

We continue until we get a left turn, then insert the new point.

#### B. Upper Hull

Now do exactly the same thing, but in reverse order.

Start from the rightmost point and move towards the leftmost point.

This constructs the upper boundary.

#### C. Combine them

Finally, combine the lower and upper hulls.

The result is our Convex Hull.

### 4. Complete C++ implementation

Here is the implementation I recommend memorizing and understanding.

```cpp
#include<bits/stdc++.h>
using namespace std;

#define ll long long

using Point = pair<ll,ll>;

ll cross(Point a, Point b, Point c) {
    return (ll)((__int128)(b.first-a.first)*(c.second-a.second)
              - (__int128)(b.second-a.second)*(c.first-a.first));
}

vector<Point> convexHull(vector<Point> p) {
    sort(p.begin(), p.end());

    p.erase(unique(p.begin(), p.end()), p.end());

    int n = p.size();

    if(n <= 1) return p;

    vector<Point> lower, upper;

    // Build lower hull
    for(auto x : p) {
        while(lower.size() >= 2 &&
              cross(lower[lower.size()-2], lower.back(), x) <= 0) {
            lower.pop_back();
        }

        lower.push_back(x);
    }

    // Build upper hull
    for(int i = n-1; i >= 0; i--) {
        auto x = p[i];

        while(upper.size() >= 2 &&
              cross(upper[upper.size()-2], upper.back(), x) <= 0) {
            upper.pop_back();
        }

        upper.push_back(x);
    }

    // Remove duplicate endpoints
    lower.pop_back();
    upper.pop_back();

    lower.insert(lower.end(), upper.begin(), upper.end());

    return lower;
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL);

    int n;
    cin >> n;

    vector<Point> p(n);

    for(int i = 0; i < n; i++) {
        cin >> p[i].first >> p[i].second;
    }

    vector<Point> hull = convexHull(p);

    cout << hull.size() << '\n';

    for(auto [x, y] : hull) {
        cout << x << " " << y << '\n';
    }

    return 0;
}
```

> **Note:** One small implementation detail: I used `__int128` inside the cross product to avoid intermediate integer overflow. The function returns `long long`, so if coordinate constraints can produce a cross product outside the `long long` range, change its return type to `__int128` too.

### 5. Let's understand the most important code

You don't need to memorize the whole implementation immediately.

Focus on these three lines:

```cpp
while(hull.size() >= 2 &&
      cross(hull[hull.size()-2], hull.back(), x) <= 0) {
    hull.pop_back();
}
```

Let's translate them into simple English:

- We need at least two points in our current hull.
- Consider the last two points and the new point.
- If they make a right turn or straight line, remove the last point.
- Keep doing this until we get a left turn.
- Then add the new point.

That's the entire mechanism!

#### Why do we remove the last point?

Imagine we have three points:

```
A -------- B
            \
             C
```

If A → B → C makes a right turn, B cannot be a corner of the lower hull.

So we remove B and connect A directly to C.

The same principle works for the upper hull.

### 6. Complexity

| Operation               | Complexity    |
|-------------------------|---------------|
| Sorting points          | $O(n\log n)$  |
| Constructing lower hull | $O(n)$        |
| Constructing upper hull | $O(n)$        |
| Combining hulls         | $O(n)$        |

Therefore:

$$
\boxed{O(n\log n)}
$$

Space complexity:

$$
\boxed{O(n)}
$$

**Why is building the hull linear even though we have a `while` loop inside a `for` loop?**

Because every point is pushed once and popped at most once in each hull. This is an example of **amortized analysis**.

---

## Lesson 3: When do we use Convex Hull in CP?

For now, remember these common applications:

1. Finding the outer boundary of a set of points.
2. Finding the perimeter of the smallest convex polygon containing all points.
3. Finding the area of a convex hull.
4. Finding the farthest pair of points (with rotating calipers).
5. Convex Hull Trick (CHT) — a different but related CP technique used for optimizing DP transitions.

> **Important:** Convex Hull Trick is **not** the same algorithm as geometric Convex Hull. We'll learn it separately later.

### 7. What should you learn next?

I recommend learning Convex Hull in this order:

1. **Basic geometry**
   - Points and vectors
   - Cross product
   - Orientation (left/right/collinear)
2. **Convex Hull — Andrew's Monotonic Chain**
   - Sorting points
   - Lower hull
   - Upper hull
   - Handling collinear points
3. **Applications**
   - Polygon area (Shoelace formula)
   - Perimeter
   - Point inside/outside a convex polygon
   - Rotating calipers
4. **Advanced CP**
   - Convex Hull Trick
   - Li Chao Tree
   - DP optimization using CHT

### 8. Let's test your understanding

Before moving to the next lesson, try these three questions.

#### Quick understanding test

**1. If `cross(A, B, C) > 0`, what does it mean?**

- [ ] Right turn
- [ ] Left turn
- [ ] Collinear

**2. In the lower hull, if cross product is `-5`, what should we do?**

- [ ] Keep the last point
- [ ] Remove the last point
- [ ] Stop the algorithm

**3. Why do we sort the points before applying Andrew's algorithm?**

- [ ] To find the distance
- [ ] To process points from left to right
- [ ] To count the points

---

> **My suggestion:** Don't jump into Convex Hull Trick yet. First become comfortable with cross product and Andrew's algorithm.
>
> Once you understand these two things, the geometric Convex Hull will become much less intimidating. We can then solve some easy Codeforces problems together, gradually increasing the difficulty.
