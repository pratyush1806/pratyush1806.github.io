---
layout: post
title: "DevSecOps Pipeline for Node.js, using Kubernetes and ArgoCD"
author: pratyush
categories: [ Tutorial ]
image: assets/images/devsecops-nodejs.png
description: "Building a DevSecOps pipeline for a Node.js application using Jenkins"
comments: true
---

Let's discuss a DevSecOps CI/CD pipeline for a Node.js Orders API using Jenkins. The pipeline integrates code quality checks, unit testing, static application security testing (SAST), dependency auditing, filesystem scanning, container image scanning, GitOps-based deployment and dynamic application security testing (DAST).

Traditionally, security testing was often treated as a separate activity performed towards the end of the software development lifecycle. This could result in vulnerabilities being discovered late, increasing the time and effort required to remediate them. DevSecOps follows a different approach by integrating security throughout the development and deployment process.

One of its important principles is **Shift Left Security**, which means moving security checks closer to the beginning of the development lifecycle.

## Technology Stack
The following tools are used in this implementation.

| #  | Tool / Technology  | Purpose                                     |
| -- | ------------------ | ------------------------------------------- |
| 1  | Node.js            | Application runtime                         |
| 2  | `npm`              | Dependency management                       |
| 3  | GitHub             | Source code repository                      |
| 4  | Jenkins            | CI/CD pipeline orchestration                |
| 5  | ESLint             | Code quality and linting                    |
| 6  | Node.js Test       | Unit testing                                |
| 7  | SonarQube Server   | Static code analysis and SAST               |
| 8  | Gitleaks           | Scan leaked secrets in commits              |
| 9  | Trivy              | Filesystem and container image scanning     |
| 10 | Docker             | Application containerization                |
| 11 | Docker Hub         | Container image registry                    |
| 12 | Kubernetes Cluster | Running Argo CD and the Node.js application |
| 13 | `yq`               | For updating Kubernetes manifests           |
| 14 | Argo CD            | GitOps-based deployment                     |
| 15 | OWASP ZAP          | Dynamic application security testing (DAST) |
| 16 | Jenkins Email      | Pipeline notifications                      |
{: .custom-table .striped }

## Prerequisites
Before implementing the pipeline, ensure that the following components are available.
1. Infrastructure
2. Jenkins Server
3. SonarQube Server
4. Docker Hub
5. Github Repository for the Node.js application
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

### 5. Github Repository for the Node.js application
```
https://github.com/pratyush1806/nodejs-orders-app
```

### 6. GitOps Repository for ArgoCD
```
https://github.com/pratyush1806/nodejs-orders-gitops
```

### 7. Jenkins Email setup
Template for Failure Emails. [Template](/assets/html/templates/failure.html)
![Fixed](/assets/images/failure.png)

Template for Fixed Emails. [Template](/assets/html/templates/fixed.html)
![Failure](/assets/images/fixed.png)

## DevSecOps Pipeline Architecture
1. Stage 1: NPM Install
2. Stage 2: Tests and Security Audits (Parallel)
    1. ESLint - Code Quality
    2. Unit Tests - Application Testing
    3. SonarQube – SAST
    4. Trivy – Filesystem Scan
	5. Gitleaks Secrets Scan
    6. npm Audit – Dependency Security
3. Stage 3: Quality Gates
4. Stage 4: Docker Build
5. Stage 5: Trivy Image Scan
6. Stage 6: Trivy Generate SBOM
7. Stage 7: Docker Push to Docker Hub
8. Stage 8: Trigger Argo CD GitOps
9. Stage 9: DAST – OWASP ZAP Scan
10. Stage 10: Email Pipeline Status

A [Jenkinsfile](/assets/html/templates/node/Jenkinsfile) is a plain text file that defines an entire CI/CD (Continuous Integration / Continuous Delivery) pipeline as code for Jenkins.

![Jenkins Stage](/assets/images/jenkins-stage.png)

**1. Stage 1: NPM Install**\
Jenkins initializes the required environment, reads the application version from package.json, identifies the Git commit and installs the Node.js dependencies.

**2. Stage 2: Tests and Security Audits**\
Instead of executing every test and security scan sequentially, **Jenkins runs five independent activities in parallel**. This reduces the overall pipeline execution time while providing multiple layers of security and quality validation.

![Parallel Stages](/assets/images/parallel-stages.png)

**2.1. ESLint - Code Quality**\
ESLint performs static code analysis to identify coding errors, problematic patterns and inconsistencies.

