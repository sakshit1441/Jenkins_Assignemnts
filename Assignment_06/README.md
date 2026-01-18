# Jenkins Ansible Shared Library for Mongodb Deployment

## Overview

This repository contains a **Jenkins Shared Library** used to deploy **Mongodb** using **Ansible**.
The shared library is designed to be reusable, configurable, and environment-agnostic.

---

## Repositories Used

### 1. Jenkins Shared Library Repository

This repository contains the shared library code used by Jenkins pipelines.

```
https://github.com/sakshit1441/jenkins-mongodb-ansible-shared-lib.git
```

It includes:

* Shared library Groovy logic
* Configuration files
* Reusable Mongodb deployment workflow

---

### 2. Mongodb Ansible Role Repository

This repository contains the **Ansible roles and playbooks** for Mongodb installation and management.

```
https://github.com/OT-MyGurukulam/Ansible_33.git
```

It includes:

* Mongodb installation role
* Mongodb start/stop tasks
* Environment-specific inventories

---

## Pipeline Flow

```
Jenkinsfile
   |
   |-- Jenkins Shared Library
           |
           |-- Clone Mongodb Ansible Role Repo
           |-- User Approval (Optional)
           |-- Execute Ansible Playbook
           |-- Send Slack Notification
```

---

## Repository Structure (Shared Library)

```
jenkins-ansible-shared-lib/
│
├── vars/
│   └── mongodbAnsiblePipeline.groovy      # Shared library entry point
│
├── resources/
│   └── mongodb-config.yml        # Configuration file
│
└── README.md
```

---

## Configuration File

All required inputs are passed using a YAML configuration file stored inside the `resources/` directory.

### Example: `Mongodb-prod.yml`

```yaml
SLACK_CHANNEL_NAME: "#jenkins"
ENVIRONMENT: "prod"
CODE_BASE_PATH: "ansible-src/Assignment_5"
ACTION_MESSAGE: "Mongodb deployment started"
KEEP_APPROVAL_STAGE: true
```

---

## Jenkinsfile 

```groovy

@Library('Assignment_06') _
pipeline {
    agent {
        label 'Master'
    }
    stages {
        stage('Build') {
            steps {
                mongodbAnsiblePipeline(
                    configFile: 'mongodb-config.yml'
                    )
                echo "Running on JAVA node"
            }
        }
    }
}


```

---


## Screenshots

### Job Build Status
<img width="1876" height="596" alt="image" src="https://github.com/user-attachments/assets/8e726609-05be-4cea-b3e5-44611e1db567" />


### User approval 
<img width="1874" height="628" alt="image" src="https://github.com/user-attachments/assets/3d0f1b76-6502-4d34-a124-49d62ccaeb7c" />

### Ansible PlaybooK ran and succeeded
<img width="1877" height="869" alt="image" src="https://github.com/user-attachments/assets/d7c45201-8d1d-45fd-831d-19f92a2ceb8d" />


### Slack Notification
<img width="1061" height="263" alt="image" src="https://github.com/user-attachments/assets/d2bfed67-1f99-44de-a616-a90b9ae06f95" />


### Mongodb service status in the target Node
<img width="1890" height="384" alt="image" src="https://github.com/user-attachments/assets/873e3b42-a8f6-40e2-a809-89565e195baa" />


---

## Conclusion

This solution demonstrates how Jenkins Shared Libraries can be combined with Ansible roles to create a clean, reusable, and scalable Kafka deployment pipeline.
All configuration is externalized, making the pipeline easy to maintain and extend.

---
Author - Sakshi Totawar
