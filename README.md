

# HelpDesk DevSecOps

**A security-focused ticketing application demonstrating DevSecOps practices, automated security testing, Kubernetes deployment, centralized monitoring, and AI-assisted incident reporting.**

<p align="center">
  <a href="https://youtu.be/C0w0hbP-Avk">
    <img src="https://img.youtube.com/vi/C0w0hbP-Avk/maxresdefault.jpg" alt="Watch the HelpDesk DevSecOps project demonstration" width="850">
  </a>
</p>

<p align="center">
  <strong>▶ Watch the project demonstration</strong>
</p>

<p align="center">
  <a href="https://github.com/firasbenhmida/helpdesk-devsecops">GitHub Repository</a> ·
  <a href="https://gitlab.com/tekup-group1764444/helpdesk-devsecops">GitLab Repository</a>
</p>

---

## Overview

HelpDesk DevSecOps is an educational cybersecurity project built around a deliberately vulnerable ticketing application. It demonstrates how security can be integrated throughout the software development lifecycle, from source-code analysis and secret detection to dynamic application testing, container security, Kubernetes deployment, monitoring, and incident reporting.

The project combines an intentionally vulnerable Flask application with a DevSecOps toolchain designed to identify security weaknesses, collect security events, detect suspicious activity, and generate AI-assisted incident reports.

Rather than focusing only on application development, the project demonstrates how development, security, deployment, and monitoring can work together in a practical environment.

> **Security notice:** This application intentionally contains vulnerable code for controlled educational testing. It is intended for isolated local environments only. Do not expose it to the public internet, deploy it for production use, or use real credentials or personal data.

## Project Objectives

- Build and document a deliberately vulnerable web application.
- Integrate automated security checks into CI/CD pipelines.
- Demonstrate static analysis, secret scanning, and dependency vulnerability scanning.
- Perform dynamic application security testing.
- Containerize and deploy the application in a Kubernetes environment.
- Apply network isolation and traffic restrictions using Calico NetworkPolicies.
- Centralize application and security logs.
- Build Grafana dashboards and security alerts.
- Integrate AI-assisted analysis and incident reporting through an automated workflow.

## Architecture

The project brings together the application, CI/CD security controls, Kubernetes infrastructure, monitoring stack, and incident-reporting workflow.

![HelpDesk DevSecOps architecture](docs/images/architecture.png)

### Main Components

| Component | Technology | Purpose |
|---|---|---|
| Web application | Python, Flask, Jinja2 | Ticketing application and intentionally vulnerable features |
| Database | PostgreSQL | Application data storage |
| Containerization | Docker | Application and service containerization |
| CI/CD | GitLab CI/CD | Automated pipeline execution |
| Static analysis | Semgrep | Source-code security analysis |
| Secret detection | Gitleaks | Detection of exposed credentials and secrets |
| Dependency scanning | Trivy | Identification of vulnerable dependencies and components |
| Dynamic testing | OWASP ZAP | Web application security testing |
| Orchestration | Kubernetes (Kind) | Local container orchestration |
| Networking | Calico | Kubernetes networking and network policies |
| Log aggregation | Loki, Promtail | Centralized log collection and storage |
| Visualization and alerting | Grafana | Monitoring dashboards and security alerts |
| AI-assisted reporting | Groq API, n8n, email | Security event analysis and incident reporting |

## Application

The HelpDesk application is developed using Flask and PostgreSQL. It provides a ticket-management environment with multiple user roles and administrative functionality.

![HelpDesk application dashboard](docs/images/helpdesk-dashboard.png)

### Application Features

- User registration, authentication, and logout.
- Role-based application access for users, agents, and administrators.
- Ticket creation and management.
- Ticket search and filtering.
- Ticket comments and details.
- Administrative user management.
- Diagnostic functionality.
- Ticket preset handling.

### Intentional Vulnerability Scenarios

The application includes 11 intentionally introduced vulnerability scenarios. These provide a controlled target for security testing and demonstrate how different weaknesses can be identified and analyzed.

