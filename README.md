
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
  <img src=""C:\Users\fojla\Downloads\convexhull1.jpeg"" alt="Rubber band around nails forming a convex hull" width="500">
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





# Cross Product in 2D: Understanding Left Turn and Right Turn

## Table of Contents

1. [Position Vectors of Three Points](#1-position-vectors-of-three-points)
2. [Constructing the Displacement Vectors AB and AC](#2-constructing-the-displacement-vectors-ab-and-ac)
3. [Calculating the Cross Product Using Determinants](#3-calculating-the-cross-product-using-determinants)
4. [What Does the Positive or Negative Value Actually Mean?](#4-what-does-the-positive-or-negative-value-actually-mean)
5. [Why Is Positive Z Towards Us?](#5-why-is-positive-z-towards-us)
6. [Connection with the Right-Hand Rule](#6-connection-with-the-right-hand-rule)
7. [Another Important Meaning: Area](#7-another-important-meaning-area)
8. [Final Summary for Competitive Programming](#8-final-summary-for-competitive-programming)

---

## 1. Position Vectors of Three Points

Suppose we have three points A, B and C in the XY plane:

- A = (x₁, y₁)
- B = (x₂, y₂)
- C = (x₃, y₃)

Their position vectors, measured from the origin O, are:

```math
\vec{OA}=x_1\hat i+y_1\hat j
```

```math
\vec{OB}=x_2\hat i+y_2\hat j
```

```math
\vec{OC}=x_3\hat i+y_3\hat j
```

Here:

- $\hat i$ represents the unit vector along the positive X-axis.
- $\hat j$ represents the unit vector along the positive Y-axis.
- $\hat k$ represents the unit vector along the positive Z-axis.

---

## 2. Constructing the Displacement Vectors AB and AC

To calculate the cross product, we need two vectors starting from the same point A.

**Vector AB:**

```math
\vec{AB}=\vec{OB}-\vec{OA}
```

```math
=(x_2\hat i+y_2\hat j)-(x_1\hat i+y_1\hat j)
```

Therefore,

```math
\boxed{\vec{AB}=(x_2-x_1)\hat i+(y_2-y_1)\hat j}
```

Similarly, **Vector AC:**

```math
\vec{AC}=\vec{OC}-\vec{OA}
```

```math
=(x_3\hat i+y_3\hat j)-(x_1\hat i+y_1\hat j)
```

Therefore,

```math
\boxed{\vec{AC}=(x_3-x_1)\hat i+(y_3-y_1)\hat j}
```

Now we have two vectors originating from the same point A:

- First vector: AB
- Second vector: AC

We will calculate:

```math
\boxed{\vec{AB}\times\vec{AC}}
```

---

## 3. Calculating the Cross Product Using Determinants

Although our points lie in a 2D plane, we can consider them as 3D vectors by adding a zero Z-component.

Therefore:

```math
\vec{AB}=(x_2-x_1)\hat i+(y_2-y_1)\hat j+0\hat k
```

```math
\vec{AC}=(x_3-x_1)\hat i+(y_3-y_1)\hat j+0\hat k
```

Using the determinant method:

```math
\vec{AB}\times\vec{AC}=
\begin{vmatrix}
\hat i & \hat j & \hat k\\
x_2-x_1 & y_2-y_1 & 0\\
x_3-x_1 & y_3-y_1 & 0
\end{vmatrix}
```

Expanding along the first row:

```math
=\hat i(0)-\hat j(0)+\hat k\left[(x_2-x_1)(y_3-y_1)-(y_2-y_1)(x_3-x_1)\right]
```

Therefore:

```math
\boxed{\vec{AB}\times\vec{AC}=(0,0,z)}
```

Where:

```math
\boxed{z=(x_2-x_1)(y_3-y_1)-(y_2-y_1)(x_3-x_1)}
```

**Important observation:**

Since both vectors lie in the XY plane, their cross product is perpendicular to that plane. Therefore, only the Z-component remains.

This means the numerical value calculated in 2D is actually the Z-component of the 3D cross product.

---

## 4. What Does the Positive or Negative Value Actually Mean?

This is the most important geometrical intuition.

Imagine that our entire diagram (A, B and C) is drawn on a flat XY plane.

The Z-axis is perpendicular to this plane.

In the standard right-handed coordinate system:

- Positive Z-axis points **OUT** of the XY plane, towards our eyes.
- Negative Z-axis points **INTO** the XY plane, away from our eyes.

Now consider the cross product:

```math
\vec{AB}\times\vec{AC}=(0,0,z)
```

### Case 1: Positive Cross Product (z > 0)

Suppose:

```math
\vec{AB}\times\vec{AC}=+9\hat k
```

This means the resulting vector points along the positive Z-axis.

In other words, it points OUT of the XY plane, towards us.

**Why does this happen?**

According to the right-hand rule:

1. Point the fingers of your right hand along AB.
2. Curl your fingers from AB towards AC.
3. Your thumb indicates the direction of the cross product.

If the rotation from AB towards AC is counterclockwise (anticlockwise), your thumb points towards you, i.e. along positive Z.

Therefore:

```math
\boxed{z>0 \Rightarrow \text{Counterclockwise turn (Left turn)}}
```

### Case 2: Negative Cross Product (z < 0)

Suppose:

```math
\vec{AB}\times\vec{AC}=-9\hat k
```

This means the resulting vector points along the negative Z-axis.

In other words, it points INTO the XY plane, away from us.

According to the right-hand rule, when we curl our fingers from AB towards AC in the clockwise direction, our thumb points away from us.

Therefore:

```math
\boxed{z<0 \Rightarrow \text{Clockwise turn (Right turn)}}
```

### Case 3: Zero Cross Product (z = 0)

If:

```math
\vec{AB}\times\vec{AC}=0
```

There is no Z-component of the resulting vector.

This means the two vectors are parallel or antiparallel.

Consequently, A, B and C lie on the same straight line (collinear).

```math
\boxed{z=0 \Rightarrow \text{Collinear points}}
```

---

## 5. Why Is Positive Z Towards Us?

This is not an arbitrary rule.

It comes from the standard right-handed Cartesian coordinate system.

The X-axis, Y-axis and Z-axis follow the right-hand coordinate convention.

When the X-axis points right and the Y-axis points upwards, the positive Z-axis points out of the XY plane, towards the observer.

Therefore:

- Positive Z-component = Out of the plane.
- Negative Z-component = Into the plane.

**The important connection:**

The cross product value calculated using the 2D formula is literally the Z-component of the 3D cross product.

That is why a positive value means positive Z and a negative value means negative Z.

---

## 6. Connection with the Right-Hand Rule

The right-hand rule explains the direction of the cross product.

For:

```math
\vec{AB}\times\vec{AC}
```

We always consider the rotation from the **FIRST** vector (AB) towards the **SECOND** vector (AC).

- Counterclockwise rotation → Thumb towards us → Positive Z.
- Clockwise rotation → Thumb away from us → Negative Z.

Also remember that changing the order reverses the direction:

```math
\boxed{\vec{AB}\times\vec{AC}=-(\vec{AC}\times\vec{AB})}
```

The magnitude remains the same, but the direction changes.

---

## 7. Another Important Meaning: Area

The magnitude of the cross product represents the area of the parallelogram formed by the two vectors.

```math
|\vec{AB}\times\vec{AC}|=\text{Area of parallelogram}
```

Therefore, the area of triangle ABC is:

```math
\boxed{\text{Triangle Area}=\frac{|z|}{2}}
```

So the cross product provides two important pieces of information:

1. **Magnitude:** Area of the parallelogram.
2. **Sign:** Direction/orientation (clockwise or counterclockwise).

---

## 8. Final Summary for Competitive Programming

For three points:

A = (x₁, y₁), B = (x₂, y₂), C = (x₃, y₃)

The 2D cross product is:

```math
\boxed{cross(A,B,C)=(x_2-x_1)(y_3-y_1)-(y_2-y_1)(x_3-x_1)}
```

| Cross product | Z direction       | Geometrical meaning          |
|---------------|-------------------|------------------------------|
| Positive      | Out of plane (+Z) | Counterclockwise / Left turn |
| Negative      | Into plane (−Z)   | Clockwise / Right turn       |
| Zero          | No Z component    | Collinear                    |

**The ultimate intuition:**

When we calculate the 2D cross product, we are actually calculating the Z-component of a 3D cross product.

Positive means the resulting vector points towards positive Z (towards us), while negative means it points towards negative Z (away from us).

This is the mathematical reason behind the left-turn and right-turn test used in Computational Geometry and Convex Hull.
