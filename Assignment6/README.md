ASSIGNMENT: AUTOMATING CILIUM CLUSTER DEPLOYMENT USING ANSIBLE AND JENKINS
----------------------------------------------------------------------------

INTRODUCTION
------------
This assignment automated deployment of a Kubernetes cluster with Cilium on AWS EC2
using Ansible, triggered fully through a Jenkins shared library pipeline.

REQUIREMENTS
------------
- Ubuntu 24.04 Control Node
- AWS Access Key + Secret Key
- Python virtual environment with boto3 installed
- Jenkins + Plugins:
  * Git
  * Pipeline
  * Shared Library
  * Credentials Binding
  * Slack
- SSH private key for EC2 access stored in Jenkins
- Slack workspace + bot token created

STEP 1: SETUP JENKINS SHARED LIBRARY
------------------------------------
Created a shared library repository:
jenkins-shared-library-ansible

Contains:
- vars/runAnsibleDeploy.groovy
- config.yml

Screenshot:
![Output Screenshot](screenshots/01_shared_library.png)

STEP 2: CONFIGURE ANSIBLE PROJECT REPO
--------------------------------------
Configured GitHub repo containing playbooks:
ansible-cilium-cluster

Contains:
- inventory/aws_ec2.yml
- setup-cluster.yml
- roles/

Screenshot:
![Output Screenshot](screenshots/02_ansible_repo.png)

STEP 3: CONFIGURE ANSIBLE ON CONTROL NODE
-----------------------------------------
Installed required collections & set ansible.cfg.

Screenshot:
![Output Screenshot](screenshots/03_ansible_setup.png)

STEP 4: ADD SSH KEY TO JENKINS CREDENTIALS
------------------------------------------
Stored private key as `aws-ssh-key`.

Screenshot:
![Output Screenshot](screenshots/04_credentials_ssh.png)

STEP 5: ADD AWS ACCESS TO JENKINS
---------------------------------
Added access key + secret as credentials or configured using aws configure for jenkins user.

Screenshot:
![Output Screenshot](screenshots/05_credentials_aws.png)

STEP 6: CONFIGURE SLACK NOTIFICATION
------------------------------------
Stored Slack bot token and configured workspace + channel name.

Screenshot:
![Output Screenshot](screenshots/06_slack_setup.png)

STEP 7: CREATE PIPELINE JOB 
----------------------------------------------
Pipeline uses shared library:

Pipeline automatically:
- Loads shared library
- Clones ansible repo dynamically
- Runs playbook
- Sends Slack alert

Screenshot:
![Output Screenshot](screenshots/07_pipeline_config.png)

STEP 8: PIPELINE APPROVAL STAGE
-------------------------------
Manual input used before deployment.

Screenshot:
![Output Screenshot](screenshots/08_user_approval.png)

STEP 9: AUTOMATED PLAYBOOK EXECUTION
------------------------------------
No manual Ansible run required.

Shared library executed:
ansible-playbook setup-cluster.yml \
   -i inventory/aws_ec2.yml \
   -e ENV=prod \
   --private-key $SSH_KEY

Screenshot:
![Output Screenshot](screenshots/09_playbook_run.png)

STEP 10: VERIFY CILIUM DEPLOYMENT
---------------------------------
Checked:
- kubectl get pods -A
- cilium status
- hubble enable

Screenshot:
![Output Screenshot](screenshots/10_cilium_status.png)

STEP 11: SLACK NOTIFICATION RECEIVED
------------------------------------
Slack channel build-status received:
- SUCCESS
- FAILURE
- Job URLs

Screenshot:
![Output Screenshot](screenshots/11_slack_notification.png)



CONCLUSION
----------
A fully automated CI/CD workflow was implemented:
- No manual repo cloning
- Jenkins loads shared library dynamically
- Ansible discovers AWS EC2 using dynamic inventory
- Cilium deployed and verified
- Slack alerts integrated end-to-end

This completes the assignment successfully.
