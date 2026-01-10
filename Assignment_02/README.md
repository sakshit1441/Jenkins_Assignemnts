# Assignment-02: Jenkins User Authentication and Authorization

## Overview

This assignment demonstrates a real-world implementation of **User Authentication** and **User Authorization** in Jenkins using **Role-Based Access Control (RBAC)**.
It also includes enabling **Google Single Sign-On (SSO)** for the admin user.

The setup simulates an organization with multiple teams where each team has controlled access to Jenkins jobs based on roles.

---

## Topics Covered

* User Authentication
* User Authorization
* Authorization Strategies
* Role-Based Access Control (RBAC)
* Google SSO Integration for Admin

---

## Part 1: User Authorization

### Organization Structure

| Team      | Jobs                         | Users                    |
| --------- | ---------------------------- | ------------------------ |
| Developer | dev-1, dev-2, dev-3          | developer-1, developer-2 |
| Testing   | test-1, test-2, test-3       | testing-1, testing-2     |
| DevOps    | devops-1, devops-2, devops-3 | devops-1, devops-2       |
| Admin     | All jobs                     | admin-1                  |

---

## Step 1: Enable Jenkins Security

Navigate to:

**Manage Jenkins → Security**

Configuration:

* Enable Security: Enabled
* Authentication: Jenkins’ Own User Database
* Authorization: Role-Based Strategy

This strategy is best suited for enterprise-level access control and fine-grained permission management.

[Screenshot: Jenkins Security Configuration Page] 

<img width="1781" height="359" alt="image" src="https://github.com/user-attachments/assets/1e3b2580-a609-47cb-b4c3-646aac898895" />
<img width="1660" height="118" alt="image" src="https://github.com/user-attachments/assets/e6a430d4-9fb2-45b0-93af-b111b96f3fb7" />



---

## Step 2: Install Required Plugins

Navigate to:

**Manage Jenkins → Plugins → Available**

Install the following plugins:

* Role-based Authorization Strategy
* Google Login Plugin (required for Part 2)

Restart Jenkins after installation.


[Screenshot: Installed Plugins List]

<img width="1567" height="202" alt="image" src="https://github.com/user-attachments/assets/b1f4c044-3295-4463-bee8-45b16c4a8a09" />
<img width="1563" height="193" alt="image" src="https://github.com/user-attachments/assets/f1f7f50d-0366-4c43-95d2-e196f2870981" />


---

## Step 3: Create Jenkins Users

Navigate to:

**Manage Jenkins → Users → Create User**

Create the following users:

* developer-1
* developer-2
* testing-1
* testing-2
* devops-1
* devops-2
* admin-1


[Screenshot: Jenkins Users List]

<img width="1747" height="632" alt="image" src="https://github.com/user-attachments/assets/3fa110de-4281-4084-bb23-958382b18e73" />

---

## Step 4: Create Jenkins Jobs

### Job Type

* Freestyle Project

### Build Step

Add the following build step to each job:

**Build → Execute Shell**

```bash
echo "Job Name: $JOB_NAME"
echo "Build Number: $BUILD_NUMBER"
```

### Job Names

#### Developer Jobs

* dev-1
* dev-2
* dev-3

#### Testing Jobs

* test-1
* test-2
* test-3

#### DevOps Jobs

* devops-1
* devops-2
* devops-3


[Screenshot: Sample Job Configuration]

<img width="1323" height="342" alt="image" src="https://github.com/user-attachments/assets/1a3915c2-c6e5-454c-a144-8bd397ba0c3e" />


---

## Step 5: Create Jenkins Views

Navigate to:

**Dashboard → New View**

| View Name      | Job Name Pattern |
| -------------- | ---------------- |
| Developer View | dev-.*           |
| Testing View   | test-.*          |
| DevOps View    | devops-.*        |

Views help restrict job visibility based on team roles.


[Screenshot: Jenkins Views Configuration]

<img width="1587" height="268" alt="image" src="https://github.com/user-attachments/assets/ad7f6e71-33a0-4a40-86d5-99b409a6609b" />
<img width="1583" height="287" alt="image" src="https://github.com/user-attachments/assets/dcfcdefb-3fae-42fe-a280-daa6c67708e0" />
<img width="1582" height="292" alt="image" src="https://github.com/user-attachments/assets/ba0425b7-1af6-4b9c-baa5-9f50797d91a6" />

---

## Step 6: Configure Role-Based Authorization

