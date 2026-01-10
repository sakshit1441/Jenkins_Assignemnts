# Assignment 3 – Jenkins CI Checks Using  (Python, GoLang & Java)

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

### 1️⃣ Technology-Specific CI Checks

### Python – attendance-api

* Dependency Installation (`pip install -r requirements.txt`)
* Unit Testing using `pytest`
* Code Coverage using `pytest-cov`
```
echo "===== Python CI Pipeline Started ====="

python3 --version

# Install tools for Jenkins user
pip3 install --user pytest pytest-cov bandit safety

# Ensure PATH
export PATH=$PATH:$HOME/.local/bin

mkdir -p reports

echo "----- Running Unit Tests -----"
pytest utils/tests \
  --junitxml=reports/unit-test-report.xml || true

echo "----- Running Code Coverage -----"
pytest utils/tests \
  --cov=utils \
  --cov-report=xml:reports/coverage.xml || true

echo "----- Running Security Scan -----"
bandit -r . -f xml -o reports/bandit-report.xml || true

echo "----- Running Dependency Scan -----"
safety check --json > reports/dependency-report.json || true

echo "===== Python CI Pipeline Finished ====="
```

📸 **Screenshot Placeholder:**

> <img width="1874" height="666" alt="image" src="https://github.com/user-attachments/assets/1c4b5a5a-d6ce-4abe-a85f-94cbe5e9b4c2" />
<img width="1919" height="618" alt="image" src="https://github.com/user-attachments/assets/a7b473ff-1ffb-4758-ae26-4bf5a69c1c53" />
<img width="1875" height="953" alt="image" src="https://github.com/user-attachments/assets/fdcd0f55-a36b-43a1-abcd-9a0939f1115c" />
<img width="1909" height="746" alt="image" src="https://github.com/user-attachments/assets/10ec1246-16d8-4943-a8b8-c0804fd89525" />



---

### GoLang – employee-api

* Dependency Management using `go mod tidy`
* Unit Testing using `go test`
* Coverage Report using `go test -cover`
```
#!/bin/bash

echo "======================================"
echo "   Starting GoLang CI Pipeline"
echo "======================================"

# Create reports directory
mkdir -p reports

# Go version check
echo "----- Go Version -----"
go version

# Dependency management
echo "----- Dependency Management -----"
go mod tidy
go mod download

# Credential / Secret Scan
echo "----- Running Credential Scan -----"
gitleaks detect \
  --source . \
  --report-path reports/gitleaks-report.json \
  || true

# Unit Tests
echo "----- Running Unit Tests -----"
go test ./... -v | tee reports/go-unit-test-report.txt

# Code Coverage
echo "----- Generating Coverage Report -----"
go test ./... -coverprofile=reports/coverage.out
go tool cover -html=reports/coverage.out -o reports/coverage.html

# Static Code Analysis
echo "----- Static Analysis -----"
go vet ./... || true

echo "======================================"
echo "   GoLang CI Pipeline Finished"
echo "======================================"


```

📸 **Screenshot Placeholder:**

><img width="1879" height="850" alt="image" src="https://github.com/user-attachments/assets/eb5f5dea-9bcd-401f-8686-40b6dd073454" />
<img width="1577" height="419" alt="image" src="https://github.com/user-attachments/assets/d8fa732c-fce5-4fb9-a45f-1ec7157a9f09" />
<img width="1860" height="780" alt="image" src="https://github.com/user-attachments/assets/d0e1ecc7-4acf-49cc-89c1-7f34f032366d" />
<img width="1884" height="714" alt="image" src="https://github.com/user-attachments/assets/0198083b-6505-4919-8cb8-59926b01043e" />


---

### Java – spring3hibernate

* Build Tool: **Maven**
* Unit Testing using **JUnit**
* Code Coverage using **JaCoCo**
* Dependency Check via Maven

```
#!/bin/bash

echo "======================================"
echo "   Starting Java CI Pipeline"
echo "======================================"

# Create reports directory
mkdir -p reports

# Java Version
echo "----- Java Version -----"
java -version

# Maven Version
echo "----- Maven Version -----"
mvn -version

# Dependency Download
echo "----- Dependency Management -----"
mvn dependency:resolve

# Credential / Secret Scan
echo "----- Running Credential Scan -----"
gitleaks detect \
  --source . \
  --report-path reports/gitleaks-report.json \
  || true

# Unit Tests
echo "----- Running Unit Tests -----"
mvn test | tee reports/unit-test-report.txt

# Code Coverage (JaCoCo)
echo "----- Generating Coverage Report -----"
mvn jacoco:report

# Copy coverage report
cp -r target/site/jacoco reports/coverage || true

# Static Code Analysis
echo "----- Static Analysis -----"
mvn checkstyle:check || true
mvn spotbugs:check || true

echo "======================================"
echo "   Java CI Pipeline Finished"
echo "======================================"


```

📸 **Screenshot Placeholder:**

> <img width="1895" height="692" alt="image" src="https://github.com/user-attachments/assets/d805278e-3387-494e-bc39-1f47205c8f5a" />
<img width="1881" height="796" alt="image" src="https://github.com/user-attachments/assets/6f4345bd-423e-451b-905b-a8d4e6784318" />
<img width="1568" height="515" alt="image" src="https://github.com/user-attachments/assets/39d63d31-82a0-444d-a912-17155bc30985" />
<img width="1882" height="958" alt="image" src="https://github.com/user-attachments/assets/89d679af-6968-4f2f-89ca-0d801a293741" />
<img width="1876" height="959" alt="image" src="https://github.com/user-attachments/assets/2844b5d8-bca3-4cc5-8f85-d5d2e91e5298" />
<img width="1908" height="625" alt="image" src="https://github.com/user-attachments/assets/6721ce80-aa96-448c-a452-1930bcbe1526" />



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
    
* Trigger Condition:

  * Build Failure
  * Unstable Build

📸 **Screenshot Placeholder:**

> <img width="1690" height="750" alt="image" src="https://github.com/user-attachments/assets/f0fca69f-f6ef-4d93-a961-8986c525e70b" />
<img width="1686" height="823" alt="image" src="https://github.com/user-attachments/assets/a905bdb7-0059-44f8-aabb-feb44877661b" />
<img width="1677" height="558" alt="image" src="https://github.com/user-attachments/assets/5f1e22b5-a15b-4ee5-9ab5-25d70228ce4a" />



---

## Conclusion

This assignment demonstrates how Jenkins Freestyle Jobs can be used to perform CI checks across multiple technologies. By integrating testing, coverage, reporting, artifact management, and notifications, a robust CI pipeline is achieved for Python, GoLang, and Java-based applications.

---

## Author

**Sakshi Totawar**

---



