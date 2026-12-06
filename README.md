# Azure DevSecOps CI/CD Pipelines

[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-DevSecOps-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

Reusable multi-stage DevSecOps CI/CD YAML pipeline templates for deploying and governing the **Multi-Region Azure Landing Zone (India & USA)** with automated validation, security scanning, FinOps cost estimation, controlled apply, and drift detection.

```mermaid
flowchart LR
    A[Validate & Lint] --> B[Security Scan]
    B --> C[Cost Estimation]
    C --> D[Terraform Apply]
    D --> E[Drift Detection]
```