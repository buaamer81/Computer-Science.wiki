# Arrays

Arrays are one of the most fundamental data structures in computer science.

## Definition and Properties

* **Linear Data Structure:** An array is a linear collection of elements.
* **Homogeneous and Ordered:** It holds an ordered collection of values, where all elements are typically of the same data type.
* **Contiguous Memory:** In their most common implementation, array elements are stored in contiguous (adjacent) memory locations. This allows for direct calculation of an element's memory address based on its index.
* **Fixed Size:** Arrays typically have a fixed size that is declared at the time of creation.
* **Applications:** Arrays are used to implement mathematical vectors and matrices, as well as to build other data structures like stacks, queues, and hash tables.

## Time Complexity (Big O Notation)

| Operation | Complexity |
| :--- | :--- |
| **Access (Get)** at a given index | $O(1)$ (Constant Time) |
| **Modification (Set)** at a given index | $O(1)$ (Constant Time) |
| **Insertion/Deletion** (in the middle) | $O(n)$ (Linear Time) |

*The O(1) access time is a major advantage, as index lookup is a fast arithmetic operation (multiplication and addition).*

---
[[CSE 1201 - Data Structures and Algorithms I]] (Back to Course Overview)