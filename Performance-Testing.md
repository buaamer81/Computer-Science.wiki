# Performance Testing

Performance testing is a quality assurance practice used to determine a system's responsiveness and stability under a particular workload. It is a subset of performance engineering, which aims to build performance standards into the system's design.

## Goals
* Demonstrate that the system meets performance acceptance criteria.
* Compare two systems to find which performs better.
* Identify bottlenecks within the application software or hardware.

## Types of Performance Tests

* **Load Testing:** Conducted to understand the system's behavior under an **expected workload** (e.g., a specific number of concurrent users). This primarily reveals response times for critical transactions.
* **Stress Testing:** Used to determine the **upper limits of capacity** and the system's robustness under extreme load, well above the expected maximum.
* **Soak Testing (Endurance Testing):** Checks the system's ability to sustain a continuous, expected load over a long period.

## Methodology (General Steps)
1.  Identify the test environment and tools.
2.  Identify performance acceptance criteria (response time, throughput, resource-use goals).
3.  Plan and design key scenarios.
4.  Execute the test while monitoring the system.
5.  Analyze results, tune (optimize code/configuration), and retest to confirm improvements.

---
[[CSE 1202 - Data Structures Lab]] (Back to Course Overview)