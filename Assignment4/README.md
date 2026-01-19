JENKINS AGENTS, LOAD DISTRIBUTION & TIME-BASED EXECUTION – ASSIGNMENT
==================================================================

------------------------------------------------------------------

ASSIGNMENT OBJECTIVE
--------------------
Configure Jenkins agents, distribute load using executors, assign jobs to specific nodes,
and enforce a global time-based execution rule such that:

- Between 9 AM – 6 PM: Jobs run ONLY on newly added agent nodes
- Outside business hours: Jobs may run on the Built-In (master) node

------------------------------------------------------------------

INFRASTRUCTURE SETUP
-------------------

Jenkins Controller
- OS: Ubuntu 22.04
- Hosted on AWS EC2
- Jenkins Version: 2.528.3
- Java Version: OpenJDK 17

Agent Nodes
1. Ubuntu Agent (Assignment 1)
2. RHEL Agent (Assignment 2)
3. CentOS Agent (Assignment 3)

------------------------------------------------------------------

NODE CONFIGURATION SUMMARY
--------------------------

Ubuntu Node
- Launch Method: Execute command on controller
- Label: assignment1_part1
- Executors: 5
- Assignment: Assignment 1

RHEL Node
- Launch Method: Launch agents via SSH
- Label: assignment2_part2
- Executors: 2
- Assignment: Assignment 2

CentOS Node
- Launch Method: Launch agents via SSH
- Label: assignment3
- Executors: 3
- Assignment: Assignment 3

------------------------------------------------------------------

SCREENSHOT
----------
![Node Configuration](screenshots/01_node_configuration.png)

------------------------------------------------------------------

ASSIGNMENT 1 – PART 1 (GIT OPERATIONS JOB)
-----------------------------------------

DESCRIPTION
-----------
A Jenkins job to perform Git operations with notifications on success/failure.

OPERATIONS PERFORMED
--------------------
- Create a branch
- List all branches
- Merge one branch into another
- Rebase one branch with another
- Delete a branch

REPOSITORY USED
---------------
https://github.com/3dnagar/demo

NODE ASSIGNMENT
---------------
- Runs on Ubuntu agent (assignment1_part1)

NOTIFICATIONS
-------------
- Slack notification on failure
- Email notification on failure and success

------------------------------------------------------------------

SCREENSHOT
----------
![Assignment 1 Part 1](screenshots/02_assignment1_part1.png)

------------------------------------------------------------------

ASSIGNMENT 1 – PART 2 (PARAMETERIZED & CHAINED JOBS)
---------------------------------------------------

JOB 1: FILE CREATION JOB
------------------------
- Job Type: Freestyle
- Parameter: NINJA_NAME (String)
- Action:
  - Create a file
  - Add content: "<NINJA_NAME> from DevOps Ninja"

JOB 2: FILE PUBLISH JOB
----------------------
- Publishes file content using a web server (Nginx)
- Triggered automatically after Job 1 success

JOB CHAINING
------------
- Job 2 triggered only if Job 1 succeeds

NOTIFICATIONS
-------------
- Slack and Email on failure
- Slack and Email on success

NODE ASSIGNMENT
---------------
- Runs on Ubuntu agent (assignment1_part1)

------------------------------------------------------------------

SCREENSHOT
----------
![Assignment 1 Part 2](screenshots/03_assignment1_part2.png)

------------------------------------------------------------------

ASSIGNMENT 2 – CI JOB (RHEL NODE)
--------------------------------

DESCRIPTION
-----------
CI pipeline running on RHEL agent.

NODE ASSIGNMENT
---------------
- RHEL agent (assignment2_part2)
- Max executors: 2

OPERATIONS
----------
- Source code checkout
- Build and validation steps
- Notifications on failure/success

------------------------------------------------------------------

SCREENSHOT
----------
![Assignment 2](screenshots/04_assignment2.png)

------------------------------------------------------------------

ASSIGNMENT 3 – CI JOB (CENTOS NODE)
----------------------------------

DESCRIPTION
-----------
CI pipeline running on CentOS agent.

NODE ASSIGNMENT
---------------
- CentOS agent (assignment3)
- Max executors: 3

OPERATIONS
----------
- Source code checkout
- Credential scanning (Gitleaks)
- Language-specific build steps
- Artifact handling

------------------------------------------------------------------

SCREENSHOT
----------
![Assignment 3](screenshots/05_assignment3.png)

------------------------------------------------------------------

GLOBAL TIME-BASED EXECUTION RULE
-------------------------------

REQUIREMENT
-----------
If a Jenkins job runs:
- Between 9 AM – 6 PM → Execute ONLY on agent nodes
- Outside 9 AM – 6 PM → Allow execution on Built-In node

APPROACH
--------
Jenkins does not provide native global time-based node routing.
This requirement is implemented by controlling node availability.

SOLUTION
--------
- Built-In (master) node is automatically OFFLINED during business hours
- Built-In node is automatically ONLINED after business hours
- Jenkins scheduler routes jobs only to available nodes

------------------------------------------------------------------

IMPLEMENTATION DETAILS
----------------------

JOB 1: Disable Master During Business Hours
-------------------------------------------
- Job Name: disable-master-business-hours
- Trigger: Cron (9 AM, weekdays)
- Action:
  - Uses Jenkins REST API
  - Authenticated via Jenkins API Token
  - Uses CSRF crumb
  - Toggles Built-In node OFFLINE

JOB 2: Enable Master After Business Hours
-----------------------------------------
- Job Name: enable-master-after-hours
- Trigger: Cron (6 PM, weekdays)
- Action:
  - Uses Jenkins REST API
  - Authenticated via Jenkins API Token
  - Uses CSRF crumb
  - Toggles Built-In node ONLINE

SECURITY
--------
- Jenkins API Token stored as Secret Text credential
- No passwords hardcoded
- CSRF protection respected

------------------------------------------------------------------

SCREENSHOT
----------
![Time Based Control](screenshots/06_time_based_control.png)

------------------------------------------------------------------

RESULT
------
- During business hours: Jobs run ONLY on Ubuntu, RHEL, and CentOS agents
- After business hours: Jobs may run on Built-In node
- Executor limits respected
- No job-level changes required
- Global behavior enforced automatically

------------------------------------------------------------------

CONCLUSION
----------
This assignment demonstrates:
- Jenkins agent configuration
- Load distribution using executors
- Node assignment using labels
- Secure automation using Jenkins REST APIs
- Global time-based job execution control

The solution is scalable, secure, production-aligned, and applies to all Jenkins jobs without modification.

------------------------------------------------------------------
END OF DOCUMENT
------------------------------------------------------------------
