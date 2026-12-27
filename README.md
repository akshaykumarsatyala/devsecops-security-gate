# CI/CD Security Gate

## Project Overview
A pipeline security check that blocks releases with exposed secrets or vulnerable dependencies using GitHub Actions, Semgrep, Trivy, and Gitleaks.

## Tech Stack
- **GitHub Actions**: CI/CD pipeline automation
- **Semgrep**: Static code analysis for security patterns
- **Trivy**: Container vulnerability scanning
- **Gitleaks**: Secret detection in Git history

## Features
1. **Secret Detection**: Scan code and Git history for exposed credentials
2. **Vulnerability Scanning**: Check dependencies for known vulnerabilities
3. **Pipeline Gate**: Block releases if security issues are found
4. **Multi-tool Approach**: Use multiple security tools for comprehensive coverage

## GitHub Actions Workflow
The project includes a GitHub Actions workflow that runs security checks on every push and pull request.

## Scanning Tools
- **Semgrep**: Custom rules for code patterns, fast analysis
- **Trivy**: Container image vulnerability database
- **Gitleaks**: Detect secrets accidentally committed to repositories

## Project Status
- **Status**: In Progress
- **Last Updated**: Currently under development
