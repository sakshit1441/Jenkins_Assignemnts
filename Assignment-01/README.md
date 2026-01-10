#  Jenkins Assignment 1 – README

##  Overview

This assignment demonstrates the creation of Jenkins jobs to automate **Git operations**, **parameterized builds**, **job chaining**, and **notification mechanisms** using **Slack and Email**.
The assignment is divided into **two parts**, focusing on CI automation and job dependency handling.

---

##  Part 1: Git Operations Using Jenkins Job

###  Objective

Create a Jenkins job that performs multiple Git operations.
If **any step fails**, Slack and Email notifications should be sent automatically.

###  Operations Performed

The Jenkins job performs the following Git operations sequentially:

1. Create a new Git branch
2. List all existing branches
3. Merge one branch into another
4. Rebase one branch with another branch
5. Delete a Git branch

All steps are executed using shell commands within the Jenkins job.

---

###  Jenkins Job Configuration

* Job Type: Freestyle / Pipeline
* Source Code Management: Git
* Build Steps: Shell scripts for Git operations
* Post-build Actions:

  * Slack Notification
  * Email Notification

---

###  Screenshots (Part 1)

* Jenkins Job Configuration
  
  <img width="1355" height="675" alt="image" src="https://github.com/user-attachments/assets/14da9094-0f6b-40dd-a04e-61d09b9c6437" />
  <img width="1280" height="132" alt="image" src="https://github.com/user-attachments/assets/e5c42ac6-2d66-427f-945d-6aaa6cc31206" />
  <img width="1345" height="812" alt="image" src="https://github.com/user-attachments/assets/769de052-53e3-4321-9d14-44af2214d4b8" />
  <img width="917" height="645" alt="image" src="https://github.com/user-attachments/assets/d7e1948d-6578-414b-b386-57defe7b4d51" />
  <img width="990" height="781" alt="image" src="https://github.com/user-attachments/assets/2b0ada48-9320-4e05-a80d-3f2cdb190f43" />
  <img width="1431" height="845" alt="image" src="https://github.com/user-attachments/assets/080bb9d7-8cda-4d5e-8806-61cb3f8a604f" />
  <img width="1249" height="721" alt="image" src="https://github.com/user-attachments/assets/d0cf34ca-1888-449b-92de-94b5921202f2" />
  <img width="1049" height="277" alt="image" src="https://github.com/user-attachments/assets/3b8ae2ae-6d02-4037-9415-5c12368592d3" />


* Console Output showing Git operations
  <img width="1575" height="787" alt="image" src="https://github.com/user-attachments/assets/f374868f-c553-495c-b8d9-34e921596350" />



* Slack Notification (Failure/Success)
  <img width="1358" height="283" alt="image" src="https://github.com/user-attachments/assets/e3c0e65a-4cb6-4eb6-8f0f-708e33205534" />


* Email Notification (Failure/Success)
  <img width="1552" height="787" alt="image" src="https://github.com/user-attachments/assets/b2b44ae4-b743-4996-84bc-65b383a951a2" />
  <img width="1600" height="348" alt="image" src="https://github.com/user-attachments/assets/8bee3f0a-9a9f-49da-910b-35b1f47f6df6" />



---

##  Part 2: Parameterized Job & Job Chaining

###  Objective

Create two Jenkins jobs where:

* Job 1 creates a file using an input parameter
* Job 2 publishes the file content using a web server
* Job 2 runs **automatically only after Job 1 succeeds**
* Slack and Email notifications are sent on **failure and success**

---

##  Job 1: Create File Using Input Parameter

###  Description

This Jenkins job accepts a **string parameter** called `<Ninja Name>` and performs the following actions:

* Creates a file
* Adds content to the file in the format:

  ```
  <Ninja Name> from DevOps Ninja
  ```

###  Configuration Details

* Job Type: Freestyle / Pipeline
* Parameter Type: String Parameter (`Ninja Name`)
* Build Step: Shell script to create and write to the file

