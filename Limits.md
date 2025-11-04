# Limits
# Limits

## Course: MATH 1101 - Calculus I

*This page is for detailed lecture content, notes, and resources on Limits. This topic covers the fundamental concepts of limits, which are essential for understanding continuity and derivatives.*

---

### 📚 **I. Introduction to Limits**

A limit describes the **behavior** of a function $f(x)$ as the input $x$ gets **arbitrarily close** to a specific value $a$, but does not necessarily equal $a$.

**Notation:**
$$
\lim_{x \to a} f(x) = L
$$
This is read as: "The limit of $f(x)$ as $x$ approaches $a$ is $L$."

The limit exists if and only if the function approaches the same value $L$ from both the left side and the right side of $a$. 

#### **Example 1: Intuitive Understanding**
Consider the function $f(x) = \frac{x^2 - 4}{x - 2}$.

| $x$ (Approaching 2 from the left) | $f(x)$ | | $x$ (Approaching 2 from the right) | $f(x)$ |
| :---: | :---: | | :---: | :---: |
| 1.9 | 3.9 | | 2.1 | 4.1 |
| 1.99 | 3.99 | | 2.01 | 4.01 |
| 1.999 | 3.999 | | 2.001 | 4.001 |

As $x$ approaches 2, $f(x)$ approaches 4. Although $f(2)$ is **undefined**, the limit exists:
$$
\lim_{x \to 2} \frac{x^2 - 4}{x - 2} = 4
$$

---

### ➡️ **II. One-Sided Limits**

* **Limit from the Right:** $\lim_{x \to a^+} f(x) = L_R$ (Approaching $a$ from values **greater** than $a$).
* **Limit from the Left:** $\lim_{x \to a^-} f(x) = L_L$ (Approaching $a$ from values **less** than $a$).

**Existence of a Limit Theorem:**
The two-sided limit $\lim_{x \to a} f(x)$ exists if and only if the one-sided limits are equal:
$$
\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L
$$

---

### ♾️ **IV. Infinite Limits and Limits at Infinity**

1.  **Infinite Limits (Vertical Asymptotes):**
    If $f(x)$ increases or decreases without bound as $x$ approaches $a$, the limit is $\pm \infty$. This indicates a **Vertical Asymptote** at $x=a$.
    *Example:* $\lim_{x \to 0} \frac{1}{x^2} = \infty$

2.  **Limits at Infinity (Horizontal Asymptotes):**
    If $f(x)$ approaches a value $L$ as $x$ increases or decreases without bound ($x \to \infty$ or $x \to -\infty$), then $y=L$ is a **Horizontal Asymptote**.
    *Example:* $\lim_{x \to \infty} \frac{1}{x} = 0$

---

### 📐 **V. Limit Laws and Techniques**

When $\lim_{x \to a} f(x)$ and $\lim_{x \to a} g(x)$ exist, the following laws apply:

| Law | Formula |
| :--- | :--- |
| **Sum Law** | $\lim (f(x) + g(x)) = \lim f(x) + \lim g(x)$ |
| **Product Law** | $\lim (f(x) \cdot g(x)) = \lim f(x) \cdot \lim g(x)$ |
| **Quotient Law** | $\lim \frac{f(x)}{g(x)} = \frac{\lim f(x)}{\lim g(x)}$, provided $\lim g(x) \neq 0$ |

**Indeterminate Forms:**
If direct substitution yields $\frac{0}{0}$ or $\frac{\infty}{\infty}$, you must use an algebraic technique to simplify:

* **Factoring and Cancelling:** Used for polynomial or rational functions. (See Example 1)
* **Rationalizing:** Used when square roots are present.
* **Common Denominator:** Used to combine fractions.

#### **Example 2: Factoring and Cancelling**
$$
\lim_{x \to -3} \frac{x^2 + 5x + 6}{x + 3} = \lim_{x \to -3} \frac{(x+3)(x+2)}{x+3} = \lim_{x \to -3} (x+2) = -3 + 2 = -1
$$

---

### 📝 **Assignments and Practice**

| Type | Description |
| :--- | :--- |
| **Conceptual Questions** | Define the limit of a function in your own words. When does a limit fail to exist? |
| **Skills Practice** | Determine the limits for the following functions using algebraic techniques: |
| | a) $\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}$ |
| | b) $\lim_{t \to 0} \frac{(t+4)^2 - 16}{t}$ |
| **Graphical Analysis** | Given the graph of a piecewise function $g(x)$, find: $\lim_{x \to 1^-} g(x)$, $\lim_{x \to 1^+} g(x)$, and $\lim_{x \to 1} g(x)$. |
| **Challenge** | Prove, using the formal definition ($\epsilon-\delta$), that $\lim_{x \to 3} (2x+1) = 7$. |

---
[[MATH 1101 - Calculus I
## Course: MATH 1101 - Calculus I

*This page is for detailed lecture content, notes, and resources on Limits. This topic covers the fundamental concepts of limits, which are essential for understanding continuity and derivatives.*

(Insert detailed content, examples, and assignments for 'Limits' here.)

---
[[MATH 1101 - Calculus I]] (Back to Course) | [[Home]] (Back to Curriculum Overview)