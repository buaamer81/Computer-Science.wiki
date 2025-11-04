# Linked Lists

A Linked List is a dynamic, linear data structure that contrasts with arrays by not relying on physical memory placement to define order.

## Structure

* **Nodes:** The list is composed of a collection of **nodes**.
* **Fields:** In its basic form, each node contains two fields:
    1.  **Data (Payload):** The actual information stored.
    2.  **Next Link (Pointer):** A reference to the next node in the sequence.
* **Head and Tail:** The **head** is the first node in the list. The **tail** is the last node, whose link points to a terminator (e.g., `NULL`).

## Advantages and Disadvantages

| Feature | Linked Lists | Arrays |
| :--- | :--- | :--- |
| **Insertion/Removal** | $O(1)$ (Constant Time) | $O(n)$ (Linear Time) |
| **Random Access (Indexing)** | $O(n)$ (Linear Time) | $O(1)$ (Constant Time) |
| **Memory** | Non-contiguous memory | Contiguous memory |
| **Resizing** | Easily resized (dynamic) | Fixed size |

*The primary benefit of a linked list is the ability to easily insert or remove elements at any position without having to reorganize the entire structure.*

---
[[CSE 1201 - Data Structures and Algorithms I]] (Back to Course Overview)