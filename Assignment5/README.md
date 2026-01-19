CI PIPELINE ASSIGNMENT - 5
----------------------

DESCRIPTION
-----------
This assignment implements a Java CI pipeline in Jenkins with:
- Source checkout
- Parallel execution of code scans
- Report archiving
- WAR build and approval gate
- Artifact publishing
- Slack and Email notifications
- Optional skip switches for each scan

REPOSITORY USED
---------------
https://github.com/opstree/spring3hibernate.git

PRE-REQUISITES
--------------
- Jenkins installed
- Maven and JDK configured in Global Tools
- Slack app + bot token added as credential
- SMTP configured for email
- Git plugin enabled

PARAMETERS CONFIGURED
---------------------
SKIP_QUALITY     (Skip Code Quality stage)
SKIP_STABILITY   (Skip Code Stability stage)
SKIP_COVERAGE    (Skip Code Coverage stage)
![Parameters Screenshot](screenshots/01_parameters.png)

JENKINSFILE (DECLARATIVE)
-------------------------
A declarative pipeline was created containing:
- Checkout
- Parallel scans stage
- Archiving
- Build WAR
- Approval gate
- Publish artifact
- Notifications
![Declarative Pipeline](screenshots/02_declarative_pipeline.png)

PARALLEL EXECUTION
------------------
Three parallel branches were defined:
1. Code Stability (test compile + unit tests)
2. Code Quality (Findbugs + Checkstyle)
3. Coverage (Cobertura)
![Parallel Screenshot](screenshots/03_parallel_run.png)



ARCHIVE REPORTS
----------------
JUnit XML and code analysis reports are collected from:
- target/surefire-reports
- target/findbugs
- target/site/cobertura
![Archive Screenshot](screenshots/05_reports_archive.png)

APPROVAL GATE
--------------
Manual input required before publishing:
Approve deployment & artifact publish?
![Approval Screenshot](screenshots/07_approval_gate.png)


NOTIFICATIONS
-------------
SlackSend used for:
- SUCCESS ✔
- FAILED ❌

EmailExt used for:
- Build result summary
- Build URL
![Notification Screenshot](screenshots/09_notifications.png)

SCRIPTED PIPELINE (OPTIONAL REQUIREMENT)
----------------------------------------
A second implementation was created using Scripted syntax


EXECUTION SUMMARY
-----------------
SUCCESS case:
- All stages passed
- Slack + Email success sent

FAILURE case:
- Any scan fail → remaining skip
- Slack + Email failure sent
- Archive skipped after halt

KNOWN LIMITATIONS
-----------------
- Code quality may report warnings but does not break build
- Coverage requires Cobertura plugin
![Warnings Screenshot](screenshots/11_warnings.png)

COMMANDS USED
-------------
Checkout:
git clone https://github.com/opstree/spring3hibernate.git

Compile & Test:
mvn -B clean test

Code Quality:
mvn -B findbugs:findbugs checkstyle:checkstyle -Dfindbugs.failOnError=false -Dcheckstyle.failOnViolation=false

Coverage:
mvn -B cobertura:cobertura

WAR Build:
mvn -B package -DskipTests

Approval:
Manual Input


OUTPUT (EXPECTED)
-----------------
Checkout complete  
Tests executed (or skipped)  
Quality processed (or skipped)  
Coverage report generated (or skipped)  
Reports archived  
WAR built  
Approval requested  
WAR published  
Notifications sent  
![Output Screenshot](screenshots/13_output.png)

CONCLUSION
----------
The assignment successfully implements:
- Declarative pipeline with branching logic
- Optional stage skipping
- Parallel scans
- Artifact management
- Notifications
- Scripted pipeline alternative

END OF FILE