| ID | Vulnerability | Description |
|---|---|---|
| VULN-01 | SQL Injection | Unsafe SQL query construction in ticket search |
| VULN-02 | Stored Cross-Site Scripting (XSS) | Untrusted ticket comments rendered without safe output handling |
| VULN-03 | Insecure Direct Object Reference (IDOR) | Ticket access without sufficient ownership validation |
| VULN-04 | Broken Access Control | Administrative user-management functionality insufficiently restricted |
| VULN-05 | Hardcoded Secrets | Sensitive-looking configuration values embedded in source code |
| VULN-06 | Debug Mode Exposure | Flask debug mode enabled by default |
| VULN-07 | Vulnerable Dependencies | Intentionally outdated Flask and Werkzeug dependencies |
| VULN-08 | OS Command Injection | Unsafe input handling in administrative diagnostic commands |
| VULN-09 | Server-Side Request Forgery (SSRF) | User-controlled URLs used for ticket attachments |
| VULN-10 | Server-Side Template Injection (SSTI) | Unsafe template preview functionality |
| VULN-11 | Insecure Deserialization | Unsafe pickle-based ticket preset handling |

These scenarios are included to support controlled security validation. Their presence is intentional and should not be interpreted as a recommendation for production application design.

## DevSecOps CI/CD Pipeline

Security checks are integrated into the project's CI/CD workflow to demonstrate how vulnerabilities can be identified during development rather than relying exclusively on manual testing.

![GitLab CI/CD pipeline](docs/images/gitlab-pipeline.png)

### Security Controls

| Stage | Tool | Security Objective |
|---|---|---|
| Static Application Security Testing | Semgrep | Identify potentially insecure source-code patterns |
| Secret Detection | Gitleaks | Detect credentials and sensitive values in repository content |
| Software and Dependency Scanning | Trivy | Identify known vulnerabilities in dependencies and components |
| Dynamic Application Security Testing | OWASP ZAP | Test the running application for common web vulnerabilities |

The pipeline provides automated security feedback and helps validate the application's security posture throughout the development workflow.

### Dynamic Application Security Testing

OWASP ZAP is used to assess the running application and identify potential web security issues.

![OWASP ZAP security testing results](docs/images/zap-results.png)

The results provide evidence of dynamic testing against the intentionally vulnerable application.

## Kubernetes Deployment

The application is deployed in a local Kubernetes environment using **Kind (Kubernetes in Docker)**.

The environment separates application and monitoring workloads into dedicated namespaces.

![Kubernetes namespaces](docs/images/kubernetes-namespaces.png)

### Kubernetes Workloads

The deployment includes the application workloads and supporting infrastructure.

![HelpDesk Kubernetes workloads](docs/images/k8s-helpdesk-workloads-running.png)

### Network Security with Calico

Calico is used to implement Kubernetes network policies and demonstrate traffic restrictions between workloads.

![Kubernetes Calico NetworkPolicy details](docs/images/k8s-networkpolicy-details.png)

This demonstrates the use of network-level controls to reduce unnecessary communication between application components.

## Centralized Monitoring and Alerting

The monitoring environment uses Promtail to collect logs, Loki to aggregate and store them, and Grafana to visualize operational and security events.

### Grafana Dashboards

![Grafana monitoring dashboards](docs/images/grafana-dashboards.png)

### Security Alerting

Grafana alerting is configured to identify suspicious application activity, including brute-force login behavior.

![Grafana alert history showing a fired alert](docs/images/grafana-alert-history-fired.png)

The monitoring workflow provides visibility into application activity and helps demonstrate how security-relevant events can be detected and investigated.

## AI-Assisted Incident Reporting

The project includes an AI-assisted incident-reporting workflow that connects security events with an external language-model API.

The workflow uses n8n to coordinate the processing of incoming security events, send relevant information for AI-assisted analysis, and deliver an incident report by email.

### Workflow

1. A security event is detected and forwarded to the reporting workflow.
2. n8n receives and processes the event information.
3. Relevant event details are sent to the configured AI service.
4. The AI service generates an analysis and suggested investigation steps.
5. The resulting report is delivered through email.

### Example Incident Report

![AI-assisted incident report received by email](docs/images/ai-incident-email-received.png)

The AI component supports incident understanding and reporting. It does not independently guarantee the correctness of its analysis or perform automatic remediation of affected systems.

