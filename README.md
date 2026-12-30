# OS Command Center
### Operating System Simulation & Management Platform

**5th Semester Project — Computer Engineering**

---

## 1. Project Overview

**OS Command Center** is an interactive, web-based educational platform developed to demonstrate and visualize important concepts of Operating Systems.

The project provides a practical way to understand how an operating system manages processes, CPU execution, deadlocks, and memory. Instead of relying only on theoretical explanations, the platform allows users to enter sample data, run simulations, and observe how different Operating System algorithms work through visual results, charts, tables, and step-by-step representations.

## 2. Project Objectives

- Demonstrate core Operating System concepts through interactive simulations.
- Help students understand and compare common OS algorithms.
- Visualize process execution, scheduling decisions, and memory allocation.
- Make complex concepts easier to learn through a clear and user-friendly interface.
- Provide a single platform for exploring multiple OS topics.

## 3. Main Modules and Features

### 3.1 CPU Scheduling

This module demonstrates how the CPU is assigned to processes using different scheduling algorithms:

- First Come, First Served (FCFS)
- Shortest Job First (SJF)
- Round Robin (RR)
- Priority Scheduling

The simulations help users understand process order, waiting time, turnaround time, and CPU execution. Gantt charts provide a visual representation of scheduling results.

### 3.2 Process Management

This module illustrates the process lifecycle and the states a process may pass through during execution.

It demonstrates the five-state process model:

- New
- Ready
- Running
- Waiting / Blocked
- Terminated

It also introduces the concept of a Process Control Block (PCB) and the information an operating system maintains for each process.

### 3.3 Deadlock Management

This module explains deadlock avoidance using the **Banker's Algorithm**.

Users can work with allocation, maximum-need, and available-resource information to examine whether the system is in a safe state and understand safe sequences.

### 3.4 Memory Management

This module demonstrates page replacement techniques, including:

- First In, First Out (FIFO)
- Least Recently Used (LRU)

The simulation displays page references, memory frames, page faults, and the changes that occur as pages are replaced.

## 4. Technology Stack

The project uses the following technologies and libraries:

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| Vite | Development server and build tooling |
| JavaScript | Application logic and simulation functionality |
| Tailwind CSS | Interface styling and responsive layouts |
| Recharts | Charts and data visualization |
| Framer Motion | UI animations and transitions |
| React Flow | Visual representations where required |
| Lucide React | Interface icons |
| LocalStorage | Saving supported data locally in the browser |

## 5. How the Platform Works

1. The user opens the OS Command Center web application.
2. The user selects a module, such as CPU Scheduling, Process Management, Deadlock Management, or Memory Management.
3. The user enters or selects the required simulation inputs.
4. The application processes the inputs using the relevant Operating System algorithm.
5. The results are presented through visualizations, tables, charts, and other interface elements.
6. The user can review the output to understand the algorithm's behavior and compare results.

The simulations are intended for educational purposes and demonstrate algorithmic behavior; they do not control the actual operating system of the user's device.

## 6. Deployment on Vercel

The project has also been deployed on **Vercel**, making it accessible through a web browser without requiring users to set up the development environment locally.

Vercel is used to host the production build of the web application and provide a shareable live URL.

This deployment makes it easier for instructors, students, and evaluators to access and explore the project from anywhere.

**Live Project URL:**

[ADD YOUR VERCEL DEPLOYMENT LINK HERE]

## 7. Project Team

### Submitted By

| Student Name | Registration Number |
|---|---|
| Ehsan ur Rehman | 2024-BCG-16 |
| Ali Hassan | 2024-BCG-27 |

### Submitted To

| Name | Role |
|---|---|
| Sir Shaid Iqbal | Course Instructor |
| Sir Kareem Ullah | Lab Instructor |

**Department:** Computer Engineering

**Semester:** 5th Semester

## 8. Learning Outcomes

Through this project, we gained practical experience in:

- Understanding and implementing fundamental Operating System algorithms.
- Comparing CPU scheduling and page replacement techniques.
- Understanding process states and process management.
- Applying the Banker's Algorithm to deadlock avoidance.
- Building an interactive web application using React and related technologies.
- Presenting algorithmic results through charts and visual simulations.
- Deploying a web application using Vercel.

## 9. Conclusion

OS Command Center brings several fundamental Operating System concepts together in one interactive platform.

By combining algorithmic simulations with visual explanations, the project helps students explore how operating systems handle CPU scheduling, processes, deadlocks, and memory management.

It also provided practical experience in modern frontend development, interactive UI design, algorithm implementation, and web application deployment.

---

**Developed as a 5th Semester Computer Engineering Project.**
