# Smart-Task-Scheduler-
Data Structures Semester Project 
🚀 SMART-PLAN: Automated Project Scheduler (DSA Project)
SMART-PLAN is a high-performance C++ project management engine designed to optimize complex workflows using advanced Data Structures and Algorithms. It automates task scheduling by resolving dependencies, balancing employee workloads via Heaps, and calculating optimal timelines using Dynamic Programming.

✨ Features:
🔹Graph-Based Dependency Management: Uses Directed Acyclic Graphs (DAG) and Topological Sorting to determine the correct execution order of tasks.
🔹DP-Optimized Timeline: Implements Dynamic Programming (Memoization) to calculate the Earliest Finish Time (EFT) for the entire project.
🔹Smart Resource Allocation: Utilizes Min-Heaps (Priority Queues) to assign tasks to the least-burdened skilled employees.
🔹Data Persistence: Full integration with CSV File Handling for dynamic loading of employee and task databases.
🔹Visual Gantt Chart: Generates an ASCII-based timeline visualization directly in the console.
🔹Workload Reporting: Tracks employee hours and identifies "Overloaded" vs "Normal" status using Hashing (Maps).
🔹History Log: Maintains a LIFO action log of recent assignments using Stacks.

🛠️ Built WithLanguage: 
🔹C++ (Standard 17)Data Structures: 
🔹Graphs: Task dependency mapping.
🔹Priority Queues (Min-Heaps): Employee load balancing.
🔹Maps/Hashing: $O(\log n)$ database lookups for tasks and skills.
🔹Stacks: Project history logging.
🔹Vectors: Dynamic task sorting and ordering.
🔹IDE: Visual Studio / VS Code.Data Format: CSV (Comma Separated Values).

▶️ How to Run (GitHub Release):
🔹Download: Go to the Releases section of this repository present on the right side of repository -> .
🔹Download Zip: Download the Smart-Plan-Project.zip (approx. 150 MB).
🔹Extract: Extract the contents to a local folder.
🔹Open Solution: Open the .sln file in Visual Studio.
🔹CSV Check: Ensure employees.csv and tasks.csv are in the project's root directory (where the .cpp files are).
🔹Configuration: Set the solution configuration to Debug or Release (x86 or x64).
🔹Build & Run: Press Ctrl + Shift + B to build, and F5 to run the program.

🎓 Academic Context:
Course: Data Structures.
Purpose: Educational implementation of non-linear data structures and optimization algorithms.

📜 License:
For academic and learning purposes only.
