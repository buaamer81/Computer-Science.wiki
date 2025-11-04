# Debugging Complex Programs

Debugging is the essential process of locating and fixing errors (bugs) in code.

## The Debugging Process (The Five Steps)
1.  **Recognize** that a bug exists.
2.  **Isolate** the source of the bug.
3.  **Identify** the cause of the bug.
4.  **Determine** a fix for the bug.
5.  **Apply** the fix and **test** it thoroughly.

## Techniques and Strategies

* **Integrated Debuggers:** The most effective tool. Learn to use features like:
    * **Breakpoints:** Pausing program execution at a specific line.
    * **Stepping:** Executing code line-by-line (`step over`, `step into`).
    * **Inspection:** Examining the call stack and the state/values of variables and objects.
* **Change One Thing at a Time:** When modifying code, make changes incrementally and test between them to immediately pinpoint the source of a new bug.
* **Manual Walkthroughs:** Simulating the program's execution by hand, tracking variable values on paper to find where the expected value diverges from the actual code's calculation.
* **Print Statements/Logging:** Inserting temporary output (e.g., `print(variable_name)`) to trace the flow of execution and monitor variable state at various points in the program.
* **Test Cases:** A robust set of test cases can automatically check for correct behavior and speed up the process of locating a bug when a test fails.

---
[[CSE 1202 - Data Structures Lab]] (Back to Course Overview)