---
layout: post
title: "DevSecOps Pipeline for Java, using Kubernetes and ArgoCD"
author: pratyush
categories: [ Tutorial ]
image: assets/images/devsecops-java-new.png
description: "Building a DevSecOps pipeline for a Java application using Jenkins"
comments: true
---

Let's discuss a DevSecOps CI/CD pipeline for a Java Orders API using Jenkins. The pipeline integrates code quality checks, unit testing, static application security testing (SAST), dependency auditing, filesystem scanning, container image scanning, GitOps-based deployment and dynamic application security testing (DAST).

Traditionally, security testing was often treated as a separate activity performed towards the end of the software development lifecycle. This could result in vulnerabilities being discovered late, increasing the time and effort required to remediate them. DevSecOps follows a different approach by integrating security throughout the development and deployment process.

One of its important principles is **Shift Left Security**, which means moving security checks closer to the beginning of the development lifecycle.

## Technology Stack
The following tools are used in this implementation.

| #  | Tool / Technology  | Purpose                                     |
| -- | ------------------ | ------------------------------------------- |
| 1  | Java               | Application runtime                         |
| 2  | Maven              | Dependency management                       |
| 3  | GitHub             | Source code repository                      |
| 4  | Jenkins            | CI/CD pipeline orchestration                |
| 5  | JUnit and Mockito  | Unit testing                                |
| 6  | SonarQube Server   | Static code analysis and SAST               |
| 7  | Gitleaks           | Scan leaked secrets in commits              |
| 8  | Trivy              | Filesystem and container image scanning     |
| 9  | Snyk               | Dependency vulnerability assessment         |
| 10 | Docker             | Application containerization                |
| 11 | Docker Hub         | Container image registry                    |
| 12 | Kubernetes Cluster | Running Argo CD and the Java application    |
| 13 | Argo CD            | GitOps-based deployment                     |
| 14 | OWASP ZAP          | Dynamic application security testing (DAST) |
| 15 | Jenkins Email      | Pipeline notifications                      |
{: .custom-table .striped }

## Prerequisites
Before implementing the pipeline, ensure that the following components are available.
1. Infrastructure
2. Jenkins Server
3. SonarQube Server
4. Docker Hub
5. Github Repository for the Java application
6. GitOps Repository for ArgoCD
7. Jenkins Email setup

### 1. Infrastructure
1. Docker
2. Kubernetes Cluster
3. Node.js and npm
4. Git for repository
5. Trivy for Image scanning
6. `yq` for updating Kubernetes manifests
7. Network connectivity between Jenkins, SonarQube, Docker Hub and the Kubernetes application endpoint.

### 2. Jenkins Server
1. Install Jenkins using Brew and follow the process.

```
# install command
brew install jenkins

# extract the initial Admin password
cat ~/.jenkins/secrets/initialAdminPassword
```

![Jenkins Dashboard](/assets/images/jenkins-dashboard.png)

2. Create a Multibranch pipeline
![Jenkins Dashboard](/assets/images/pipeline.png)

3. Create a Public URL for Jenkins to be used as Github Webhook.