---

###  Screenshots (Job 1)

* Parameter Configuration
  <img width="1310" height="276" alt="image" src="https://github.com/user-attachments/assets/b1cc3550-1128-4168-8404-978d65239bd5" />
  <img width="823" height="542" alt="image" src="https://github.com/user-attachments/assets/e79b2022-0824-493e-8842-46b41c05f8b1" />
  <img width="1300" height="426" alt="image" src="https://github.com/user-attachments/assets/56320198-e189-468e-bb7e-3663a7e9eba1" />
  <img width="1322" height="326" alt="image" src="https://github.com/user-attachments/assets/fc8fd63a-0f75-4b83-8c51-9b8f7a37a4cf" />
  <img width="996" height="580" alt="image" src="https://github.com/user-attachments/assets/0c54213e-1985-4ad5-86f4-4a7af2245063" />

* Console Output showing file creation

  <img width="1288" height="331" alt="image" src="https://github.com/user-attachments/assets/2b4c395f-3d72-4b31-94f2-b7fa74b390b8" />

* Slack Notification (Success/Failure)

  <img width="924" height="222" alt="image" src="https://github.com/user-attachments/assets/e49f5ff3-5a23-4106-b315-d163524749f1" />


* Email Notification (Success/Failure)
  <img width="818" height="380" alt="image" src="https://github.com/user-attachments/assets/277cea8a-22d3-4144-9714-c2c0011b4763" />




---

##  Job 2: Publish File Content Using Web Server

###  Description

This job publishes the file created in **Job 1** using a web server (for example: Apache / Nginx / Python HTTP server).

###  Configuration Details

* Job Trigger:

  * Automatically triggered **after Job 1 completes successfully**
* Build Step:

  * Publish file content via web server
* Post-build Actions:

  * Slack Notification
  * Email Notification

---

###  Job Dependency Configuration

* Jenkins is configured so that:

  * Job 2 runs **only if Job 1 is successful**
  * Job 2 does **not** run if Job 1 fails

---

###  Screenshots (Job 2)

* Upstream Job Trigger Configuration

  <img width="1288" height="224" alt="image" src="https://github.com/user-attachments/assets/16636c3e-4a9c-4d66-90d7-c8e884c60a2d" />
  <img width="510" height="295" alt="image" src="https://github.com/user-attachments/assets/3cc4a79e-87d6-4cf1-81cc-9a4429d318d9" />


* Web Server Configuration
  <img width="1264" height="739" alt="image" src="https://github.com/user-attachments/assets/cb500f04-690d-4034-8f7b-f0146b92393c" />


* Published File Output in Browser

  <img width="1224" height="447" alt="image" src="https://github.com/user-attachments/assets/d4cb3496-474f-45c3-b243-47aaaa641a64" />



* Slack Notification (Success/Failure)

 <img width="792" height="54" alt="image" src="https://github.com/user-attachments/assets/77892dac-fcf8-4c68-a464-e96ea61faedc" />



* Email Notification (Success/Failure)

 <img width="966" height="239" alt="image" src="https://github.com/user-attachments/assets/f103b05d-bb88-40c0-8b64-5f08ab6b78b8" />



---

##  Notifications Configuration

###  Slack Notifications

* Notifications are sent on:

  * Job failure
  * Job success
* Configured using Jenkins Slack Plugin

###  Email Notifications

* Notifications are sent on:

  * Job failure
  * Job success
* Configured using Jenkins Email Extension Plugin

---

##  Final Outcome

* All Git operations are automated using Jenkins
* Parameterized builds are implemented successfully
* Job chaining is configured correctly
* Slack and Email notifications work for both success and failure cases
* Jenkins pipeline follows CI/CD best practices

---

##  Conclusion

This assignment showcases Jenkins capabilities for **automation, parameter handling, job dependency, and alerting mechanisms**, making it suitable for real-world DevOps CI/CD workflows.

Author: Priyanshu Negi

