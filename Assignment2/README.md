ASSIGNMENT – 02
USER AUTHENTICATION & AUTHORIZATION IN JENKINS
==============================================


------------------------------------------------------------

ASSIGNMENT OVERVIEW
------------------
This assignment focuses on implementing **User Authentication** and
**User Authorization** in Jenkins for an organization with multiple teams.
The access control is designed based on real-world role separation using
Jenkins authorization strategies.

------------------------------------------------------------

TOPICS COVERED
--------------
- Jenkins User Authentication
- Jenkins User Authorization
- Authorization Strategies overview
- Role-Based Authorization implementation
- Google SSO (Single Sign-On) for Admin user

------------------------------------------------------------

PART 1 – USER AUTHORIZATION
==========================

ORGANIZATION STRUCTURE
----------------------
The organization has three teams:

1. Developer
2. Testing
3. DevOps

------------------------------------------------------------

JENKINS JOB SETUP
----------------
Total Jobs Created: 9

Developer Jobs:
- dev-1
- dev-2
- dev-3

Testing Jobs:
- test-1
- test-2
- test-3

DevOps Jobs:
- devops-1
- devops-2
- devops-3

Each job prints:
- Job Name
- Build Number

------------------------------------------------------------

COMMAND USED IN JOBS
-------------------
echo "Job Name: $JOB_NAME"
echo "Build Number: $BUILD_NUMBER"

------------------------------------------------------------

JOB CREATION SCREENSHOT
----------------------
![Job Creation](screenshots/01_job_creation.png)

------------------------------------------------------------

USERS CREATED
-------------
Developer Users:
- dev-1
- dev-2
- dev-3

Testing Users:
- test-1
- test-2
- test-3

DevOps Users:
- devops-1
- devops-2
- devops-3

Admin User:
- deepak

![Job Creation](screenshots/02_job_creation.png)

------------------------------------------------------------

ROLE REQUIREMENTS
-----------------

DEVELOPER ROLE
--------------
Permissions:
- Can see only dev-* jobs
- Can build jobs
- Can view workspace
- Can configure jobs

Assigned Users:
- dev-1
- dev-2
- dev-3

------------------------------------------------------------

TESTING ROLE
------------
Permissions:
- Can see all test-* jobs
- Can build jobs
- Can view workspace
- Can configure jobs
- Can also view dev-* jobs (read-only)

Assigned Users:
- test-1
- test-2
- test-3

------------------------------------------------------------

DEVOPS ROLE
-----------
Permissions:
- Can see all devops-* jobs
- Can build jobs
- Can view workspace
- Can configure jobs
- Can also view dev-* and test-* jobs

Assigned Users:
- devops-1
- devops-2
- devops-3

------------------------------------------------------------

ADMIN ROLE
----------
Permissions:
- Full access to Jenkins
- Overall Administer permissions

Assigned User:
- deepak

------------------------------------------------------------

AUTHORIZATION STRATEGY SELECTION
--------------------------------
Chosen Strategy:
- Role-Based Strategy

Reason:
- Fine-grained access control
- Regex-based job filtering
- Best suited for team-based access models

------------------------------------------------------------

AUTHORIZATION STRATEGIES OVERVIEW
--------------------------------

1. Legacy Mode
   - Everyone has full access
   - Not secure
   - Not suitable for production

2. Project-Based Authorization
   - Permissions configured per job
   - Hard to manage at scale

3. Matrix-Based Authorization
   - Permissions per user/group
   - No job-level pattern support

4. Role-Based Authorization (SELECTED)
   - Role-based permissions
   - Supports regex patterns
   - Best for enterprise use cases

------------------------------------------------------------

ROLE CONFIGURATION (ROLE-BASED STRATEGY)
---------------------------------------

GLOBAL ROLES
------------
admin:
- Overall → Administer

developer:
- Overall → Read

devops:
- Overall → Read

testing:
- Overall → Read


![Job Creation](screenshots/03_job_creation.png)
------------------------------------------------------------

ITEM ROLES (REGEX BASED)
-----------------------

Developer Jobs:
Pattern: ^dev-.*
Permissions:
- Job: Read, Build, Configure
- Run: Workspace
- View: Read

Testing Jobs:
Pattern: ^test-.*
Permissions:
- Job: Read, Build, Configure
- Run: Workspace
- View: Read

DevOps Jobs:
Pattern: ^devops-.*
Permissions:
- Job: Read, Build, Configure
- Run: Workspace
- View: Read

![Job Creation](screenshots/04_job_creation.png)

------------------------------------------------------------

ROLE ASSIGNMENT SCREENSHOT
--------------------------
![Assign Roles](screenshots/03_assign_roles.png)

![Assign Roles](screenshots/04_assign_roles.png)


------------------------------------------------------------

VERIFICATION – DEVELOPER USER (dev-1)
------------------------------------
Login User:
- dev-1

Verification Points:
- dev-1 can log in successfully
- Only dev-* jobs are visible on dashboard
- dev-1 cannot see test-* or devops-* jobs
- dev-1 can:
  - Build dev jobs
  - View workspace of dev jobs
  - Configure dev jobs
- dev-1 cannot access Manage Jenkins

Verification Screenshot:
![Developer Login Verification](screenshots/03_dev_user_dashboard.png)

------------------------------------------------------------

VERIFICATION – DEVOPS USER (devops-1)
------------------------------------
Login User:
- devops-1

Verification Points:
- devops-1 can log in successfully
- devops-* jobs are fully visible
- dev-* and test-* jobs are visible
- devops-1 can:
  - Build devops jobs
  - View workspace of devops jobs
  - Configure devops jobs
- devops-1 does not have admin access

Verification Screenshot:
![DevOps Login Verification](screenshots/04_devops_user_dashboard.png)

------------------------------------------------------------


PART 2 – GOOGLE SSO (ADMIN USER)
===============================

OBJECTIVE
---------
Enable Google Single Sign-On (SSO) for admin user authentication.

------------------------------------------------------------

GOOGLE OAUTH SETUP
-----------------
- OAuth Client created in Google Cloud Console
- Authorized Redirect URI configured:
  http://172.19.92.137/securityRealm/finishLogin

------------------------------------------------------------

JENKINS CONFIGURATION
---------------------
Security Realm:
- Login with Google

Authorization:
- Role-Based Strategy

Admin Mapping:
- Google email mapped to admin role

------------------------------------------------------------

GOOGLE SSO VERIFICATION
----------------------
- Admin logs in using Google account
- Redirected directly to Jenkins dashboard
- Full admin access available

Screenshot:
![Google SSO Admin Login](screenshots/06_google_sso_admin.png)

![Google SSO Admin Login](screenshots/07_google_sso_admin.png)

------------------------------------------------------------

FINAL OUTPUT
------------
- Users authenticated successfully
- Access restricted based on roles
- Job visibility works as expected
- Workspace access validated
- Google SSO enabled for admin

------------------------------------------------------------

ASSIGNMENT STATUS
-----------------
SUCCESSFULLY COMPLETED