Follow the instructions in this article [Ngrok Secure Tunnel](https://pratyush1806.github.io/ngrok-secure-tunnel/)
![Ngrok Tunnel](/assets/images/ngrok-tunnel.png)

4. Install the required Plugins
5. Configure Tools
6. Add Environment Variables

### 3. SonarQube Server
Deploy a SonarQube instance and configure it to accept analysis.
1. Create a Project
    1. Go to Projects -> Add Projects (Manually)
    2. Follow the process and aquire the project key (to be used in Jenkins).
2. Create a User
    1. Go to Administration -> User -> Create User and create a user `jenkins`. 
    2. Select the user and generate a Token (to be used in Jenkins).
    3. Give the `jenkins` user all access (Browse, See Source Code, Administer Issues, Administer Security Hotspots,  Administer, Execute Analysis) to the project created above.
3. Create a Webhook (Go to `Project Settings > Webhooks > Create`) for Quality Gates using the Jenkins Public URL. `https://<jenkins-public-url>/sonarqube-webhook/`.

![Sonar Login](/assets/images/sonar-login.png)

### 4. Docker Hub
Create a Docker Hub repository to store the application images.
![Dockerhub](/assets/images/dockerhub.png)

### 5. Github Repository for the Java application
```
https://github.com/pratyush1806/java-orders-app
```

### 6. GitOps Repository for ArgoCD
```
https://github.com/pratyush1806/java-orders-gitops
```

### 7. Jenkins Email setup
Template for Failure Emails. [Template](/assets/html/templates/failure.html)
![Fixed](/assets/images/failure.png)

Template for Fixed Emails. [Template](/assets/html/templates/fixed.html)
![Failure](/assets/images/fixed.png)

## DevSecOps Pipeline Architecture
1. Stage 1: Gitleaks Secrets Scan
2. Stage 2: Build & Unit Tests
3. Stage 3: SAST Sonar Scan    
4. Stage 4: Quality Gates
5. Stage 5: Trivy Files Scan
6. Stage 6: Snyk Dependency Scan
7. Stage 7: Docker Build
8. Stage 8: Trivy Image Scan
9. Stage 9: Trivy Generate SBOM
10. Stage 10: Docker Push
11. Stage 11: Trigger Argo CD GitOps
12. Stage 12: DAST OWASP ZAP Scan
13. Email Pipeline Status

**1. Stage 1: Gitleaks Secrets Scan**\
Gitleaks CLI inspects the source code and **Git commit history** for hardcoded credentials (such as API keys, passwords, private keys, and cloud tokens). It generates an output report `gitleaks-report.html`.

![Gitleaks](/assets/images/java/gitleaks-report.png)

**2. Stage 2: Build & Unit Tests**\
The project uses the JUnit and Mockito to execute automated tests. The coverage-enabled test execution helps assess how much of the application code is exercised by the tests. The Stage uses the `mvn clean verify` command.

**3. Stage 3: SAST Sonar Scan**\
Static Application Security Testing (SAST) analyses source code without executing the application. The Jenkins pipeline sends the analysis to SonarQube using the configured server connection.

![Sonarqube](/assets/images/java/sonarqube.png)

**4. Stage 4: Quality Gates**\
This stage checks the result of the SonarQube analysis. The pipeline waits for the SonarQube Quality Gate result, with a five-minute timeout. If the Quality Gate fails, Jenkins aborts the pipeline. In this stage Sonar hits the **configured Jenkins Webhook** to post the Quality Gate results as per pre configured rules.

**5. Stage 5: Trivy Files Scan**\
Trivy is an open-source security scanner that can identify vulnerabilities, exposed secrets and misconfigurations. In this stage, Trivy scans the application filesystem before Docker image creation. It generates an output report `trivy-fs-report.html`.

![Trivy FS Report](/assets/images/java/trivy-fs-report.png)

**6. Stage 6: Snyk Dependency Scan**\
Snyk is a developer-focused security platform that identifies vulnerabilities in open-source dependencies and application libraries. In this stage, Snyk scans the application source code and its dependencies to identify known security vulnerabilities before the application is packaged into a Docker image. It generates an output report `snyk-report.html`.

![Trivy Image Report](/assets/images/java/snyk-report.png)

**7. Stage 7: Docker Build**\
Once the application passes the Quality Gate, Jenkins builds the Docker image. The `Dockerfile` defines how the Node.js application is packaged into a container.

**8. Stage 8: Trivy Image Scan**\
Trivy therefore performs a second security assessment against the built Docker image. The scan identifies known vulnerabilities in the container image, including vulnerable operating system packages and application dependencies. It generates an output report `trivy-image-report.html`.

![Trivy Image Report](/assets/images/java/trivy-image-report.png)

**6. Stage 9: Trivy Generate SBOM**\
Trivy generates a Software Bill of Materials (SBOM) for the built Docker image in `CycloneDX`format. It inventories the image's application dependencies and packages, providing a structured record of its software components. The generated SBOM is saved as `sbom.cdx.json` and can be used for software supply chain security, vulnerability tracking, and compliance assessments using [https://cyclonedx.github.io/Sunshine/](https://cyclonedx.github.io/Sunshine/).

**9. Stage 10: Docker Push**\
After the Docker image has been built and scanned, Jenkins pushes it to Docker Hub. The pipeline authenticates using credentials stored in Jenkins rather than embedding credentials in the Jenkinsfile.

**10. Stage 11: Trigger Argo CD GitOps**\
This stage integrates the CI pipeline with GitOps-based continuous deployment. Instead of directly deploying the application from Jenkins, the pipeline updates the Kubernetes deployment manifest using `yq` command in a separate GitOps repository.

The process works as follows:
1. Jenkins clones the GitOps repository.
2. It updates the Docker image reference in k8s/deployment.yaml.
3. The updated manifest is committed and pushed to GitHub.
4. Argo CD detects the repository change.
5. Argo CD synchronizes the Kubernetes cluster with the desired state defined in Git.

**11. Stage 12: DAST OWASP ZAP Scan**\
After triggering the GitOps update, the pipeline executes a Dynamic Application Security Testing (DAST) scan using OWASP ZAP. Unlike SAST, which analyses source code, DAST tests the running application from an external perspective. In this implementation, ZAP uses the application's OpenAPI specification to understand the available API endpoints and perform API security testing. It generates an output report `zap-report.html`.

![ZAP Report](/assets/images/java/zap-report.png)

**12. Email Pipeline Status**
The final stage provides visibility into the pipeline execution result. Jenkins can send notifications to the relevant stakeholders when the pipeline succeeds or fails.

This blog demonstrates how to implement a practical DevSecOps CI/CD pipeline for a Java application using Jenkins and a collection of open-source security tools. DevSecOps is not about adding more security tools to a pipeline. It is about making security an automated, measurable and continuous part of software engineering.