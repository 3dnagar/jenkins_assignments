# Jenkins Shared Library for Kafka Automation using Ansible

## Project Overview

This project implements a **Jenkins Shared Library–based CI/CD pipeline** to orchestrate **Ansible automation for Kafka**.  
The primary goal is to demonstrate **pipeline design, reusability, approvals, configuration management, and automation flow**.

> Note: Kafka installation itself is not performed. The Ansible playbook is intentionally minimal to validate CI/CD orchestration.

---

## Objectives

| Objective | Description |
|--------|-------------|
| Shared Library | Centralize Jenkins pipeline logic |
| Configuration Driven | Use YAML config instead of hardcoding |
| Approval Gate | Manual approval for production |
| Ansible Integration | Execute playbooks via Jenkins |
| Notifications | Post-deployment notification |
| Clean Jenkinsfile | Minimal Jenkinsfile, logic in library |

---

## Repositories Used

| Repository | Purpose |
|---------|--------|
| `Kafka-shared-lib` | Jenkins Shared Library (pipeline logic) |
| `kafka-ansible-deployment` | Kafka Ansible project & Jenkinsfile |

---

## Infrastructure & Code Structure (Tree View)

### Jenkins Shared Library Repository
```
Kafka-shared-lib/
├── vars/
│ └── kafkaAnsiblePipeline.groovy
├── resources/
│ └── kafka-config.yaml
└── README.md
```


### Kafka Project Repository
```
kafka-ansible-deployment/
├── Jenkinsfile
├── env/
│ └── prod/
│ ├── kafka-playbook.yml
│ └── inventory
└── roles/
```

---

## Jenkins Shared Library Design

### Pipeline Stages

| Stage Name | Purpose |
|---------|--------|
| Load Configuration | Read YAML config from shared library |
| User Approval | Manual approval before execution |
| Kafka Ansible Execution | Run Ansible playbook |
| Notification | Send pipeline status notification |

---

## Configuration File

**Location:** `resources/kafka-config.yaml`

```yaml
SLACK_CHANNEL_NAME: jenkins-alerts
ENVIRONMENT: prod
CODE_BASE_PATH: env/prod
ACTION_MESSAGE: "Kafka deployment completed successfully"
KEEP_APPROVAL_STAGE: true
```

### Pipeline Execution Flow

```
Developer
   |
   | Push Code
   v
Git Repository
   |
   | Jenkinsfile
   v
Jenkins Pipeline
   |
   | Load Shared Library
   | Read Config
   | Approval Gate
   | Run Ansible
   | Send Notification
   v
Execution Complete
```

## Verification


![alt text](image.png)

![alt text](screenshot/2image.png)

## Key Learnings

| Area | Description |
|-----|-------------|
| Jenkins Shared Library | Implemented reusable pipeline logic using Jenkins Shared Libraries to avoid duplication and improve maintainability. |
| Configuration-Driven Pipelines | Used external YAML configuration files to control pipeline behavior without modifying Jenkinsfile or library code. |
| Approval-Based Deployments | Implemented manual approval gates to ensure controlled and secure production deployments. |
| Jenkins + Ansible Integration | Integrated Jenkins with Ansible to automate infrastructure and application workflows through CI/CD pipelines. |
| CI/CD Debugging | Gained hands-on experience troubleshooting pipeline failures, environment issues, PATH problems, and Ansible execution errors. |


### Final Status
```
Component	Status
Shared Library	✅
Jenkinsfile	✅
Approval Stage	✅
Ansible Execution	✅
Pipeline Success	✅
```