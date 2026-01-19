# Assignment 3 – Jenkins CI Implementation

## Objective

Set up Continuous Integration (CI) checks using Jenkins for multiple repositories.  
Each repository is integrated with Jenkins using Freestyle jobs to perform CI checks, generate reports, and manage build artifacts.

---

## Repositories Used

- **Python**: https://github.com/OT-MICROSERVICES/attendance-api  
- **Go**: https://github.com/OT-MICROSERVICES/employee-api  
- **Java**: https://github.com/opstree/spring3hibernate.git  

---

## Jenkins Jobs Created

Three separate Jenkins Freestyle jobs were created:

1. attendance-api-ci  
2. employee-api-ci  
3. spring3hibernate-ci
 

![alt text](image.png)

Each job performs source code checkout, CI checks, and artifact storage.

---

## attendance-api-ci

**Repository**: attendance-api  

### CI Checks
- Unit test execution using Pytest (non-blocking)
- Security scanning using Bandit

### Notes
Some unit tests depend on external services and missing dependencies.  
Tests are executed to demonstrate CI validation, while allowing the job to complete successfully but unsrable. 

### Artifacts
- `bandit.html`
- `flak8-report.txt/` 
- 'safty.txt/'

![alt text](screenshot/2image.png)
---

## employee-api-ci

**Repository**: employee-api  

### CI Checks
- Dependency validation
- Unit testing using `go test`
- Code coverage generation

### Artifacts
- `coverage.out`
- `coverage.html`

![alt text](screenshot/3image.png)

---

## 

**Repository**: spring3hibernate  

### CI Checks
- Maven build
- Unit testing
- Code coverage using JaCoCo

### Environment
- Java 8 configured for the job
- Jenkins running on Java 17

### Artifacts
- `target/site/jacoco/`
- `target/*.jar`

![alt text](screenshot/4image.png)

---

## Artifact Management

All generated reports and build outputs are archived using Jenkins post-build actions and are accessible from the Jenkins build page.

---

## Result

- All repositories successfully integrated with Jenkins
- CI checks executed for each project
- Reports generated and archived
- Jobs configured without automatic triggers

---
