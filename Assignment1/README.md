JENKINS ASSIGNMENT 
--------------------------------------------------



ASSIGNMENT OVERVIEW
--------------------------------------------------

This assignment consists of two major parts:

Part 1:
Perform Git operations using a Jenkins Freestyle job with notifications.

Part 2:
Create chained Jenkins jobs where one job generates content and another publishes it using a web server, with automated triggers and notifications.


--------------------------------------------------
PART 1 : GIT OPERATIONS USING JENKINS
--------------------------------------------------

Objective:
Create a Jenkins Freestyle job to perform Git operations with Slack and Email notifications on success and failure.

Operations performed:
- Create a branch
- List all branches
- Merge one branch into another
- Rebase one branch with another
- Delete a branch

--------------------------------------------------
JOB TYPE
--------------------------------------------------

Jenkins Job Type:
Freestyle Job

--------------------------------------------------
GIT CONFIGURATION
--------------------------------------------------

Repository URL:
git@github.com:3dnagar/demo.git

Authentication:
SSH credentials configured in Jenkins

Screenshot:
![Git Configuration](screenshots/01_git_configuration.png)

--------------------------------------------------
BUILD STEPS
--------------------------------------------------

Build Step:
Execute Shell

Operations implemented using shell script:
- git checkout
- git branch
- git merge
- git rebase
- git push
- git delete

Screenshot:
![Build Steps](screenshots/02_git_build_steps.png)

![Build Steps](screenshots/01_git_build_steps.png)

![Build Steps](screenshots/00_git_build_steps.png)

--------------------------------------------------
NOTIFICATIONS
--------------------------------------------------

Slack Notification:
Configured to send notifications on:
- Success
- Failure

Email Notification:
Configured to send notifications on:
- Success
- Failure

Screenshot:
![Slack and Email Notification](screenshots/03_notifications.png)

![Slack and Email Notification](screenshots/02_notifications.png)

--------------------------------------------------
OUTPUT
--------------------------------------------------

Expected Output:
- Git operations executed successfully
- Slack notification received
- Email notification received

--------------------------------------------------
PART 2 : JENKINS JOB CHAINING & FILE PUBLISHING
--------------------------------------------------

Objective:
Create two Jenkins jobs where:
- Job 1 creates a file using input parameter
- Job 2 publishes the file using a web server
- Job 2 triggers automatically after Job 1 success
- Notifications are sent on success and failure

--------------------------------------------------
JOB 1 : NINJA FILE CREATOR
--------------------------------------------------

Job Name:
ninja-file-creator

Job Type:
Freestyle Job

--------------------------------------------------
PARAMETERS
--------------------------------------------------

Parameter Type:
String Parameter

Parameter Name:
NINJA_NAME

Screenshot:
![Parameter Configuration](screenshots/04_parameters.png)

--------------------------------------------------
BUILD STEPS
--------------------------------------------------

Build Step:
Execute Shell

Script Logic:
- Create a file
- Add content:
  "<NINJA_NAME> from DevOps Ninja"

File Name:
ninja.txt

Screenshot:
![File Creation Script](screenshots/05_file_creation.png)

--------------------------------------------------
ARTIFACT CONFIGURATION
--------------------------------------------------

Artifact:
ninja.txt

Purpose:
Pass file securely to downstream job

Screenshot:
![Archive Artifact](screenshots/06_archive_artifact.png)

--------------------------------------------------
OUTPUT
--------------------------------------------------

Expected Output:
- File created successfully
- Artifact archived
- Slack and Email notification sent

--------------------------------------------------
JOB 2 : NINJA FILE PUBLISHER
--------------------------------------------------

Job Name:
ninja-file-publisher

Job Type:
Freestyle Job

--------------------------------------------------
BUILD TRIGGER
--------------------------------------------------

Trigger Type:
Build after other projects are built

Upstream Project:
ninja-file-creator

Trigger Condition:
Trigger only if upstream build is stable

Screenshot:
![Build Trigger](screenshots/07_build_trigger.png)

--------------------------------------------------
ARTIFACT COPY
--------------------------------------------------

Action:
Copy artifacts from another project

Source Project:
ninja-file-creator

Artifact Copied:
ninja.txt

Screenshot:
![Copy Artifact](screenshots/08_copy_artifact.png)

--------------------------------------------------
WEB SERVER CONFIGURATION
--------------------------------------------------

Web Server:
nginx (installed on local Jenkins machine)

Web Root:
 /var/www/html/index.html

Action:
- Replace default nginx page with file content

Screenshot:
![Nginx Configuration](screenshots/09_nginx_config.png)

--------------------------------------------------
OUTPUT
--------------------------------------------------

Expected Output:
- File content published via nginx
- Access via browser using:
  http://localhost
- Displays:
  "<NINJA_NAME> from DevOps Ninja"

Screenshot:
![Final Output](screenshots/10_final_output.png)

--------------------------------------------------
NOTIFICATIONS
--------------------------------------------------

Slack:
Notification sent on:
- Job success
- Job failure

Email:
Notification sent on:
- Job success
- Job failure

Screenshot:
![Final Notifications](screenshots/11_final_notifications.png)

![Final Notifications](screenshots/12_final_notifications.png)

--------------------------------------------------
FINAL RESULT
--------------------------------------------------

- All Jenkins jobs executed successfully
- Job chaining works as expected
- File publishing via web server verified
- Slack and Email notifications verified
- Assignment completed successfully

--------------------------------------------------
END OF REPORT
--------------------------------------------------
