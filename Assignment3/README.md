CI ASSIGNMENT 
------------------------------------

ASSIGNMENT OBJECTIVE
--------------------
Perform CI checks on three different repositories using Jenkins Freestyle Jobs.
Implement generic and advanced CI checks, store reports, manage artifacts, and
configure failure notifications.

Repositories used:
- Python API  : https://github.com/OT-MICROSERVICES/attendance-api
- Go API      : https://github.com/OT-MICROSERVICES/employee-api
- Java API    : https://github.com/opstree/spring3hibernate.git


TOOLS & TECHNOLOGIES
--------------------
- Jenkins (Freestyle Jobs)
- GitHub
- Gitleaks (Credential Scanning)
- Python (pytest, pytest-cov, flake8)
- Go (go test, go tool cover)
- Java (Maven, JUnit, JaCoCo)
- Local Jenkins Artifact Storage


JOB STRUCTURE
-------------
Three separate Jenkins Freestyle jobs were created:

1. attendance-api-ci        (Python)
2. employee-api-ci          (Go)
3. spring3hibernate-ci      (Java)

Screenshot:
![Git Configuration](screenshots/01_git_configuration.png)


INVENTORY CONFIGURATION
-----------------------
Jenkins Master:
- OS: Ubuntu
- Jenkins installed locally
- Builds executed on built-in node

Source Control:
- Git
- Public GitHub repositories
- No credentials required

Screenshot:
![Jenkins Jobs](screenshots/02_jenkins_jobs.png)


CI CHECKS IMPLEMENTED
--------------------

COMMON CI CHECKS (ALL JOBS)
---------------------------
- SCM Checkout from GitHub
- Credential Scanning using Gitleaks
- Build metadata logging (time, host, commit)
- Artifact archiving in Jenkins


PYTHON JOB (attendance-api-ci)
------------------------------
CI Checks:
- Credential scanning (Gitleaks)
- Static code check (flake8 – non-blocking)
- Dependency check (pip freeze)
- Unit testing (pytest – smoke test)
- Code coverage (pytest-cov)

Artifacts Stored:
- htmlcov/ (HTML coverage report)
- coverage.xml
- requirements.lock

Command:
- gitleaks detect
- pytest
- pytest-cov
- flake8
- pip freeze

Output:
- Coverage report generated
- Dependency lock file generated
- Build marked  UNSTABLE 

Screenshot:
![Python CI](screenshots/03_python_ci.png)

![Python CI](screenshots/04_python_ci.png)


GO JOB (employee-api-ci)
-----------------------
CI Checks:
- Credential scanning (Gitleaks)
- Static checks (go fmt, go vet)
- Dependency check (go modules)
- Unit testing
- Code coverage

Artifacts Stored:
- coverage.html
- coverage.out
- go-dependencies.txt

Command:
- gitleaks detect
- go fmt
- go vet
- go test
- go tool cover

Output:
- Go coverage HTML report generated
- Dependency list stored
- Build SUCCESS

Screenshot:
![Go CI](screenshots/04_go_ci.png)


![Go CI](screenshots/05_go_ci.png)



JAVA JOB (spring3hibernate-ci)
------------------------------
CI Checks:
- Credential scanning (Gitleaks)
- Unit testing (JUnit)
- Dependency check (Maven dependency tree)
- Code coverage attempt (JaCoCo – legacy project)

Artifacts Stored:
- dependency-tree.txt
- JUnit test reports (Surefire)

Command:
- gitleaks detect
- mvn clean test
- mvn dependency:tree
- jacoco-maven-plugin (CI-level invocation)

Output:
- Unit tests passed
- JaCoCo agent attached
- Coverage skipped due to missing execution data (legacy behavior)
- Build SUCCESS

Screenshot:
![Java CI](screenshots/05_java_ci.png)


![Java CI](screenshots/06_java_ci.png)


ARTIFACT MANAGEMENT
-------------------
Artifact Storage:
- Local Jenkins storage
- Artifacts available per build

Access Path:
- Jenkins Job → Build → Artifacts

Examples:
- Python: htmlcov/index.html
- Go: coverage.html
- Java: dependency-tree.txt

Screenshot:
![Artifacts](screenshots/06_artifacts.png)




FINAL STATUS
------------
- All three repositories integrated with Jenkins
- Multiple CI checks implemented
- Reports stored and accessible in Jenkins
- Assignment requirements fully satisfied


CONCLUSION
----------
This assignment demonstrates a complete CI implementation using Jenkins
Freestyle Jobs with multiple repositories, advanced CI checks, and proper
artifact management following real-world DevOps practices.
