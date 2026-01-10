# Assignment 5 – Declarative CI Pipeline Using Jenkinsfile (Java Project)

---

## Assignment Overview

This assignment demonstrates the implementation of a **Declarative CI Pipeline** for a **Java-based project** using **Jenkinsfile**.

The pipeline follows CI best practices such as:
- Source code checkout
- Parallel execution of quality checks
- Optional scan skipping
- Report generation
- Manual approval before artifact publishing
- Slack and Email notifications

---

## Tools & Technologies Used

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

## Project Structure
```
.
├── Jenkinsfile
├── pom.xml
├── src/
│ └── main/java
├── target/
│ └── *.jar
└── README.md
```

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

## Pipeline Parameters (Optional Scan Control)

The pipeline allows users to **skip specific scans at build time** using Jenkins parameters.

| Parameter Name | Purpose |
|--------------|--------|
| SKIP_STABILITY | Skip Code Stability stage |
| SKIP_QUALITY | Skip Code Quality Analysis |
| SKIP_COVERAGE | Skip Code Coverage Analysis |

**Screenshot Placeholder:**  
<img width="1888" height="970" alt="image" src="https://github.com/user-attachments/assets/7db3bed4-a3ed-4a21-974b-d50b6da22243" />


---

##  Pipeline Stages Description

---

```
pipeline {
    agent any

    tools {
        maven 'Maven-3.6.3'
        jdk 'jdk-8'
    }

    parameters {
        booleanParam(name: 'RUN_STABILITY', defaultValue: true, description: 'Run Code Stability Scan')
        booleanParam(name: 'RUN_QUALITY', defaultValue: true, description: 'Run Code Quality Analysis')
        booleanParam(name: 'RUN_COVERAGE', defaultValue: true, description: 'Run Code Coverage Analysis')
    }

    environment {
        SLACK_CHANNEL = '#jenkins'
        EMAIL_TO = 'sakshit1441@gmail.com'
    }

```

### 1️⃣ Code Checkout
- Source code is cloned from GitHub using SCM configuration in Jenkinsfile.

**Screenshot Placeholder:**  
<img width="1289" height="919" alt="image" src="https://github.com/user-attachments/assets/b4e7a05c-7259-4057-8eab-72e839f1fcbd" 

```
 stages {

        /* ================= CODE CHECKOUT ================= */
        stage('Code Checkout') {
            steps {
                git url: 'https://github.com/opstree/spring3hibernate.git',
                    branch: 'master'
            }
        }

```



---

### 2️⃣ Parallel Stages Execution

The following stages run **in parallel** using Declarative Pipeline `parallel` block.

---

#### 🔹 Code Stability Stage
- Validates build stability using Maven commands (e.g., `mvn clean install`).
- Can be skipped using `SKIP_STABILITY` parameter.
---

#### 🔹 Code Quality Analysis Stage
- Performs static code analysis using **SonarQube**.
- Generates code quality metrics.
- Can be skipped using `SKIP_QUALITY` parameter.
```

        /* ================= PARALLEL ANALYSIS ================= */
        stage('Parallel Analysis') {
            parallel {

                stage('Code Stability') {
                    when { expression { params.RUN_STABILITY } }
                    steps {
                        catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                            sh 'mvn test'
                        }
                    }
                }

                stage('Code Quality Analysis') {
                    when { expression { params.RUN_QUALITY } }
                    steps {
                        catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                            sh 'mvn checkstyle:checkstyle'
                        }
                    }
                }
            }
        }

```
---

#### 🔹 Code Coverage Analysis Stage
- Measures test coverage using **JaCoCo**.
- Generates coverage reports.
- Can be skipped using `SKIP_COVERAGE` parameter.

```
 /* ================= CODE COVERAGE ================= */
        stage('Code Coverage Analysis') {
            when { expression { params.RUN_COVERAGE } }
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                    sh 'mvn clean test cobertura:cobertura'
                }
            }
        }
```
---

### 3️⃣ Report Generation
- Code Quality and Code Coverage reports are generated.
- Reports are archived as Jenkins build artifacts.

