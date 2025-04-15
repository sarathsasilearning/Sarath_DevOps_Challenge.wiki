This document outlines the infrastructure design, deployment process, and components used to host and secure a static web application. The solution is implemented using Terraform as the Infrastructure-as-Code (IaC) tool and deployed on Azure using GitHub actions workflows.

---

## Problem Statement

Deploy a static web application that serves a simple HTML page:
```html
<html>
 <head><title>Hello World</title></head>
 <body><h1>Hello World!</h1></body>
</html>
```

### Requirements:
1. **Provision and Configure Infrastructure**:
   - Use a configuration management tool (Terraform, Ansible, or equivalent).
2. **Security**:
   - Restrict public access to only the necessary ports.
   - Enforce HTTPS by redirecting HTTP traffic.
   - Implement TLS/SSL certificates (self-signed or managed).
3. **Scalability**:
   - Design for high availability and auto-scaling.
4. **Observability**:
   - Provide monitoring, logging, and alerting.
5. **Automated Testing**:
   - Include tests to validate server configuration and security.

---

## Solution Overview

### Hosting and Security
- **Hosting**: The static website is hosted on **Azure App Service (Linux)** for its high availability, scalability, and native integration with **Application Insights** for monitoring.
- **Security**: 
  - **Azure Front Door** is used as a global entry point to secure the web application. It provides:
    - Web Application Firewall (WAF) for protection against common web exploits.
    - HTTPS enforcement with automatic HTTP-to-HTTPS redirection.
    - Content Delivery Network (CDN) for faster global access.
  - **TLS/SSL Certificates**: Managed certificates are implemented for secure communication.

### Scalability
- **Auto-Scaling**: Rule-based auto-scaling is enabled on the Azure Web App to handle varying user traffic:
  - **Scale-Out Rule**: Adds an instance if CPU or memory usage exceeds 85% for 5 minutes.
  - **Scale-In Rule**: Removes an instance if CPU and memory usage drop below 50% for 10 minutes.

### Observability
- **Monitoring**: Integrated with **Application Insights** for real-time telemetry and diagnostics.
- **Alerting**: Configured **Azure Alerts** to notify users about critical issues such as high response time, low availability, or high failure rates.

### Infrastructure as Code (IaC)
- **Tool**: Terraform is used for provisioning and managing the infrastructure due to its capabilities and strong community support.
- **Best Practices**:
  - Modular approach: Separate modules for each component to ensure reusability and maintainability.
  - Remote backend: Terraform state is securely stored in an Azure storage account to prevent unauthorized access.
  - Version control: All IaC code is stored in a GitHub repository with version control enabled.
  - Secrets management: All credentials and secrets are securely stored in **GitHub Secrets**.

---

## Solution Architecture Diagram

![high_level_design](https://github.com/user-attachments/assets/6f72a42d-9797-461c-9ca4-590c79eb278b)
---

## Infrastructure Deployment Diagram

![infra_deployment_flow](https://github.com/user-attachments/assets/b9044205-3494-49e8-b294-987aeac75fa2)

---

## Components

| Component                  | Purpose                                      |
|----------------------------|----------------------------------------------|
| **Code Repository**        | GitHub for version control and collaboration. |
| **Secret Management**      | GitHub Secrets for secure storage of credentials. |
| **Hosting Infrastructure** | Azure App Service (Linux) for hosting the static website. |
| **Load Balancer & CDN**     | Azure Front Door for global load balancing and content delivery. |
| **IaC Tool**               | Terraform for infrastructure provisioning.  |
| **Infra Testing Tool**     | Terratest for validating infrastructure.    |
| **CI/CD Tool**             | GitHub Actions for automated deployments.  |
| **Monitoring**             | Azure Monitor and Application Insights for observability. |
| **Alerting**               | Azure Alerts for real-time notifications.  |
| **Code Quality Scanning**  | SonarQube for application code quality checks. |

---

## Deployment Process

### Infrastructure Deployment
1. **Terraform Configuration**:
   - The infrastructure is defined using Terraform modules for modularity and reusability.
   - Root-level files (`main.tf`, `provider.tf`, `variables.tf`, `outputs.tf`) orchestrate the deployment.

2. **CI/CD Pipeline**:
   - **Pipeline**: The `infra_deploy.yml` GitHub Actions workflow automates the deployment process.
   - **Steps**:
     1. **Terraform Init**: Initializes the Terraform backend.
     2. **Terraform Plan**: Generates an execution plan.
     3. **Approval Gate**: Requires manual approval for production deployments.
     4. **Terraform Apply**: Applies the Terraform configuration to provision resources.
     5. **Terratest**: Runs automated tests to validate the infrastructure.

### Application Deployment
- The static website is built, tested, and deployed using GitHub Actions workflows:
  - **`build_and_test.yml`**: Builds the application and runs unit tests.
  - **`webapp_deploy.yml`**: Deploys the application to the Azure Web App.
  - **`deploy.yml`**: Handles the deployment of the application to Azure Web App.

---

## Observability and Testing

### Monitoring and Alerting
- **Application Insights**: Provides real-time telemetry and diagnostics for the web application.
- **Azure Alerts**: Configured for critical metrics such as:
  - High response time (> 2 seconds for 5 minutes).
  - Low availability (< 95% uptime).
  - High CPU usage (> 80% for 5 minutes).
  - High failure count (> 50 failed requests in 5 minutes).

### Automated Testing
- **Terratest**: Validates the infrastructure by checking:
  - Resource existence.
  - Configuration correctness.
  - Outputs.
- **SonarQube**: Performs static code analysis to ensure code quality and security.

---

## Key Features of the Solution

1. **High Availability**:
   - Azure Front Door ensures global reach and latency optimization.
   - Auto-scaling rules dynamically adjust resources based on traffic.

2. **Security**:
   - HTTPS enforced with TLS/SSL certificates.
   - WAF rules protect against common web vulnerabilities.

3. **Observability**:
   - Integrated monitoring and alerting for proactive issue resolution.

4. **Automation**:
   - End-to-end deployment pipelines using GitHub Actions.
   - Automated infrastructure testing with Terratest.
