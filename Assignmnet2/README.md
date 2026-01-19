# Jenkins Assignment – 02

## Main Focus

* User Authentication
* User Authorization
* Role-Based Access Control (RBAC)
* Google SSO Integration

---

## Assignment Objective

The objective of this assignment is to implement **secure user authentication and fine-grained authorization** in Jenkins for an organization with multiple teams. The setup demonstrates how different users can have controlled access to Jenkins jobs based on their roles, following industry best practices.

---

## Team Structure

The organization consists of **three teams**:

* **Developer**
* **Testing**
* **DevOps**

Additionally, there is one **Administrator** with full access.

---

## Part 1 – Jenkins Jobs, Users & Authorization

### 1. Jenkins Jobs

A total of **9 dummy Jenkins jobs** were created. Each job prints its **job name** and **build number**.

**Build Step Used (Execute Shell):**

```bash
echo "Job Name: $JOB_NAME"
echo "Build Number: $BUILD_NUMBER"
```

#### Developer Jobs

* `dev-1`
* `dev-2`
* `dev-3`

#### Testing Jobs

* `test-1`
* `test-2`
* `test-3`

#### DevOps Jobs

* `devops-1`
* `devops-2`
* `devops-3`

---

### 2. Jenkins Views

To logically separate jobs for each team, the following views were created:

| View Name | Job Pattern |
| --------- | ----------- |
| Developer | `dev-*`     |
| Testing   | `test-*`    |
| DevOps    | `devops-*`  |

Views improve usability, while **authorization controls actual access**.

---

### 3. Users Created

Users were created using **Jenkins’ own user database**.

#### Developer Users

* `developer-1`
* `developer-2`

#### Testing Users

* `testing-1`
* `testing-2`

#### DevOps Users

* `devops-1`
* `devops-2`

#### Administrator

* `admin-project`

---

## 4. Authorization Strategy Analysis

The following Jenkins authorization strategies were reviewed:

### Legacy Mode

* Provides almost full access to all users
* Not secure or suitable

### Project-Based Authorization

* Permissions managed per job
*  Difficult to scale

### Matrix-Based Authorization

* Permissions assigned per user globally
* Works but becomes complex

### Role-Based Authorization (Selected)
 
* Supports role-based access control
* Permissions mapped to job patterns
* ✔ Scalable, clean, and enterprise-ready

**Chosen Strategy:** - **Role-Based Authorization Strategy**

---

## 5. Role-Based Authorization Implementation

### Global Roles

| Role          | Permission   |
| --------------| ------------ |
| admin-project | Administer   |
| developer     | Overall Read |
| testing       | Overall Read |
| devops        | Overall Read |

---

### Item Roles (Job-Level)

#### Developer Role

* Role Name: `developer-role`
* Pattern: `dev-.*`
* Permissions:

  * Read
  * Build
  * Configure
  * Workspace

#### Testing Roles

* Role Name: `testing-role`

* Pattern: `test-.*`

* Permissions:

  * Read
  * Build
  * Configure
  * Workspace

* Read-only Role:

  * Role Name: `dev-read`
  * Pattern: `dev-.*`
  * Permission: Read

#### DevOps Roles

* Role Name: `devops-role`

* Pattern: `devops-.*`

* Permissions:

  * Read
  * Build
  * Configure
  * Workspace

* Read-only Roles:

  * `dev-.*` → Read
  * `test-.*` → Read

---

### 6. Role Assignment Summary

| User Type | Dev Jobs | Test Jobs | DevOps Jobs |
| --------- | -------- | --------- | ----------- |
| Developer | Full     | ❌        | ❌          |
| Testing   | Read     | Full      | ❌          |
| DevOps    | Read     | Read      | Full        |
| Admin     | Full     | Full      | Full        |

---

## Part 2 – Google SSO for Admin User

### Objective

Enable **Google Single Sign-On (SSO)** for the admin user to enhance security and simplify authentication.

---

### Implementation Summary

1. Created a project in **Google Cloud Console**
2. Configured **OAuth Consent Screen**
3. Generated **OAuth Client ID & Client Secret**
4. Configured Jenkins Authentication as **Google OAuth 2.0**
5. Restricted admin access using **Role-Based Authorization**

**Redirect URI used:**

```
http://localhost:8080/user/<email-id>.com/
```

---

## Security & Best Practices

* Role-Based Authorization ensures least-privilege access
* Job visibility controlled via job patterns
* Google OAuth avoids local password storage
* Admin access tied to verified Google identity

---

## Screenshots (Final Output)

Below screenshots demonstrate the successful implementation of authentication, authorization, and SSO as required in the assignment.

### 1. Jenkins Dashboard (All Jobs – Admin-Project View)

![alt text](image.png)
![alt text](image-1.png)
![alt text](screenshot/3image.png)

### 2. Developer View & Permissions

* Developer view showing only `dev-*` jobs
* Successful build of a dev job
* Workspace access

![alt text](screenshot/1image.png)

### 3. Testing View & Permissions

* Testing view showing `test-*` jobs
* Read-only visibility of `dev-*` jobs

![alt text](image.png)

### 4. DevOps View & Permissions

* DevOps view showing `devops-*` jobs
* Read-only visibility of `dev-*` and `test-*` jobs

![alt text](screenshot/2image.png)

### 5. Role-Based Authorization Configuration

* Global Roles configuration
* Item Roles configuration
* Role assignment to users

![alt text](screenshot/4image.png)
![alt text](5image.png)
![alt text](screenshot/6image.png)
![alt text](image-2.png)

### 6. Google SSO Configuration

* Google OAuth Client configuration
* Jenkins Security configuration (Google OAuth enabled)
* Successful Google login for admin user

![alt text](screenshot/7image.png)

![alt text](image-3.png)

![alt text](screenshot/9image.png)

---

## Final Outcome

* ✔ 9 Jenkins jobs created and organized
* ✔ Team-based access implemented
* ✔ Role-Based Authorization applied
* ✔ Admin has full control
* ✔ Google SSO enabled for admin user

---

## Conclusion

This assignment demonstrates a real-world Jenkins security setup using **RBAC and SSO**, aligning with enterprise DevOps practices. The configuration is scalable, secure, and easy to manage.

---

**Submitted By:** Mukesh Kharb Batch-33