**Screenshot Placeholder:**  

<img width="1919" height="675" alt="image" src="https://github.com/user-attachments/assets/fd2c4feb-8a43-4af8-a830-4faa9624f5c5" />

---

### 4️⃣ Manual Approval Stage
- A manual **approval gate** is configured using Jenkins `input` step.
- User can **Approve** or **Reject** artifact publishing.

**Screenshot Placeholder:**  
<img width="1898" height="875" alt="image" src="https://github.com/user-attachments/assets/25519b94-f6de-4782-a223-01ab154d4245" />


---

### 5️⃣ Publish Artifacts
- Artifacts (JAR/WAR files) are published **only after approval**.
- If approval is denied, the publishing step is skipped.

📸 **Screenshot Placeholder:**  
<img width="1864" height="251" alt="image" src="https://github.com/user-attachments/assets/cb1071e2-7492-41be-984b-c413bc0ee01a" />


---

### 6️⃣ Notifications

---

#### Slack Notifications
- Notifications are sent for:
  - Build Success
  - Build Failure
  - Artifact Publish Status

**Screenshot Placeholder:**  
<img width="944" height="103" alt="image" src="https://github.com/user-attachments/assets/5b14fce0-fe04-4545-bdf2-eabc5dfa0c69" />
<img width="980" height="103" alt="image" src="https://github.com/user-attachments/assets/bd0ebf2e-6320-4fef-bd3b-60008bae20ce" />



---

#### Email Notifications
- Email notifications are sent to configured recipients with build status.

**Screenshot Placeholder:**  
<img width="1668" height="579" alt="image" src="https://github.com/user-attachments/assets/0c847ce5-5137-47e3-b84b-58b85fad2b48" />
<img width="1343" height="460" alt="image" src="https://github.com/user-attachments/assets/b2bdcd4e-cac1-4da9-a46e-d9ff9eb6c825" />


---

## Jenkinsfile Highlights

- Declarative Pipeline syntax used
- `parallel {}` block for concurrent stages
- `when {}` condition for skipping scans
- `input {}` for approval gate
- `post { success | failure }` for notifications
- Fully implemented using **Jenkinsfile**

---

##  Optional: Scripted Pipeline (Optional Requirement)

- The same CI workflow can also be implemented using **Scripted Pipeline**
- Provides more flexibility using Groovy scripting
- Optional as per assignment requirement
```
node {

    /********************************
     * TOOL CONFIGURATION
     ********************************/
    def mvnHome  = tool 'Maven-3.6.3'
    def javaHome = tool 'jdk-8'
    env.PATH = "${javaHome}/bin:${mvnHome}/bin:${env.PATH}"

    /********************************
     * CODE CHECKOUT
     ********************************/
    stage('Code Checkout') {
        echo "Cloning source code..."
        git branch: 'master',
            url: 'https://github.com/opstree/spring3hibernate.git'
    }

    /********************************
     * CLEAN (RUN ONCE)
     ********************************/
    stage('Clean Workspace') {
        echo "Running mvn clean once..."
        sh 'mvn clean'
    }

```

📸 **Screenshot Placeholder:**  
<img width="1891" height="687" alt="image" src="https://github.com/user-attachments/assets/fee21562-5c29-4714-b82b-16d8973d820d" />


---
### 6️⃣ Notifications

---

#### Slack Notifications
- Notifications are sent for:
  - Build Success
  - Build Failure
  - Artifact Publish Status

**Screenshot Placeholder:**  

<img width="980" height="103" alt="image" src="https://github.com/user-attachments/assets/bd0ebf2e-6320-4fef-bd3b-60008bae20ce" />

---

#### Email Notifications
- Email notifications are sent to configured recipients with build status.

**Screenshot Placeholder:**  

<img width="1343" height="460" alt="image" src="https://github.com/user-attachments/assets/b2bdcd4e-cac1-4da9-a46e-d9ff9eb6c825" />


---


**Author:** Sakshi Totawar  