## Technology Stack

**Application**
- Python
- Flask
- Jinja2
- PostgreSQL

**DevSecOps and Security**
- GitLab CI/CD
- Semgrep
- Gitleaks
- Trivy
- OWASP ZAP

**Infrastructure and Orchestration**
- Docker
- Kubernetes
- Kind
- Calico

**Monitoring**
- Grafana
- Loki
- Promtail

**Automation and AI**
- n8n
- Groq API
- Email notifications

## Repository Structure

```text
helpdesk-devsecops/
│
├── .github/
│   └── workflows/
│       └── security.yml
│
├── .gitlab-ci.yml
├── .gitleaks.toml
├── .gitleaks-baseline.json
│
├── app/
│   ├── app.py
│   ├── config.py
│   ├── requirements.txt
│   ├── schema.sql
│   ├── templates/
│   └── docker-compose.yml
│
├── docs/
│   └── images/
│       ├── architecture.png
│       ├── helpdesk-dashboard.png
│       ├── gitlab-pipeline.png
│       ├── zap-results.png
│       ├── kubernetes-namespaces.png
│       ├── k8s-helpdesk-workloads-running.png
│       ├── k8s-networkpolicy-details.png
│       ├── grafana-dashboards.png
│       ├── grafana-alert-history-fired.png
│       └── ai-incident-email-received.png
│
├── evidence/
│   └── dast/
│
├── k8s/
│
├── security-tests/
│   └── run_tests.py
│
├── exploit_pickle.py
├── loki-values.yaml
├── smtp-values.yaml
├── PIPELINE.md
└── README.md
```

*The structure above highlights the main project files and directories. Additional files may be present in the repository.*

## Running the Project

The project is designed for local development and controlled security testing.

### Prerequisites

- Git
- Python 3.11
- Docker and Docker Compose
- A local Kubernetes environment using Kind
- kubectl
- Access to the required API and email configuration for the AI-assisted reporting workflow

### Clone the Repository

```bash
git clone https://github.com/firasbenhmida/helpdesk-devsecops.git
cd helpdesk-devsecops
```

### Python Environment

On Windows PowerShell:

```powershell
python -m venv .venv

Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
```

### Install Application Dependencies

```powershell
python -m pip install -r .\app\requirements.txt
```

### Configuration

Before starting the application, configure the environment variables required by the Flask application and PostgreSQL service.

Create the required local environment configuration using the settings expected by `app/config.py` and `app/docker-compose.yml`.

Do not commit `.env` files, real credentials, API keys, email passwords, or other secrets to the repository.

### Database and Application

The application uses PostgreSQL for data storage. Start and initialize the database according to the Compose configuration and SQL schema in the `app/` directory.

```powershell
docker compose -f .\app\docker-compose.yml up -d postgres
```

The application can then be started using the configured local development environment.

> **Note:** The commands above establish the initial environment. The exact application startup and database initialization steps depend on the local environment configuration.

## Security and Responsible Use

This project is designed for educational and demonstration purposes.

- Run the application only in an isolated development environment.
- Do not expose intentionally vulnerable services to the public internet.
- Do not use real credentials or personal information.
- Keep API keys and email credentials outside version control.
- Use synthetic data when testing vulnerabilities.
- Perform security testing only against systems you own or are explicitly authorized to assess.

The intentionally vulnerable application is a testing target, not a production-ready ticketing system.

## Project Links

| Resource | Link |
|---|---|
| GitHub Repository | [firasbenhmida/helpdesk-devsecops](https://github.com/firasbenhmida/helpdesk-devsecops) |
| GitLab Repository | [tekup-group1764444/helpdesk-devsecops](https://gitlab.com/tekup-group1764444/helpdesk-devsecops) |
| Project Demonstration | [Watch on YouTube](https://youtu.be/C0w0hbP-Avk) |

## Author

**Mohamed Firas Ben Hmida**

Cybersecurity Engineering Student — TEK-UP

Project developed as part of an academic DevSecOps and cybersecurity project.

---

<p align="center">
  <strong>HelpDesk DevSecOps</strong><br>
  Integrating application security, automation, monitoring, and AI-assisted incident reporting.
</p>