Navigate to:

**Manage Jenkins → Manage and Assign Roles**

---

### Global Roles

| Role      | Permissions     |
| --------- | --------------- |
| admin     | All permissions |
| developer | Overall Read    |
| testing   | Overall Read    |
| devops    | Overall Read    |

---

### Project Roles

#### Developer Project Role

| Setting     | Value                             |
| ----------- | --------------------------------- |
| Pattern     | dev-.*                            |
| Permissions | Read, Build, Configure, Workspace |

---

#### Testing Project Roles

**Primary Role (Full access to test jobs)**

| Setting     | Value                             |
| ----------- | --------------------------------- |
| Pattern     | test-.*                           |
| Permissions | Read, Build, Configure, Workspace |

**Additional View-Only Role (Dev jobs)**

| Setting     | Value  |
| ----------- | ------ |
| Pattern     | dev-.* |
| Permissions | Read   |

---

#### DevOps Project Roles

**Primary Role (DevOps jobs)**

| Setting     | Value                             |
| ----------- | --------------------------------- |
| Pattern     | devops-.*                         |
| Permissions | Read, Build, Configure, Workspace |

**View-Only Roles**

| Pattern | Permissions |
| ------- | ----------- |
| dev-.*  | Read        |
| test-.* | Read        |


[Screenshot: Project Roles Configuration]

<img width="1190" height="409" alt="image" src="https://github.com/user-attachments/assets/9a64f4c4-5db6-4c9a-bf9a-46bab8c4b419" />
<img width="1087" height="409" alt="image" src="https://github.com/user-attachments/assets/4ba9adcc-291c-42f2-b963-a97721ac0d21" />



---

### Assign Roles to Users

Navigate to:

**Manage Jenkins → Manage and Assign Roles → Assign Roles**

| User        | Assigned Role(s)                          |
| ----------- | ----------------------------------------- |
| developer-1 | developer                                 |
| developer-2 | developer                                 |
| testing-1   | testing, testing-dev-view                 |
| testing-2   | testing, testing-dev-view                 |
| devops-1    | devops, devops-dev-view, devops-test-view |
| devops-2    | devops, devops-dev-view, devops-test-view |
| admin-1     | admin                                     |


[Screenshot: Role Assignment Page]

<img width="626" height="493" alt="image" src="https://github.com/user-attachments/assets/82307caf-d405-4745-b99c-3c293ae107cd" />

---

## Verification Matrix

| User Type | Job Access Summary                                                |
| --------- | ----------------------------------------------------------------- |
| Developer | Full access to dev jobs only                                      |
| Testing   | Full access to test jobs, view-only access to dev jobs            |
| DevOps    | Full access to devops jobs, view-only access to dev and test jobs |
| Admin     | Full access to all jobs and configurations                        |

---

## Part 2: Google SSO for Admin

### Step 1: Google OAuth Configuration

1. Open Google Cloud Console
2. Create a new project
3. Configure OAuth Consent Screen
4. Create OAuth Client ID

**Application Type:** Web Application

**Authorized Redirect URI:**

```
http://<jenkins-url>/securityRealm/finishLogin
```

Note down:

* Client ID
* Client Secret

### Step 2: Configure Google SSO in Jenkins

Navigate to:

**Manage Jenkins → Security**

Authentication:

* Select Google Login Plugin
* Enter Client ID and Client Secret
* Optional: Restrict allowed domains

Save the configuration.

[Screenshot: Jenkins Google SSO Configuration]

<img width="1654" height="574" alt="image" src="https://github.com/user-attachments/assets/92cb56f2-3fc7-4763-8e9b-8c8b75baca6e" />


---

### Step 3: Admin User Mapping

* Login to Jenkins using Google account
* Jenkins automatically creates a user
* Assign the admin role to this user using Role-Based Strategy


---

## Authorization Strategies Overview

| Strategy      | Description                                  |
| ------------- | -------------------------------------------- |
| Legacy Mode   | Minimal security, not recommended            |
| Project-Based | Per-job permissions, hard to manage at scale |
| Matrix-Based  | Detailed but complex and error-prone         |
| Role-Based    | Scalable, clean, and enterprise-ready        |

---

## Final Conclusion

Role-Based Authorization Strategy is the most suitable approach for this setup because it provides:

* Clear separation of responsibilities
* Scalable access management
* Easy role maintenance
* Enterprise-level security standards

Author: Sakshi Totawar

