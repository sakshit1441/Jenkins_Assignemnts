# 📝 Assignment 4 – Jenkins Agents, Executors & Time-Based Scheduling

## Overview

In this assignment, I configured Jenkins with multiple agent nodes and implemented time-based job execution. The goal was to demonstrate agent configuration methods, executor limits, load distribution, node assignment using labels, and conditional execution based on business hours.

This setup ensures that Jenkins jobs run on dedicated agent nodes during office hours (9 AM – 6 PM) and fall back to the Jenkins master (built-in node) during non-office hours.

---

## ⚙️ Infrastructure Setup

* **Jenkins Master**: EC2 instance with Jenkins installed (acts as the built-in node)
* **Agent Nodes**:

  * Ubuntu EC2 instance
  * RHEL EC2 instance
  * CentOS EC2 instance



> 📸 *Screenshot: Jenkins Nodes overview showing master (built-in) and all configured agents*

<img width="1740" height="700" alt="Screenshot 2026-01-07 215116" src="https://github.com/user-attachments/assets/db553ae9-3097-4e2f-87e2-0e6df58b1f94" />



---

## ⚙️ Agent Configuration Details

### 1. Ubuntu Agent (Assignment 1 – Part 1)

* Connection Method: Execute command on the master
* Executors: 5
* Label: `assignment1-part1`
* Purpose: Handle Assignment 1 workloads during office hours

> 📸 *Screenshot: Ubuntu node configuration with executors and label*

<img width="2842" height="1026" alt="image" src="https://github.com/user-attachments/assets/31265cd3-827b-46f5-88a4-ef3d1471579f" />

<img width="2842" height="1508" alt="image" src="https://github.com/user-attachments/assets/b95a7900-0ceb-4237-b2c7-8c606720b591" />

---

### 2. RHEL Agent (Assignment 2 – Part 2)

* Connection Method: Launch agent via SSH
* Executors: 2
* Label: `assignment2-part2`
* Purpose: Handle Assignment 2 workloads during office hours

> 📸 *Screenshot: RHEL node SSH configuration and executor settings*

<img width="2842" height="1026" alt="image" src="https://github.com/user-attachments/assets/fd88a55b-7890-42f8-92ad-c5c5a77baad4" />

<img width="2842" height="1508" alt="image" src="https://github.com/user-attachments/assets/f5fe6034-9808-42ba-8127-2b0d97504bda" />

---

### 3. CentOS Agent (Assignment 3)

* Connection Method: Launch agent via SSH
* Executors: 3
* Label: `assignment3`
* Purpose: Handle Assignment 3 workloads during office hours

> 📸 *Screenshot: CentOS node SSH configuration and executor settings*

<img width="2842" height="1026" alt="image" src="https://github.com/user-attachments/assets/2de05713-5154-4850-bb2b-32daecc50c5e" />

<img width="2842" height="1508" alt="image" src="https://github.com/user-attachments/assets/47a42dc4-d73c-4496-8e1d-3f31c0258012" />

---

## ⚙️ Pipeline Job Configuration

A single parameterized Jenkins pipeline job was created to handle all assignments. The job uses node labels and time-based logic to decide where execution should happen.

### Key Characteristics

* **Single pipeline job** for all assignments
* **Choice parameter** to select the assignment label
* **Time-based logic** implemented inside the pipeline
* **No default agent allocation** using `agent none`

> 📸 *Screenshot: Pipeline job configuration with parameters*

---

## ⏱️ Time-Based Execution Logic

The pipeline checks the current system time (Asia/Kolkata timezone) at runtime:

* **Between 9 AM – 6 PM**

  * Job runs only on the selected agent node (Ubuntu, RHEL, or CentOS)
* **Outside 9 AM – 6 PM**

  * Job runs on the Jenkins master (built-in node)

This ensures controlled usage of agents during business hours and safe fallback execution during off-hours.

> 📸 *Screenshot: 

<img width="2842" height="1076" alt="image" src="https://github.com/user-attachments/assets/a7ec7bca-c8b7-4a0e-9d49-dda18ec068f2" />

<img width="2858" height="1522" alt="image" src="https://github.com/user-attachments/assets/d87e76ed-c0ce-4d0b-89e8-f9f27e3fa003" />


---

## ⚙️ Load Distribution & Executors

* Executor limits were defined at the node level (5, 2, and 3 respectively)
* Jenkins automatically queues jobs when executors are busy
* This ensures proper load distribution without additional pipeline logic

---

## 📌 Conclusion

This assignment demonstrates a clean and scalable Jenkins setup using:

* Proper agent configuration methods
* Executor-based load control
* Label-based node assignment
* Time-based execution logic using a single pipeline

The solution avoids duplication, follows Jenkins best practices, and clearly separates scheduling (cron) from execution logic (pipeline).
