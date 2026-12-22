---
layout: post
title: "Jenkins DevSecOps Pipeline for Node.js using Gitleaks, Trivy, OWASP ZAP, Sonarqube, ArgoCD and Docker"
author: pratyush
categories: [ Tutorial ]
image: assets/images/devsecops.png
description: "Building a DevSecOps pipeline for a Node.js application using Jenkins"
comments: true
---

Let's discuss a DevSecOps CI/CD pipeline for a Node.js Orders API using Jenkins. The pipeline integrates code quality checks, unit testing, static application security testing (SAST), dependency auditing, filesystem scanning, container image scanning, GitOps-based deployment and dynamic application security testing (DAST).

Traditionally, security testing was often treated as a separate activity performed towards the end of the software development lifecycle. This could result in vulnerabilities being discovered late, increasing the time and effort required to remediate them. DevSecOps follows a different approach by integrating security throughout the development and deployment process.

One of its important principles is **Shift Left Security**, which means moving security checks closer to the beginning of the development lifecycle.

### Technology Stack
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
| 10 | `npm` Audit        | Dependency vulnerability assessment         |
| 11 | Docker             | Application containerization                |
| 12 | Docker Hub         | Container image registry                    |
| 13 | Kubernetes Cluster | Running Argo CD and the Node.js application |
| 14 | Argo CD            | GitOps-based deployment                     |
| 15 | OWASP ZAP          | Dynamic application security testing (DAST) |
| 16 | Jenkins Email      | Pipeline notifications                      |
{: .custom-table .striped }

### 1. Prerequisites
Before implementing the pipeline, ensure that the following components are available.
1. Infrastructure
2. Jenkins Server
3. SonarQube Server
4. Docker Hub
5. Github Repository for the Node.js application
6. GitOps Repository for ArgoCD
7. Jenkins Email setup

### 2. DevSecOps Pipeline Architecture
1. Stage 1: NPM Install
2. Stage 2: Tests and Security Audits (Parallel)
    1. ESLint - Code Quality
    2. Unit Tests - Application Testing
    3. SonarQube – SAST
    4. Trivy – Filesystem Scan
    5. npm Audit – Dependency Security
3. Quality Gates
4. Docker Build
5. Trivy Docker Image Scan
6. Docker Push to Docker Hub
7. Trigger Argo CD GitOps
8. DAST – OWASP ZAP Scan
9. Email Pipeline Status

This blog demonstrates how to implement a practical DevSecOps CI/CD pipeline for a Node.js application using Jenkins and a collection of open-source security tools. DevSecOps is not about adding more security tools to a pipeline. It is about making security an automated, measurable and continuous part of software engineering.