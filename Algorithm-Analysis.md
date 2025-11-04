# Algorithm Analysis

Algorithm analysis is the process of determining the computational complexity—the amount of time, storage, or other resources—an algorithm requires to execute.

## Time and Space Complexity

* **Time Complexity:** Measures the number of steps (or the execution time) as a function of the input size, $n$.
* **Space Complexity:** Measures the amount of storage locations an algorithm uses as a function of the input size.

## Asymptotic Analysis (Big O Notation)
The performance is estimated in an *asymptotic sense* for arbitrarily large inputs. Big O notation ($O$) is an upper bound on the growth rate, representing the **worst-case** performance.

| Notation | Name | Description | Example |
| :--- | :--- | :--- | :--- |
| $O(1)$ | Constant | Time does not depend on input size. | Array lookup. |
| $O(\log n)$ | Logarithmic | Time grows slowly as the input grows. | Binary Search. |
| $O(n)$ | Linear | Time grows directly proportional to input size. | Linear Search. |
| $O(n \log n)$ | Log-Linear | Optimal behavior for comparison sorts. | Merge Sort. |
| $O(n^2)$ | Quadratic | Time grows rapidly, common in simple nested loops. | Bubble Sort. |

## Cases for Analysis
* **Best Case:** The minimum time required for all inputs of a given size.
* **Worst Case:** The maximum time required for all inputs of a given size (the most common measure, often represented by Big O).
* **Average Case:** The expected time, assuming a realistic or average distribution of inputs.

---
[[CSE 1202 - Data Structures Lab]] (Back to Course Overview)