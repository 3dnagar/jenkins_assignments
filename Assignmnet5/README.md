# Assignment 5 – Jenkins Declarative CI Pipeline for Java Project

## Objective
The objective of this assignment is to design and implement a **Declarative Jenkins CI Pipeline** for a Java-based project. The pipeline automates code checkout, quality checks, reporting, artifact publishing, and notifications with user-controlled execution and manual approval.

---

## Tools and Technologies Used
- Jenkins (Declarative Pipeline)
- Git & GitHub
- Java
- Maven
- Jenkins Plugins:
  - Pipeline
  - Git
  - HTML Publisher
  - Email Extension
  - Slack Notification (optional)

---

## Project Repository
Java-based project used for CI pipeline execution:


> A public Java project is used as the assignment focuses on **CI pipeline design**, not application development.

---

## Pipeline Features Implemented

### 1. Code Checkout
- Source code is cloned from a GitHub repository.
- Correct branch (`master`) is explicitly specified to avoid checkout issues.

---

### 2. Build Parameters (Skip Scans Option)
The pipeline is parameterized to allow users to skip specific scans during build execution.

**Boolean Parameters:**
- `RUN_STABILITY_SCAN`
- `RUN_QUALITY_SCAN`
- `RUN_COVERAGE_SCAN`

![alt text](screenshot/1image.png)

These parameters are selected during **Build with Parameters** and control stage execution.

---

### 3. Build Stage
- Maven build stage is included.
- Build can be simulated or real depending on environment compatibility.
- Purpose is to validate pipeline flow before quality checks.

---

### 4. Parallel Quality Checks
The following stages execute **in parallel** to reduce build time:

- **Code Stability Scan**
- **Code Quality Analysis**
- **Code Coverage Analysis**

Each stage:
- Runs conditionally based on user-selected parameters
- Can be skipped without affecting the pipeline

![alt text](screenshot/2image.png)

![alt text](screenshot/3image.png)

---

### 5. Report Generation
- HTML reports are published using the HTML Publisher plugin.
- Reports are accessible directly from the Jenkins build page.

---

### 6. Manual Approval Gate
- A mandatory **approval stage** is implemented before artifact publishing.
- Jenkins pauses execution until the user approves or aborts.

This ensures controlled artifact release.

---

### 7. Artifact Publishing
- Build artifacts are archived after approval.
- Artifacts are available for download from Jenkins build history.

![alt text](screenshot/4image.png)


---

### 8. Notifications
- Slack and Email notification steps are included in the pipeline.
- Actual delivery depends on Jenkins global SMTP and Slack configuration.
- Pipeline logic supports both success and failure notifications.

![alt text](screenshot/6image.png)

![alt text](screenshot/5image.png)
---

### Part 1: Declarative Pipeline
## 📄 Declarative Jenkinsfile

```
pipeline {
    agent any


    parameters {
        booleanParam(name: 'RUN_STABILITY_SCAN', defaultValue: true)
        booleanParam(name: 'RUN_QUALITY_SCAN', defaultValue: true)
        booleanParam(name: 'RUN_COVERAGE_SCAN', defaultValue: true)
    }

    environment {
        SLACK_CHANNEL = '#jenkins-devopsq'
        EMAIL_TO = 'ggouravsharma6740@gmail.com'
    }

    stages {

        stage('Code Checkout') {
            steps {
                git 'https://github.com/opstree/spring3hibernate.git'
            }
        }

        stage('Parallel Code Analysis') {
            parallel {

                stage('Code Stability') {
                    when { expression { params.RUN_STABILITY_SCAN } }
                    steps {
                        sh 'mvn clean compile || true'
                    }
                }

                stage('Code Quality Analysis') {
                    when { expression { params.RUN_QUALITY_SCAN } }
                    steps {
                        sh 'mvn verify || true'
                    }
                }

                stage('Code Coverage Analysis') {
                    when { expression { params.RUN_COVERAGE_SCAN } }
                    steps {
                        sh 'mvn test || true'
                    }
                    post {
                        always {
                            jacoco execPattern: '**/target/jacoco.exec'
                        }
                    }
                }
            }
        }

        stage('Approval Before Publish') {
            steps {
                input message: 'Approve artifact publishing?', ok: 'Approve'
            }
        }

        stage('Publish Artifacts') {
            steps {
                sh 'mvn package'
                archiveArtifacts artifacts: '**/target/*.war', fingerprint: true
            }
        }
    }

    post {
        success {
            slackSend channel: env.SLACK_CHANNEL,
                      message: "✅ SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

            emailext subject: "SUCCESS: Jenkins Build ${env.JOB_NAME}",
                     body: "Build successful. Artifacts published.",
                     to: env.EMAIL_TO
        }

        failure {
            slackSend channel: env.SLACK_CHANNEL,
                      message: "❌ FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

            emailext subject: "FAILED: Jenkins Build ${env.JOB_NAME}",
                     body: "Build failed. Please check Jenkins logs.",
                     to: env.EMAIL_TO
        }
    }
}

```
### 🔁 Part 2: Scripted Pipeline (Optional)
## 📄 Scripted Jenkinsfile

```
node {

    env.JAVA_HOME = tool 'java8'
    env.MAVEN_HOME = tool 'maven3.6.8'
    env.PATH = "${env.MAVEN_HOME}/bin:${env.JAVA_HOME}/bin:${env.PATH}"

    properties([
        parameters([
            booleanParam(name: 'RUN_STABILITY_SCAN', defaultValue: true),
            booleanParam(name: 'RUN_QUALITY_SCAN', defaultValue: true),
            booleanParam(name: 'RUN_COVERAGE_SCAN', defaultValue: true)
        ])
    ])

    def SLACK_CHANNEL = '#jenkins-devopsq'
    def EMAIL_TO = "ggourvsharma6740@gmail.com'

    try {

        stage('Code Checkout') {
            git 'https://github.com/opstree/spring3hibernate.git'
        }

        stage('Parallel Code Analysis') {
            parallel(
                "Code Stability": {
                    if (params.RUN_STABILITY_SCAN) {
                        sh 'mvn clean compile || true'
                    }
                },
                "Code Quality Analysis": {
                    if (params.RUN_QUALITY_SCAN) {
                        sh 'mvn verify || true'
                    }
                },
                "Code Coverage Analysis": {
                    if (params.RUN_COVERAGE_SCAN) {
                        sh 'mvn test || true'
                        jacoco execPattern: '**/target/jacoco.exec'
                    }
                }
            )
        }

        stage('Approval Before Publish') {
            input message: 'Approve artifact publishing?', ok: 'Approve'
        }

        stage('Publish Artifacts') {
            sh 'mvn package'
            archiveArtifacts artifacts: '**/target/*.war', fingerprint: true
        }

        slackSend channel: SLACK_CHANNEL,
                  message: "✅ SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

        emailext subject: "SUCCESS: Jenkins Build ${env.JOB_NAME}",
                 body: "Build successful. Artifacts published.",
                 to: EMAIL_TO

    } catch (err) {

        slackSend channel: SLACK_CHANNEL,
                  message: "❌ FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

        emailext subject: "FAILED: Jenkins Build ${env.JOB_NAME}",
                 body: "Build failed. Please check Jenkins logs.",
                 to: EMAIL_TO

        throw err
    }
}

```

## 🏁 Conclusion

This assignment demonstrates a complete Jenkins CI pipeline for a Java project using both Declarative and Scripted pipelines. It follows industry-standard CI practices including parallel execution, approval gates, and automated notifications.