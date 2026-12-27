---
layout: post
title: "DevSecOps Pipeline for Java, using Kubernetes and ArgoCD"
author: pratyush
categories: [ Tutorial ]
image: assets/images/devsecops-java.png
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

### 2. Jenkins Server

### 3. SonarQube Server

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
8. Stage 8: Trivy Docker Image Scan
9. Stage 9: Docker Push to Docker Hub
10. Stage 10: Trigger Argo CD GitOps
11. Stage 11: DAST – OWASP ZAP Scan
12. Stage 12: Email Pipeline Status

**1. Stage 1: Gitleaks Secrets Scan**\

**2. Stage 2: Build & Unit Tests**\

**3. Stage 3: SAST Sonar Scan**\

**4. Stage 4: Quality Gates**\

**5. Stage 5: Trivy Files Scan**\

**6. Stage 6: Snyk Dependency Scan**\

**7. Stage 7: Docker Build**\

**8. Stage 8: Trivy Docker Image Scan**\

**9. Stage 9: Docker Push to Docker Hub**\

**10. Stage 10: Trigger Argo CD GitOps**\

**11. Stage 11: DAST – OWASP ZAP Scan**\

**12. Stage 12: Email Pipeline Status**

This blog demonstrates how to implement a practical DevSecOps CI/CD pipeline for a Java application using Jenkins and a collection of open-source security tools. DevSecOps is not about adding more security tools to a pipeline. It is about making security an automated, measurable and continuous part of software engineering.