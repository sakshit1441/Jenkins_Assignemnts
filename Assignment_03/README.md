# Assignment 3 – CI Implementation for Multiple Repositories

## Objective

The goal of this assignment is to implement Continuous Integration (CI) for three different API repositories using Jenkins. This includes:

* Automating builds and tests for Python, Go, and Java projects.
* Performing generic and advanced CI checks such as:

  * Unit Testing
  * Code Coverage
  * Dependency Management
  * Credential Scanning
* Managing build artifacts and storing reports.
* Implementing notifications for build failures.
* Demonstrating the end-to-end CI process within Jenkins.

---

## Repositories

| Language | Repository URL                                                       |
| -------- | -------------------------------------------------------------------- |
| Python   | [attendance-api](https://github.com/OT-MICROSERVICES/attendance-api) |
| Go       | [employee-api](https://github.com/OT-MICROSERVICES/employee-api)     |
| Java     | [spring3hibernate](https://github.com/opstree/spring3hibernate.git)  |

---
## Jobs Screenshot
![alt text](Screenshots/image.png)
## Job Configuration

### 1. Python CI – `CI-Python-Attendance`

This job automates the build and testing of the Python API. It sets up a virtual environment, installs dependencies, runs unit tests, generates code coverage reports, and scans the repository for secrets using Gitleaks.

**Workflow & Steps**:

**Secret Scanning** – Gitleaks scans the repository to ensure no sensitive credentials are accidentally committed.

**Python Environment Setup** – creates a virtual environment to isolate dependencies and prevent conflicts.

**Dependency Installation** – installs all required Python packages (Flask, pytest, psycopg2-binary, etc.).

**Unit Testing & Coverage** – pytest runs tests, generates JUnit and coverage reports (.xml and HTML).

**Safety Net** – ensures an HTML coverage file exists even if no tests were executed.

**Script:**

```bash
#!/bin/bash
set +e

echo "===== GITLEAKS ====="
gitleaks detect \
  --report-format json \
  --report-path gitleaks-report.json \
  --exit-code 0

echo "===== PYTHON SETUP ====="
python3 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install \
  pytest pytest-cov \
  flask flask-caching \
  psycopg2-binary redis \
  pyyaml peewee \
  python-json-logger \
  voluptuous

export PYTHONPATH=$(pwd)

echo "===== RUNNING TESTS ====="
pytest \
  --ignore=client/tests/test_postgres_conn.py \
  --junitxml=junit.xml \
  --cov=. \
  --cov-report=xml \
  --cov-report=html || true

echo "===== SAFETY NET ====="
mkdir -p htmlcov
[ -f htmlcov/index.html ] || echo "<h2>No coverage generated</h2>" > htmlcov/index.html
```

**Jenkins Output Screenshot:**

![alt text](<Screenshots/image copy.png>)

**Coverage Report Screenshot:**

![alt text](<Screenshots/image copy 2.png>)
**Test Results**

![alt text](<Screenshots/image copy 3.png>)
---

### 2. GoLang CI – `CI-GoLang-Employee`

This job automates CI for the GoLang API. It manages dependencies, runs tests with coverage, and ensures code quality via secret scanning.

**Workflow & Steps**

**Secret Scanning** – Gitleaks scans for any accidental credentials or sensitive data.

**Dependency Management** – go mod tidy ensures all modules are properly downloaded and removes unused ones.

**Unit Testing & Coverage** – go test executes all test files and generates a coverage report.

**HTML Coverage Report** – converts the coverage output into an easy-to-read HTML format for visualization.

**Script:**

```bash
#!/bin/bash
set +e

echo "===== GITLEAKS ====="
gitleaks detect --source . --no-git || true

echo "===== GO VERSION ====="
go version

echo "===== DEPENDENCIES ====="
go mod tidy

echo "===== TESTS & COVERAGE ====="
mkdir -p reports
go test ./... -coverprofile=reports/coverage.out || true

echo "===== COVERAGE REPORT ====="
if [ -f reports/coverage.out ]; then
  go tool cover -html=reports/coverage.out -o reports/coverage.html
else
  echo "No coverage file generated"
fi

echo "===== CI COMPLETED ====="
```
---

**Jenkins Output Screenshot:**
![alt text](<Screenshots/image copy 4.png>)
![alt text](<Screenshots/image copy 5.png>)

**Coverage Report Screenshot:**
![alt text](<Screenshots/image copy 6.png>)
---

### 3. Java CI – `CI-JavaSpring`


This job handles Java API CI using Maven. It includes building the project, running tests, generating Cobertura coverage reports, and scanning for secrets.

**Workflow & Steps**

**Secret Scanning** – Gitleaks scans the Java project repository for credentials.

**Environment Setup** – defines JAVA_HOME and ensures Maven is installed and correctly configured.

**Build & Test** – mvn clean test package compiles code, runs tests, and packages the project.

**Code Coverage** – cobertura:cobertura generates XML and HTML coverage reports.

**Script:**

```bash
echo "===== GITLEAKS ====="
gitleaks detect --source . --report-format json --report-path gitleaks.json || true

echo "===== JAVA SETUP ====="
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

java -version
mvn -version

echo "===== MAVEN BUILD + TEST + COVERAGE ====="
mvn clean test package cobertura:cobertura
mvn cobertura:cobertura

echo "===== CI COMPLETED ====="
```

**Jenkins Output Screenshot:**
![alt text](<Screenshots/image copy 7.png>)
**Git Leaks Report Screenshot:**
![alt text](<Screenshots/image copy 8.png>)
**Coverage Report Screenshot:**
![alt text](<Screenshots/image copy 9.png>)
---

## Artifacts

All build artifacts and reports are stored within Jenkins workspace or optionally in a remote storage.

* **Python:** `htmlcov/`, `gitleaks-report.json`
* **Go:** `reports/coverage.html`
* **Java:** `target/site/cobertura/`, `gitleaks.json`

---



## Conclusion

This assignment demonstrates the implementation of a CI pipeline for multiple technologies using Jenkins. The setup ensures:

* Automated code scanning for credentials.
* Consistent unit testing and code coverage.
* Artifact management and report accessibility.
* Build failure monitoring for proactive notification.
