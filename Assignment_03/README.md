# Assignment 3 – CI Checks Using Jenkins (Freestyle Jobs)

##  Objective

Perform Continuous Integration (CI) checks on **three different API repositories** (Python, GoLang, Java) using **Jenkins Freestyle Jobs**. The goal is to automate code quality checks, generate reports, manage build artifacts, and configure failure notifications.

---

## Repositories Used

| Technology | Repository Name  |
| ---------- | ---------------- | 
| Python     | attendance-api   | 
| GoLang     | employee-api     | 
| Java       | spring3hibernate | 

---

## 🛠 Jenkins Job Configuration

Three **separate Jenkins Freestyle Jobs** are created:

1. **attendance-api-ci** (Python)
2. **employee-api-ci** (GoLang)
3. **spring3hibernate-ci** (Java)

Each job is responsible for:

* Pulling source code from GitHub
* Running CI checks
* Generating and storing reports
* Archiving build artifacts
* Sending notifications on failure

📸 **Screenshot Placeholder:**

> <img width="1912" height="722" alt="image" src="https://github.com/user-attachments/assets/6c777850-d3fc-4e2d-9baf-40dbe5ab733a" />


---

## Source Code Management (SCM)

* SCM Type: **Git**
* Repository URL: (as listed above)
* Branch: `main` / `master`
* Credentials: GitHub credentials (if required)

📸 **Screenshot Placeholder:**

> <img width="1425" height="784" alt="image" src="https://github.com/user-attachments/assets/92d53d47-4887-4078-83a0-759386281237" />


---

## CI Checks Implemented

### 1️⃣ Generic CI Checks (Common for All)

* Git Checkout Validation
* Build Trigger Verification
* Workspace Cleanup (Pre/Post Build)
* Credential Scanning (if applicable)

📸 **Screenshot Placeholder:**

> *Add screenshot of build steps configuration*

---

### 2️⃣ Technology-Specific CI Checks

### Python – attendance-api

* Dependency Installation (`pip install -r requirements.txt`)
* Unit Testing using `pytest`
* Code Coverage using `pytest-cov`

📸 **Screenshot Placeholder:**

> *Add screenshot of Python test execution logs*

---

### GoLang – employee-api

* Dependency Management using `go mod tidy`
* Unit Testing using `go test`
* Coverage Report using `go test -cover`

📸 **Screenshot Placeholder:**

> *Add screenshot of Go test and coverage output*

---

### Java – spring3hibernate

* Build Tool: **Maven**
* Unit Testing using **JUnit**
* Code Coverage using **JaCoCo**
* Dependency Check via Maven

📸 **Screenshot Placeholder:**

> *Add screenshot of Maven build and test results*

---

## Reports Management

* Test Reports published using Jenkins plugins:

  * JUnit Plugin
  * Coverage Plugin (JaCoCo / Cobertura)
* Reports accessible from **Build → Test Results / Coverage**

📸 **Screenshot Placeholder:**

> *Add screenshot of test report page in Jenkins*

---

## Artifact Management

### Artifact Storage Choice

* Storage Type: **Local Jenkins Storage**
* Artifacts Archived:

  * Test reports
  * Coverage reports
  * Build outputs (JAR / binaries if any)

Configured using **Archive the Artifacts** option.

📸 **Screenshot Placeholder:**

> *Add screenshot of archived artifacts section*

---

##  Failure Notifications

* Notification Type:

  * Email Notification
  * Slack Notification (optional)
* Trigger Condition:

  * Build Failure
  * Unstable Build

📸 **Screenshot Placeholder:**

> *Add screenshot of notification configuration*

---

## Build Result Verification

* Successful builds show:

  * ✅ Passed tests
  * 📊 Generated reports
  * 📦 Archived artifacts
* Failed builds trigger notifications

📸 **Screenshot Placeholder:**

> *Add screenshot of a successful build summary*

---

## Conclusion

This assignment demonstrates how Jenkins Freestyle Jobs can be used to perform CI checks across multiple technologies. By integrating testing, coverage, reporting, artifact management, and notifications, a robust CI pipeline is achieved for Python, GoLang, and Java-based applications.

---

## Author

**Sakshi Totawar**

---