**2.2. Unit Tests - Application Testing**\
The project uses the native Node.js test runner to execute automated tests. The coverage-enabled test execution helps assess how much of the application code is exercised by the tests. The Stage uses the `npm run test:coverage` command.

**2.3. SonarQube – SAST**\
Static Application Security Testing (SAST) analyses source code without executing the application. The Jenkins pipeline sends the analysis to SonarQube using the configured server connection.

![Sonarqube](/assets/images/sonarqube.png)

**2.4. Trivy – Filesystem Scan**\
Trivy is an open-source security scanner that can identify vulnerabilities, exposed secrets and misconfigurations. In this stage, Trivy scans the application filesystem before Docker image creation. It generates an output report `trivy-fs-report.html`.

![Trivy FS Report](/assets/images/trivy-fs-report.png)

**2.5. Gitleaks Secrets Scan**\
Gitleaks CLI inspects the source code and **Git commit history** for hardcoded credentials (such as API keys, passwords, private keys, and cloud tokens). It generates an output report `gitleaks-report.html`.

![Gitleaks](/assets/images/gitleaks-report.png)

**2.6. npm Audit – Dependency Security**\
Node.js applications frequently depend on third-party npm packages. A vulnerable dependency can introduce security risks even when the application code itself is secure. `npm audit` checks the dependency tree against known security advisories.

**3. Stage 3: Quality Gates**\
This stage checks the result of the SonarQube analysis. The pipeline waits for the SonarQube Quality Gate result, with a five-minute timeout. If the Quality Gate fails, Jenkins aborts the pipeline. In this stage Sonar hits the **configured Jenkins Webhook** to post the Quality Gate results as per pre configured rules.

**4. Stage 4: Docker Build**\
Once the application passes the Quality Gate, Jenkins builds the Docker image. The `Dockerfile` defines how the Node.js application is packaged into a container.

**5. Stage 5: Trivy Image Scan**\
Trivy therefore performs a second security assessment against the built Docker image. The scan identifies known vulnerabilities in the container image, including vulnerable operating system packages and application dependencies. It generates an output report `trivy-image-report.html`.

![Trivy Image Report](/assets/images/trivy-image-report.png)

**6. Stage 6: Trivy Generate SBOM**\
Trivy generates a Software Bill of Materials (SBOM) for the built Docker image in `CycloneDX`format. It inventories the image's application dependencies and packages, providing a structured record of its software components. The generated SBOM is saved as `sbom.cdx.json` and can be used for software supply chain security, vulnerability tracking, and compliance assessments using [https://cyclonedx.github.io/Sunshine/](https://cyclonedx.github.io/Sunshine/).

**7. Stage 7: Docker Push to Docker Hub**\
After the Docker image has been built and scanned, Jenkins pushes it to Docker Hub. The pipeline authenticates using credentials stored in Jenkins rather than embedding credentials in the Jenkinsfile.

**8. Stage 8: Trigger Argo CD GitOps**\
This stage integrates the CI pipeline with GitOps-based continuous deployment. Instead of directly deploying the application from Jenkins, the pipeline updates the Kubernetes deployment manifest using `yq` command in a separate GitOps repository.

The process works as follows:
1. Jenkins clones the GitOps repository.
2. It updates the Docker image reference in k8s/deployment.yaml.
3. The updated manifest is committed and pushed to GitHub.
4. Argo CD detects the repository change.
5. Argo CD synchronizes the Kubernetes cluster with the desired state defined in Git.

**9. Stage 9: DAST – OWASP ZAP Scan**\
After triggering the GitOps update, the pipeline executes a Dynamic Application Security Testing (DAST) scan using OWASP ZAP. Unlike SAST, which analyses source code, DAST tests the running application from an external perspective. In this implementation, ZAP uses the application's OpenAPI specification to understand the available API endpoints and perform API security testing. It generates an output report `zap-report.html`.

![ZAP Report](/assets/images/zap-report.png)

**10. Stage 10: Email Pipeline Status**\
The final stage provides visibility into the pipeline execution result. Jenkins can send notifications to the relevant stakeholders when the pipeline succeeds or fails.

This blog demonstrates how to implement a practical DevSecOps CI/CD pipeline for a Node.js application using Jenkins and a collection of open-source security tools. DevSecOps is not about adding more security tools to a pipeline. It is about making security an automated, measurable and continuous part of software engineering.