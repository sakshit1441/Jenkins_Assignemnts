# Assignment 5 – Declarative CI Pipeline Using Jenkinsfile (Java Project)

---

## 📘 Assignment Overview

This assignment demonstrates the implementation of a **Declarative CI Pipeline** for a **Java-based project** using **Jenkinsfile**.

The pipeline follows CI best practices such as:
- Source code checkout
- Parallel execution of quality checks
- Optional scan skipping
- Report generation
- Manual approval before artifact publishing
- Slack and Email notifications

---

## 🛠️ Tools & Technologies Used

| Category | Tool |
|--------|------|
| CI/CD | Jenkins |
| Language | Java |
| Build Tool | Maven |
| SCM | GitHub |
| Code Quality | SonarQube |
| Code Coverage | JaCoCo |
| Notifications | Slack, Email |

---

## 📂 Project Structure

.
├── Jenkinsfile
├── pom.xml
├── src/
│ └── main/java
├── target/
│ └── *.jar
└── README.md

---

## 🔄 CI Pipeline Flow (Declarative)

1. Code Checkout
2. Parallel Execution of:
   - Code Stability
   - Code Quality Analysis
   - Code Coverage Analysis
3. Report Generation
4. Manual Approval
5. Artifact Publishing
6. Slack & Email Notifications

---

## ⚙️ Pipeline Parameters (Optional Scan Control)

The pipeline allows users to **skip specific scans at build time** using Jenkins parameters.

| Parameter Name | Purpose |
|--------------|--------|
| SKIP_STABILITY | Skip Code Stability stage |
| SKIP_QUALITY | Skip Code Quality Analysis |
| SKIP_COVERAGE | Skip Code Coverage Analysis |

📸 **Screenshot Placeholder:**  
`[SS-1: Jenkins Build Parameters – Skip Scan Options]`

---

## 🧩 Pipeline Stages Description

---

### 1️⃣ Code Checkout
- Source code is cloned from GitHub using SCM configuration in Jenkinsfile.

📸 **Screenshot Placeholder:**  
`[SS-2: Code Checkout Stage Output]`

---

### 2️⃣ Parallel Stages Execution

The following stages run **in parallel** using Declarative Pipeline `parallel` block.

---

#### 🔹 Code Stability Stage
- Validates build stability using Maven commands (e.g., `mvn clean install`).
- Can be skipped using `SKIP_STABILITY` parameter.

📸 **Screenshot Placeholder:**  
`[SS-3: Code Stability Stage Logs]`

---

#### 🔹 Code Quality Analysis Stage
- Performs static code analysis using **SonarQube**.
- Generates code quality metrics.
- Can be skipped using `SKIP_QUALITY` parameter.

📸 **Screenshot Placeholder:**  
`[SS-4: SonarQube Code Quality Report]`

---

#### 🔹 Code Coverage Analysis Stage
- Measures test coverage using **JaCoCo**.
- Generates coverage reports.
- Can be skipped using `SKIP_COVERAGE` parameter.

📸 **Screenshot Placeholder:**  
`[SS-5: JaCoCo Code Coverage Report]`

---

### 3️⃣ Report Generation
- Code Quality and Code Coverage reports are generated.
- Reports are archived as Jenkins build artifacts.

📸 **Screenshot Placeholder:**  
`[SS-6: Jenkins Archived Reports Section]`

---

### 4️⃣ Manual Approval Stage
- A manual **approval gate** is configured using Jenkins `input` step.
- User can **Approve** or **Reject** artifact publishing.

📸 **Screenshot Placeholder:**  
`[SS-7: Manual Approval Input Prompt]`

---

### 5️⃣ Publish Artifacts
- Artifacts (JAR/WAR files) are published **only after approval**.
- If approval is denied, the publishing step is skipped.

📸 **Screenshot Placeholder:**  
`[SS-8: Published Artifacts in Jenkins]`

---

### 6️⃣ Notifications

---

#### 🔔 Slack Notifications
- Notifications are sent for:
  - Build Success
  - Build Failure
  - Artifact Publish Status

📸 **Screenshot Placeholder:**  
`[SS-9: Slack Notification Message]`

---

#### 📧 Email Notifications
- Email notifications are sent to configured recipients with build status.

📸 **Screenshot Placeholder:**  
`[SS-10: Email Notification Screenshot]`

---

## 📜 Jenkinsfile Highlights

- Declarative Pipeline syntax used
- `parallel {}` block for concurrent stages
- `when {}` condition for skipping scans
- `input {}` for approval gate
- `post { success | failure }` for notifications
- Fully implemented using **Jenkinsfile**

---

## 🧪 Optional: Scripted Pipeline (Optional Requirement)

- The same CI workflow can also be implemented using **Scripted Pipeline**
- Provides more flexibility using Groovy scripting
- Optional as per assignment requirement

📸 **Screenshot Placeholder:**  
`[SS-11: Scripted Pipeline Execution Output]`

---

## ✅ Assignment Outcome

✔ Declarative CI Pipeline using Jenkinsfile  
✔ Parallel execution of quality checks  
✔ Optional scan skipping  
✔ Report generation  
✔ Manual approval before publishing  
✔ Artifact publishing  
✔ Slack & Email notifications  

---

## 📌 Notes for Evaluator

- All pipeline logic is implemented via **Jenkinsfile**
- Screenshot placeholders are clearly mentioned
- Pipeline follows CI/CD industry best practices

---

**Author:** Sakshi Totawar  

