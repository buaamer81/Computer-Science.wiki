# Basic Sorting and Searching Algorithms

These are fundamental algorithms for organizing and retrieving data.

## Searching Algorithms

**Binary Search**
* **Requirement:** The data set (e.g., an array) must be **sorted**.
* **Method:** It is a divide-and-conquer algorithm that repeatedly halves the search interval. It compares the search value to the midpoint of the array, then proceeds to the left or right half.
* **Time Complexity:** $O(\log n)$ (Logarithmic Time).

## Sorting Algorithms

A **sorting algorithm** puts elements of a list into a specific order (e.g., numerical or lexicographical). The output must be in *monotonic order* (sorted) and be a *permutation* of the original input.

### Simple Sorts (typically $O(n^2)$)
* **Insertion Sort**
* **Selection Sort**

### Efficient Sorts (typically $O(n \log n)$)
* **Merge Sort:** A divide-and-conquer method where an array is divided in half, each half is sorted recursively, and then the two sorted halves are merged. Its average and worst-case runtime is $O(n \log n)$.
* **Quicksort:** Also a divide-and-conquer algorithm, often considered one of the fastest in practice due to a small constant factor, though its worst-case complexity is $O(n^2)$.

---
[[CSE 1201 - Data Structures and Algorithms I]] (Back to Course Overview)