# Jenkins Assignment 1

## Objective

The objective of this assignment is to demonstrate Jenkins automation by performing Git operations, creating parameterized jobs, triggering dependent jobs, publishing files using a web server, and sending Slack and Email notifications on both success and failure.

---

## Environment Details

- Operating System: Ubuntu
- Jenkins: Fresh installation
- Git Repository: Public GitHub repository
- Web Server: Apache
- Notifications: Slack and Email (SMTP)

---

## Part 1 – Git Branch Operations

### Requirement

Create a Jenkins job that performs the following Git operations:

- Create a branch  
- List all branches  
- Merge one branch into another  
- Rebase one branch with another  
- Delete a branch  

If any step fails, Slack and Email notifications should be sent.

---


### Job Description

- Jenkins clones the Git repository into its workspace  
- The job works on the `main` branch  
- Git commands are executed using an Execute Shell build step  
- `set -e` is used so that the job fails immediately if any command fails  
- Slack and Email notifications are triggered based on build status  

---

### Verification

- Jenkins console output shows successful execution of Git commands  
- Slack notification received for job status  
- Email notification received for job status  

Screenshots are included for verification.

---

## Part 2 – Parameterized File Creation and Publishing

![alt text](screenshot/1image.png)

---

### Requirement

#### Job 1
- Accept a string parameter `<NINJA_NAME>`
- Create a file
- Add content in the file as:


#### Job 2
- Publish the file created in Job 1 using a web server
- Trigger automatically only after Job 1 completes successfully

Slack and Email notifications should be sent on both success and failure.

---

## Jenkins Job 1 – File Creation

### Job Name


---

## Notifications Setup

### Slack Notifications

- Slack workspace created
- Incoming Webhook configured
- Jenkins Slack Notification plugin used
- Notifications sent on success and failure

![alt text](screenshot/2image.png)

### Email Notifications

- Gmail SMTP configured
- Jenkins Email Extension plugin used
- Notifications sent on success and failure

![alt text](screenshot/3image.png)
---

## Verification Evidence

The following screenshots are provided in the repository:

- Jenkins job execution output
- Slack notification screenshot
- Email notification screenshot
- Browser output showing published file

![alt text](screenshot/4image.png)
---

## Key Learnings

- Jenkins job creation and configuration  
- Git branch operations using Jenkins  
- Parameterized Jenkins builds  
- Job chaining and dependency management  
- Linux permissions handling  
- Apache web server usage  
- Slack and Email notification integration  

---

## Conclusion

This assignment demonstrates an end-to-end Jenkins automation workflow involving Git operations, parameterized jobs, automated job triggering, file publishing through a web server, and real-time notifications. All requirements were implemented successfully and verified.