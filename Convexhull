# Convex Hull — Competitive Programming Guide

## Table of Contents

1. [Introduction](#1-introduction)
2. [What Does Convex Mean?](#2-what-does-convex-mean)
3. [Andrew's Monotonic Chain Algorithm](#3-andrews-monotonic-chain-algorithm)
4. [Cross Product](#4-cross-product)
5. [Building the Convex Hull](#5-building-the-convex-hull)
   - [Sorting the Points](#51-sorting-the-points)
   - [Lower Hull](#52-lower-hull)
   - [Upper Hull](#53-upper-hull)
   - [Combining Both Hulls](#54-combining-both-hulls)
6. [Complete C++ Implementation](#6-complete-c-implementation)
7. [Understanding the Important Code](#7-understanding-the-important-code)
8. [Time and Space Complexity](#8-time-and-space-complexity)
9. [Applications in Competitive Programming](#9-applications-in-competitive-programming)
10. [Learning Roadmap](#10-learning-roadmap)

---

# 1. Introduction

Imagine several nails hammered into a wooden board.

Now imagine stretching a rubber band around all the nails and releasing it.

The shape formed by the rubber band is called the **Convex Hull** of those points.

In simple words:

**Convex Hull is the smallest convex polygon that contains all the given points.**

Some important observations:

- All given points lie inside or on the boundary of the convex hull.
- The outermost points form the boundary.
- Points strictly inside the hull are not part of its boundary.
- The convex hull contains no inward dents.

# 2. What Does Convex Mean?

A polygon is called convex if the line segment connecting any two points inside the polygon always lies completely inside or on its boundary.

There are two types of polygons worth understanding:

### Convex Polygon

A polygon is convex if all its interior angles are less than 180 degrees.

### Concave Polygon

A polygon is concave if at least one interior angle is greater than 180 degrees.

The main idea is simple:

**A convex polygon has no inward dents.**

# 3. Andrew's Monotonic Chain Algorithm

There are several algorithms for finding the convex hull, but one of the easiest and most practical algorithms for competitive programming is:

**Andrew's Monotonic Chain Algorithm**

Why use this algorithm?

- Easy to understand and implement.
- Works in `O(n log n)` time.
- Handles duplicate points with a simple preprocessing step.
- Suitable for a wide range of competitive programming problems.

The basic idea consists of four steps:

1. Sort all the points.
2. Construct the lower hull.
3. Construct the upper hull.
4. Combine both hulls to obtain the final convex hull.

Before understanding the algorithm, we need to understand one important mathematical concept.

# 4. Cross Product

The cross product is the most important operation in the basic Convex Hull algorithm.

It helps us determine the direction of the turn formed by three points.

Suppose we have three points:

- `A = (x1, y1)`
- `B = (x2, y2)`
- `C = (x3, y3)`

We calculate:

```cpp
cross(A, B, C) =
    (x2 - x1) * (y3 - y1) -
    (y2 - y1) * (x3 - x1);
```

The result tells us the orientation of the three points.

There are three possible cases:

### Case 1: Positive Cross Product

```text
cross(A, B, C) > 0
```

The points make a **left turn (counterclockwise turn)**.

### Case 2: Negative Cross Product

```text
cross(A, B, C) < 0
```

The points make a **right turn (clockwise turn)**.

### Case 3: Zero Cross Product

```text
cross(A, B, C) == 0
```

All three points lie on the same straight line. They are called **collinear points**.

### Summary

| Cross Product | Orientation |
|:---:|---|
| `> 0` | Left turn |
| `< 0` | Right turn |
| `== 0` | Collinear |

**Remember:** The cross product is the foundation of the Convex Hull algorithm. Make sure you understand these three cases before moving forward.

# 5. Building the Convex Hull

Let's understand how Andrew's Monotonic Chain Algorithm works.

## 5.1 Sorting the Points

First, sort all the given points using:

1. Increasing X-coordinate.
2. If X-coordinates are equal, increasing Y-coordinate.

In C++, we can simply write:

```cpp
sort(p.begin(), p.end());
```

If we store the points using `pair<int, int>`, C++ automatically sorts them by the first element and then by the second element.

After sorting, we can process the points from left to right.

## 5.2 Lower Hull

The lower hull represents the bottom boundary of the convex polygon.

We start from the leftmost point and move towards the rightmost point.

For every new point:

1. Check the last two points already present in the hull.
2. Calculate the cross product using those two points and the new point.
3. If the result is negative or zero, remove the last point.
4. Repeat until we obtain a left turn.
5. Insert the new point.

The important condition is:

```cpp
while(lower.size() >= 2 &&
      cross(lower[lower.size()-2], lower.back(), x) <= 0) {
    lower.pop_back();
}
```

Why do we use `<= 0`?

Because we want to remove:

- Right turns.
- Collinear middle points.

We only keep points that maintain a counterclockwise turn.

## 5.3 Upper Hull

Now we construct the upper hull.

The process is exactly the same as the lower hull, but we traverse the sorted points in reverse order.

Instead of moving from left to right, we move from right to left.

The implementation is:

```cpp
for(int i = n-1; i >= 0; i--) {
    auto x = p[i];

    while(upper.size() >= 2 &&
          cross(upper[upper.size()-2], upper.back(), x) <= 0) {
        upper.pop_back();
    }

    upper.push_back(x);
}
```

This constructs the upper boundary of the convex polygon.

## 5.4 Combining Both Hulls

After constructing both hulls, we need to combine them.

Notice that:

- The lower hull contains the leftmost and rightmost points.
- The upper hull also contains the leftmost and rightmost points.

Therefore, we remove the last point from both hulls to avoid duplicating the endpoints.

```cpp
lower.pop_back();
upper.pop_back();
```

Finally, combine them:

```cpp
lower.insert(lower.end(), upper.begin(), upper.end());
```

The resulting vector contains all the vertices of the convex hull in counterclockwise order.

# 6. Complete C++ Implementation

This is the complete implementation using Andrew's Monotonic Chain Algorithm.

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

    // Combine both hulls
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

**Important implementation note:**

The cross product can overflow `long long` if the coordinates are sufficiently large.

The implementation above uses `__int128` for intermediate multiplication, but the function returns `long long`.

If the constraints allow the cross product to exceed the `long long` range, change the return type of the `cross()` function to `__int128` as well.

# 7. Understanding the Most Important Code

You don't need to memorize the entire implementation immediately.

Focus on these lines:

```cpp
while(hull.size() >= 2 &&
      cross(hull[hull.size()-2], hull.back(), x) <= 0) {
    hull.pop_back();
}
```

Let's understand what they mean.

- We need at least two points in our current hull.
- Consider the last two points and the new point.
- Calculate their cross product.
- If they make a right turn or are collinear, remove the last point.
- Continue until we obtain a left turn.
- Finally, insert the new point.

That's the entire mechanism!

### Why Do We Remove the Last Point?

Suppose we have three points: `A`, `B`, and `C`.

If moving from `A` to `B` and then from `B` to `C` creates a right turn, then `B` cannot be a necessary corner of the lower hull.

Therefore, we remove `B` and connect `A` directly to `C`.

The same principle applies to the upper hull.

# 8. Time and Space Complexity

Let's analyze the complexity of the algorithm.

| Operation | Time Complexity |
|---|---|
| Sorting the points | `O(n log n)` |
| Constructing lower hull | `O(n)` |
| Constructing upper hull | `O(n)` |
| Combining both hulls | `O(n)` |

Therefore, the overall time complexity is:

**Time Complexity: `O(n log n)`**

### Why Is Hull Construction Linear?

Although we use a `while` loop inside a `for` loop, the construction is still linear.

Every point is:

- Inserted exactly once.
- Removed at most once.

Therefore, the total number of push and pop operations is linear.

This is an example of **amortized analysis**.

### Space Complexity

We maintain two additional vectors:

- `lower`
- `upper`

Each can contain at most `n` points.

Therefore:

**Space Complexity: `O(n)`**

# 9. Applications in Competitive Programming

Convex Hull has several useful applications in competitive programming.

Some important ones are:

1. Finding the outer boundary of a set of points.
2. Finding the perimeter of the smallest convex polygon containing all given points.
3. Calculating the area of a convex hull.
4. Finding the farthest pair of points using Rotating Calipers.
5. Solving geometric problems involving convex polygons.

### Convex Hull Trick (CHT)

There is another important technique called **Convex Hull Trick**.

Despite having a similar name, it is a different technique from the geometric Convex Hull algorithm.

Convex Hull Trick is mainly used for optimizing dynamic programming transitions involving linear functions.

It is useful in problems where we need to efficiently find the minimum or maximum value among a collection of lines.

We should study it separately from geometric Convex Hull.

# 10. Learning Roadmap

A recommended learning order for Convex Hull and related computational geometry techniques:

### Basic Geometry

- Points and vectors.
- Cross product.
- Orientation of three points.
- Left turn, right turn, and collinear points.

### Convex Hull

- Sorting points.
- Andrew's Monotonic Chain Algorithm.
- Lower hull and upper hull.
- Handling duplicate and collinear points.

### Applications

- Polygon Area (Shoelace Formula).
- Polygon Perimeter.
- Point Inside/Outside a Convex Polygon.
- Rotating Calipers.

### Advanced Techniques

- Convex Hull Trick.
- Li Chao Tree.
- Convex Hull Trick for DP Optimization.

---

## Final Notes

The most important things to remember from this tutorial are:

1. Convex Hull finds the smallest convex polygon containing all given points.
2. Andrew's Monotonic Chain Algorithm runs in `O(n log n)`.
3. Sorting the points allows us to construct the lower and upper hulls efficiently.
4. Cross product determines whether three points make a left turn, right turn, or are collinear.
5. The condition `cross(...) <= 0` removes right turns and collinear middle points.
6. The lower and upper hulls are combined to obtain the final convex polygon.

**The most important concept is the Cross Product. Once you understand how it works, the entire Convex Hull algorithm becomes much easier to understand and implement.**
