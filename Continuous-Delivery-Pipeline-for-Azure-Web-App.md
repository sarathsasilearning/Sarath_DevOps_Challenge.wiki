This document outlines the design and implementation of a Continuous Delivery (CD) pipeline for deploying a static web application to Azure. The pipeline includes automated builds, unit testing, security checks, quality gates, and multi-environment deployments (Dev, QA, Prod).

---

## Problem Statement

Design a CI/CD pipeline that includes:
1. **Automated Builds and Unit Testing**:
   - Ensure the application is built and tested automatically.
2. **Security Checks and Quality Gates**:
   - Perform static code analysis and enforce quality gates.
3. **Multi-Environment Deployments**:
   - Deploy the application to multiple environments (e.g., Dev, QA, Prod) with approval gates.

---

## Application Overview

The static web application is a simple HTML page hosted on **Azure App Service (Linux)**. It is designed to be secure, scalable, and observable. The application is integrated with Azure Front Door for global load balancing and security.

### Reasoning for Choosing React
Although the requirement was to host a simple `index.html` page, a React app was chosen to allow for future scalability and maintainability, enabling the application to grow into a more dynamic and interactive web application if needed.

### Application Files

| File Name                     | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **`my-static-website/index.html`** | The main HTML file for the static website. Contains the "Hello World" page. |
| **`my-static-website/server.js`**  | A Node.js server for serving the static website.                          |
| **`my-static-website/package.json`** | Defines dependencies and scripts for the Node.js application.             |
| **`my-static-website/tests/index.test.js`** | Contains Jest tests for validating the static website.                  |

---

## CI/CD Pipeline Architecture

### Multi-Environment CI/CD Diagram

![CI_CD_flow](https://github.com/user-attachments/assets/fac21aae-4759-4a49-b5d2-0d7c7a53bdf4)
---

## Pipeline Workflows

The pipeline is divided into multiple workflows, each responsible for a specific stage of the CI/CD process.

### 1. **Build and Test Workflow**

**Workflow File**: `build_and_test.yml`

#### Steps:
1. **Checkout Code**:
   - Fetch the latest code from the repository.
2. **Set Up Node.js**:
   - Install the required Node.js version.
3. **Install Dependencies**:
   - Run `npm install` to install application dependencies.
4. **Build and Test**:
   - Build the application and run unit tests using Jest.
5. **Package Artifact**:
   - Create a ZIP file of the application for deployment.
6. **Upload Artifacts**:
   - Upload test results and the deployment artifact for use in subsequent workflows.

---

### 2. **SonarQube Scan Workflow**

**Workflow File**: `sonar_scan.yml`

#### Steps:
1. **Checkout Code**:
   - Fetch the latest code from the repository.
2. **Run SonarQube Scan**:
   - Perform static code analysis using SonarQube.
3. **Quality Gate Check**:
   - Enforce quality gates to ensure code meets security and quality standards.

---

### 3. **WebApp Deployment Workflow**

**Workflow File**: `webapp_deploy.yml`

#### Steps:
1. **Build and Test**:
   - Trigger the `build_and_test.yml` workflow to build and test the application.
2. **SonarQube Scan**:
   - Trigger the `sonar_scan.yml` workflow for static code analysis.
3. **Deploy to Dev**:
   - Deploy the application to the Dev environment.
4. **Approval for Staging**:
   - Require manual approval before deploying to the staging environment.
5. **Deploy to Staging**:
   - Deploy the application to the staging environment.
6. **Approval for Production**:
   - Require manual approval before deploying to production.
7. **Deploy to Production**:
   - Deploy the application to the production environment.

---

## WebApp Deployment Details

### Hosting Infrastructure

The static web application is hosted on **Azure App Service (Linux)**. The infrastructure is provisioned using Terraform and includes the following components:
- **Azure Front Door**:
  - Provides global load balancing and content delivery.
  - Enforces HTTPS and secures the application with a Web Application Firewall (WAF).
- **Azure Monitor and Alerts**:
  - Provides observability with real-time telemetry and alerting.
- **Auto-Scaling**:
  - Ensures high availability by dynamically scaling resources based on traffic.

---

## Step-by-Step Workflow Execution

### 1. **Build and Test**
- The `build_and_test.yml` workflow is triggered on every code push.
- It ensures the application is built and tested before proceeding to deployment.

### 2. **Static Code Analysis**
- The `sonar_scan.yml` workflow performs static code analysis using SonarQube.
- Quality gates are enforced to ensure the code meets security and quality standards.

### 3. **Multi-Environment Deployment**
- The `webapp_deploy.yml` workflow deploys the application to multiple environments:
  - **Dev**: Automatically deploys after passing tests and quality gates.
  - **Staging**: Requires manual approval before deployment.
  - **Production**: Requires manual approval before deployment.

---

## Key Features of the Pipeline

1. **Automation**:
   - End-to-end automation for builds, tests, and deployments.
2. **Security**:
   - Enforces HTTPS and integrates with SonarQube for static code analysis.
3. **Scalability**:
   - Supports multi-environment deployments using templates.
4. **Approval Gates**:
   - Ensures manual intervention for critical deployments.
