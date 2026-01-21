# Assignment-4: Jenkins Agent Configuration & Load Distribution 

## Objective

The objective of this assignment is to understand and implement **Jenkins node (agent) configuration**, **load distribution using executors**, and **job assignment using labels**.

This assignment demonstrates how Jenkins distributes workloads across multiple machines and how time-based execution logic can be used to control where jobs run.

---

## Steps involved

* Configuring Jenkins Agents (Nodes)
* Launching agents using different methods
* Executors and load control
* Assigning nodes using labels
* Time-based job execution (Business hours vs Off hours)

---

## Environment Overview

| Node  | OS     | Launch Method                 | Executors | Assignment           |
| ---------- | ------ | ----------------------------- | --------- | -------------------- |
| ``Built-in-Node`` | Ubuntu | Built-in                      | Default   | Fallback             |
| ``ubuntu-agent``    | Ubuntu-22 | Execute command on controller | 5         | Assignment 1 |
| ``RHEL-agent``    | RHEL-9   | SSH                           | 2         | Assignment 2 |
| ``CentOS-9``    | CentOS-9 | SSH                           | 3         | Assignment 3         |

---
> 📸 Screenshot: Online Status of Nodes
<img width="1866" height="993" alt="image" src="https://github.com/user-attachments/assets/bdd4cfbe-b41e-4d69-ae2b-da5f1cb0fc64" />


## Execution of Assignment-1 – Part1 on ``ubuntu-agent``

### Goal

Configure an Ubuntu node using the **"Launch agent via execution of command on the controller"** method and restrict it to **5 concurrent jobs**.

### Steps

1. Go to **Manage Jenkins → Manage Nodes and Clouds**

2. Click **New Node**

3. Enter Node Name: `ubuntu-agent`

4. Select **Permanent Agent**

5. Configure:

   * Number of Executors: `5`
   * Remote root directory: `/var/lib/jenkins`
   * Labels: `assignment1`
   * Launch method: **Launch agent by executing command on the controller**

6. Copy the generated agent command

7. Execute the command on the controller terminal

### Running Jenkins Agent as a systemd Service (Best Practice)

To ensure the Jenkins agent runs in the background and automatically starts after reboot, the agent is configured as a **systemd service**.

This prevents the agent from stopping when the SSH session is closed and makes the setup production-ready.

### Step 1: Create systemd service file

```bash
sudo nano /etc/systemd/system/jenkins-agent.service
```
### Paste the following content:
```ini
[Unit]
Description=Jenkins Agent
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/agent.jar \
  -url http://15.206.90.145:8080/ \
  -secret f4d62bed815205bacb864380881c48dde8b93607755b6d607752ef8484c9999e \
  -name "ubuntu-node" \
  -webSocket \
  -workDir "/home/ubuntu"
Restart=always

[Install]
WantedBy=multi-user.target
```
Save and exit
### Step 2: Reload systemd and start the service
```bash
sudo systemctl daemon-reload
sudo systemctl enable jenkins-agent
sudo systemctl start jenkins-agent
```
### Step 3: Check service status
```bash
sudo systemctl status jenkins-agent
```
### Screenshot Placeholder

> 📸 Screenshot: Ubuntu node configuration
<img width="1866" height="993" alt="image" src="https://github.com/user-attachments/assets/7eefd7ae-90bb-47b5-a9a1-0c4c9dc7c6c1" />

> 📸 Screenshot: Console Outuput of Job running on ``ubuntu-agent``
<img width="1899" height="970" alt="image" src="https://github.com/user-attachments/assets/6ec58fc4-b4bb-465d-b795-b37255c271e1" />


---

## Execution of Assignment-2 ``RHEL-agent``

### Goal

Configure a RHEL node using **SSH-based agent launch** and restrict it to **2 concurrent jobs**.

### Steps

1. Create a RHEL EC2 with Java installed
    - Command to install Java on RHEL
    ```bash
    sudo yum update -y
    sudo dnf install -y java-21-openjdk
    ```

2. Create `jenkins` user on the RHEL machine

3. Configure SSH key-based authentication

4. Go to **Manage Jenkins → Manage Nodes and Clouds → New Node**

5. Node Name: `RHEL-agent`

6. Configure:

   * Number of Executors: `2`
   * Remote root directory: `/home/jenkins`
   * Labels: `assignment2 `
   * Launch method: **Launch agents via SSH**

7. Add SSH credentials in Jenkins

8. Save and verify agent is online

### Screenshot of Output
> 📸 Screenshot: ``RHEL-agent`` node configuration
<img width="1866" height="993" alt="image" src="https://github.com/user-attachments/assets/683a1321-3aa0-4df4-83c0-f72c33cf12f1" />

> 📸 Screenshot: Console Outuput of Job running on ``RHEL-agent``
<img width="1916" height="741" alt="image" src="https://github.com/user-attachments/assets/1d886306-8904-4814-9cf6-d0ac9e1e3251" />




---

## Execution of Assignment-3 ``CentOS-9``

### Goal

Configure a CentOS node using **SSH-based agent launch** and restrict it to **3 concurrent jobs**.

### Steps

1. Create CentOS server with Java installed

2. Create `jenkins` user and configure SSH access

3. Add the node in Jenkins

4. Configure:

   * Number of Executors: `3`
   * Remote root directory: `/home/jenkins`
   * Labels: `assignment3 `
   * Launch method: **Launch agents via SSH**

5. Save and confirm agent connectivity

### Screenshot Placeholder

> 📸 Screenshot: ``CentOS-9-agent`` node configuration
<img width="1866" height="993" alt="image" src="https://github.com/user-attachments/assets/001f674e-fe9f-4a44-b15e-2cdde869d99f" />


> 📸 Screenshot: Console Outuput of Job running on ``CentOS-9-agent``
<img width="1889" height="965" alt="image" src="https://github.com/user-attachments/assets/f4481bd7-d836-4055-a1b8-9b15534c1765" />


---

## Time-Based Job Execution Logic

### Requirement

* **Between 9 AM – 6 PM (IST):** Jobs must run on their assigned agents
* **Outside business hours:** Jobs must run on the Jenkins controller

### Implementation
The logic is implemented by defining execution timings of jobs in pipeline script. 

> 📸 Screenshot: Execute shell with time-based execution
<img width="1866" height="993" alt="image" src="https://github.com/user-attachments/assets/015ecca8-6062-4f15-bf30-4843c2b08ac5" />


---

## Executor & Load Distribution Validation

* Ubuntu node runs max **5 jobs** in parallel
* RHEL node runs max **2 jobs** in parallel
* CentOS node runs max **3 jobs** in parallel

Jenkins automatically queues jobs when executor limits are reached.

## Conclusion

This assignment demonstrates how Jenkins:

* Scales using multiple agents
* Controls load using executors
* Assigns jobs using labels
* Uses time-based logic for intelligent job execution
---

## Author

**Sakshi Totawar**
