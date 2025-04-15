Azure Static Web App Deployment & CI/CD Pipeline Design
📘 Overview
This document outlines the architecture, infrastructure design, security posture, observability setup, and CI/CD pipeline for deploying and managing a scalable static website on Azure. The infrastructure is provisioned using Terraform, and deployments are automated via GitHub Actions with approval gates for production.
![image](https://github.com/user-attachments/assets/7557bb67-ab1f-431d-93a2-4f1aca41263a)


🌐 Static Web App Architecture
🔹 Application
`<html>
 <head><title>Hello World</title></head>
 <body><h1>Hello World!</h1></body>
</html>
`
🔹 Components Overview

Component | Purpose
-- | --
Azure App Service (Linux) | Hosts the static website
Azure Front Door | Global entry point with WAF and HTTPS
App Service Plan | Scalable hosting plan
Log Analytics Workspace | Centralized logs
Application Insights | Performance telemetry
Monitor Metric Alerts | Operational awareness
Autoscale Settings | Resilience and performance
GitHub Actions | CI/CD automation
Terraform Modules | Infrastructure-as-Code management

