# Jenkins Agents, Executors & Load Distribution – Assignment 4
## 📌 Objective
This assignment demonstrates Jenkins agent configuration, load distribution, executor management, and node assignment across multiple operating systems using different agent launch methods. It also enforces time-based job execution, ensuring jobs run on agents during working hours and on the master node during non-working hours.

### 🧩 Topics Covered
- Configuring Jenkins agents
- Launching agents using different methods
- Executors and concurrency control
- Node labeling and job restriction
- Load distribution across nodes
- Time-based job execution (IST)
- CI pipelines with Git, Java, and Python
- Artifact archival and test coverage

### 🏗️ Jenkins Environment Overview

| Node    | OS     | Agent Launch Method         | Executors | Label  |
|---------|--------|-----------------------------|-----------|--------|
| Master  | Linux  | Built-in                    | Default   | master |
| Agent 1 | Ubuntu | Execute command on master   | 5         | assgn1 |
| Agent 2 | RHEL   | Launch via SSH              | 2         | assgn2 |
| Agent 3 | CentOS | Launch via SSH              | 3         | assgn3 |


### ⏰ Time-Based Execution Rule
All jobs follow the rule below:

9 AM – 6 PM (IST) → Job runs on assigned agent

Outside 9 AM – 6 PM (IST) → Job runs on master node

This logic is implemented using shell scripting and verified via console output.

## Part 1 – Ubuntu Agent (Assignment 4 – Part 1)

### Configuration
- **OS:** Ubuntu
- **Agent Launch Method:** Execute command on master
- **Executors:** 5
- **Label:** assgn1
- **Job Name:** Assgn4-1

### Job Highlights
- Local Git repository creation
- Branch operations (`master`, `devops`, `ninja`)
- Merge and rebase workflow
- Branch cleanup
- Time-based execution logic

### Verification--

![alt text](screenshot/1image.png)
![alt text](screenshot/2image.png)
![alt text](screenshot/3image.png)
![alt text](screenshot/4image.png)

## Part 2 – RHEL Agent (Assignment 4 – Part 2)

### Configuration
- **OS:** RHEL
- **Agent Launch Method:** SSH
- **Executors:** 2
- **Label:** assgn2
- **Job Name:** Assgn4-2

### Job Highlights
- Job restricted to RHEL agent using labels
- Time-based execution check using IST
- Validation of executor limit

### Screenshots
- Configuration of RHEL agent
- Job execution output
- Executor validation evidence

![alt text](screenshot/5image.png)
![alt text](screenshot/6image.png)

## Part 3 – CentOS Agent (Assignment 4 – Part 3)

### Configuration
- **OS:** CentOS
- **Agent Launch Method:** SSH
- **Executors:** 3
- **Label:** assgn3
- **Job Name:** Assgn4-3c

### CI Pipeline Overview (Python Project)
- GitHub SCM integration
- Python virtual environment creation
- Dependency installation
- Pytest execution
- Code coverage generation
- Artifact archival

### Tools Used
- Python 3.x
- Pytest
- Coverage
- Jenkins Artifact Archiver

![alt text](screenshot/7image.png)
![alt text](screenshot/8image.png)
![alt text](screenshot/9image.png)

## Post-Build Actions
- Archival of test coverage reports
- Jenkins UI displays downloadable artifacts
- Successful builds recorded with permalinks

## Final Outcome
- All agents configured correctly
- Executor limits enforced
- Jobs assigned to correct nodes
- Load distributed across nodes
- Time-based execution validated
- CI pipelines executed successfully

## Conclusion
This assignment demonstrates real-world Jenkins agent management, including:
- Multi-node architecture
- Secure SSH-based agent communication
- Efficient job scheduling
- CI automation with Git, Java, and Python
- Production-ready Jenkins best practices

