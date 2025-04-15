# Azure Static Web App Deployment & CI/CD Pipeline Design

## 📘 Overview
This document outlines the architecture, infrastructure design, security posture, observability setup, and CI/CD pipeline for deploying and managing a scalable static website on Azure. The infrastructure is provisioned using Terraform, and deployments are automated via GitHub Actions with approval gates for production.

---

## 🌐 Static Web App Architecture

### 🔹 Application
```html
<html>
 <head><title>Hello World</title></head>
 <body><h1>Hello World!</h1></body>
</html>
```

### 🔹 Components Overview

| Component                  | Purpose                              |
|----------------------------|--------------------------------------|
| **Azure App Service (Linux)** | Hosts the static website            |
| **Azure Front Door**        | Global entry point with WAF and HTTPS |
| **App Service Plan**        | Scalable hosting plan               |
| **Log Analytics Workspace** | Centralized logs                   |
| **Application Insights**    | Performance telemetry              |
| **Monitor Metric Alerts**   | Operational awareness              |
| **Autoscale Settings**      | Resilience and performance         |
| **GitHub Actions**          | CI/CD automation                   |
| **Terraform Modules**       | Infrastructure-as-Code management  |

---

## ☁️ Infrastructure Design

### 🔹 Network & Access Control
- **Restricted Inbound Access**: The web app allows traffic only from Azure Front Door via access restrictions.
- **HTTPS Enforcement**: All traffic via Front Door; HTTP is auto-redirected to HTTPS.
- **Custom WAF Rules**: Azure Front Door’s default policy protects against common web exploits.

### 🔹 Scaling & Availability
- **Auto-scaling**:
  - **Scale-Out Rule**: +1 instance if CPU or memory > 85% for 5 mins.
  - **Scale-In Rule**: -1 instance if both < 50% for 10 mins.
- **Front Door Load Balancing** ensures global reach and latency optimization.

---

## 🔍 Observability & Monitoring

### 📊 Metrics & Alerts

| Alert Name           | Trigger                                   |
|----------------------|-------------------------------------------|
| **High Response Time** | > 2s avg for 5 mins                     |
| **Low Availability**  | < 95% uptime                            |
| **High CPU Usage**    | > 80% for 5 mins                        |
| **High Failure Count** | > 50 failed requests in 5 mins          |

- **Application Insights**: Real-time tracing and failure diagnostics.
- **Log Analytics**: Central aggregation and search capabilities.
- **Action Groups**: Configured for email/webhook notifications.

---

## 🛠️ Infrastructure Codebase (Terraform)

### 🧱 Modular Breakdown

| Module                  | Resource                              |
|-------------------------|---------------------------------------|
| **resource_group**      | RG container                         |
| **log_analytics_workspace** | Logs                              |
| **application_insights** | APM                                 |
| **linux_web_app**        | Static web app                      |
| **service_plan**         | App hosting                        |
| **azure_front_door**     | Secure ingress                     |
| **autoscale**            | Scaling rules                      |
| **monitor_metric_alerts**| Alerting                           |
| **monitor_action_group** | Notifications                      |

---

## 🔁 CI/CD Pipeline Design (GitHub Actions)

### 🔄 Workflows

| Workflow               | Description                           |
|------------------------|---------------------------------------|
| **build_and_test.yml** | Runs unit tests and validates build   |
| **infra_deploy.yml**   | Deploys infrastructure using Terraform |
| **webapp_deploy.yml**  | Deploys static web content            |
| **sonar_scan.yml**     | Code quality checks                  |
| **api_client.yml**     | Executes API client to fetch GitHub data |

### ✅ Approval Gate Strategy
- Infrastructure deployment to **Prod** requires manual approval via GitHub environment protection rules.

### 🔐 Secrets Management
- All credentials, including Azure SP credentials and GitHub tokens, are stored in **GitHub Secrets**.

---

## 🔬 Automated Testing

- **Terratest**: Validates Terraform deployments (resource existence, config correctness).
- **Static Code Analysis**: Via SonarQube.
- **API Client Integration**: Python script validates GitHub integration.

---

## 📈 Deployment Topology Diagram

```
+------------------+      HTTPS      +---------------------+
|  Internet Users  +---------------> |    Azure Front Door |
+------------------+                +----------+----------+
                                              |
                                              | (Allow Only)
                                              v
                                    +---------------------+
                                    |  Azure Linux Web App |
                                    +----------+----------+
                                              |
                       +----------------------+--------------------+
                       |                                            |
              +--------v--------+                         +--------v--------+
              | Application     |                         | Log Analytics   |
              | Insights        |                         | Workspace       |
              +-----------------+                         +-----------------+
```

---

## 🧪 Example Test Case (Terratest)

```go
assert.Equal(t, "eastus2", location, "Resource group location should be 'eastus2'")
assert.True(t, strings.HasPrefix(appName, "1-webapp-prod-"))
```

--- 

## Notes
- Ensure all sensitive information is securely stored in **GitHub Secrets**.
- Use the `terraform.tfvars` file to customize the deployment for different environments.
- For any issues, refer to the logs generated by the GitHub Actions workflows.
