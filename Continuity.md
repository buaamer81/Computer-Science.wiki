# Continuity

## Course: MATH 1101 - Calculus I

*This page is for detailed lecture content, notes, and resources on Continuity. This topic builds directly on limits to define when a function is "unbroken" at a point or over an interval.*

---

### 📏 **I. Definition of Continuity**

Intuitively, a function is continuous if you can draw its graph **without lifting your pencil**.

Formally, a function $f$ is **continuous at a number $a$** if and only if **all three** of the following conditions are met:

1.  **$f(a)$ is defined.** (The point exists)
2.  **$\lim_{x \to a} f(x)$ exists.** (The left and right limits are equal)
3.  **$\lim_{x \to a} f(x) = f(a)$.** (The limit equals the function value) 

If any of these three conditions fails, the function is said to be **discontinuous** at $a$.

---

### 🛑 **II. Types of Discontinuities**

Discontinuities are generally classified into two main types:

#### **1. Removable Discontinuities**
These occur when the limit $\lim_{x \to a} f(x)$ **exists**, but either $f(a)$ is undefined (a **hole**) or $f(a)$ does not equal the limit (a **redefined point**). They are "removable" because you could redefine $f(a)$ to make the function continuous.

* **Example:** $f(x) = \frac{x^2 - 1}{x - 1}$. At $x=1$, $f(1)$ is undefined. However, $\lim_{x \to 1} f(x) = 2$.
    * *Removable at $x=1$ (Condition 1 fails).*

#### **2. Non-Removable Discontinuities**
These are discontinuities where the limit $\lim_{x \to a} f(x)$ **does not exist**.

* **Jump Discontinuities:** The left-hand limit and the right-hand limit both exist but are **not equal**.
    * *Example: Piecewise functions, such as the greatest integer function.*
* **Infinite Discontinuities (Vertical Asymptotes):** At least one of the one-sided limits is $\pm \infty$.
    * *Example: $f(x) = \frac{1}{x-2}$ at $x=2$.* 

[Image of a jump discontinuity]


---

### 🌐 **III. Continuity on Intervals**

* A function is **continuous on an open interval $(a, b)$** if it is continuous at every number in the interval.
* A function is **continuous on a closed interval $[a, b]$** if it is continuous on $(a, b)$, and it satisfies the one-sided continuity conditions at the endpoints:
    * $\lim_{x \to a^+} f(x) = f(a)$
    * $\lim_{x \to b^-} f(x) = f(b)$

**Theorem: Functions Continuous Everywhere**
All **polynomials** (e.g., $x^3 - 4x^2 + 7$) are continuous on $(-\infty, \infty)$.

**Theorem: Functions Continuous on their Domain**
**Rational functions** (e.g., $\frac{P(x)}{Q(x)}$), **root functions** ($\sqrt[n]{x}$), **trigonometric functions**, **exponential functions**, and **logarithmic functions** are all continuous at every point in their domain.

---

### ⛰️ **IV. The Intermediate Value Theorem (IVT)**

The IVT is an existence theorem that relies on continuity.

**Theorem Statement:**
If $f$ is **continuous** on the closed interval $[a, b]$, and $N$ is any number between $f(a)$ and $f(b)$ ($f(a) \neq f(b)$), then there exists at least one number $c$ in $(a, b)$ such that **$f(c) = N$**.

**Application:**
The IVT is often used to prove the existence of a **root** (a solution where $f(c)=0$) of an equation. If $f(a)$ and $f(b)$ have opposite signs, then by the IVT, there must be at least one root between $a$ and $b$.

---

### 📝 **Assignments and Practice**

| Type | Description |
| :--- | :--- |
| **Conceptual Questions** | Draw a graph that satisfies $\lim_{x \to 3} f(x)=5$ but $f(x)$ is discontinuous at $x=3$. Identify the type of discontinuity. |
| **Skills Practice** | Determine the values of $a$ and $b$ that make the following piecewise function continuous for all real $x$: $$f(x) = \begin{cases} x^2 - 4 & \text{if } x < 2 \\ ax^2 + bx + 3 & \text{if } 2 \le x < 4 \\ 3x - 1 & \text{if } x \ge 4 \end{cases}$$ |
| **Discontinuity Classification** | Find the points of discontinuity for $g(x) = \frac{x^2 - 4}{x^2 - x - 2}$ and classify them as removable or non-removable. |
| **IVT Application** | Use the Intermediate Value Theorem to show that the equation $\cos(x) = x$ has a solution in the interval $[0, \pi/2]$. |

---
[[MATH 1101 - Calculus I]] (Back to Course) | [[Home]] (Back to Curriculum Overview)