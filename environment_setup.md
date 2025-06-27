# Git Wiki Builder Deployment Documentation

## Table of Contents

- [1. Overview](#1-overview)
- [2. Deployment Environments](#2-deployment-environments)
  - [2.1. Local Deployment](#21-local-deployment)
  - [2.2. Cloud Platform Deployment](#22-cloud-platform-deployment)
    - [2.2.1. AWS Deployment](#221-aws-deployment)
    - [2.2.2. GCP Deployment](#222-gcp-deployment)
    - [2.2.3. Azure Deployment](#223-azure-deployment)
- [3. Environment Configuration](#3-environment-configuration)
- [4. CI/CD Deployment](#4-cicd-deployment)
- [5. Monitoring and Logging Setup](#5-monitoring-and-logging-setup)
- [6. Scaling and Performance Considerations](#6-scaling-and-performance-considerations)
- [7. Security Best Practices](#7-security-best-practices)
- [8. Backup and Disaster Recovery](#8-backup-and-disaster-recovery)
- [9. Troubleshooting Deployment Issues](#9-troubleshooting-deployment-issues)

## 1. Overview

Git Wiki Builder is an AI-powered tool that automatically generates comprehensive documentation for your projects, transforming your README and other documentation files into a well-structured GitHub Wiki. This document outlines the deployment procedures across various environments, including local setups and cloud platforms.

## 2. Deployment Environments

### 2.1. Local Deployment

To deploy Git Wiki Builder locally, follow these steps:

1. **Install Git Wiki Builder**:
   ```bash
   pip install git-wiki-builder
```python

2. **Set Up Environment Variables**:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```bash

3. **Generate Wiki**:
   Navigate to your project directory and run:
   ```bash
   git-wiki-builder
```bash

### 2.2. Cloud Platform Deployment

#### 2.2.1. AWS Deployment

1. **Set Up an EC2 Instance**:
  - Launch an EC2 instance with an appropriate AMI (e.g., Ubuntu).
  - Ensure security group allows SSH (port 22) and HTTP (port 80).

2. **Connect to the Instance**:
   ```bash
   ssh -i "your-key.pem" ubuntu@your-ec2-public-dns
```python

3. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

4. **Configure Environment Variables**:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```bash

5. **Run Git Wiki Builder**:
   ```bash
   git-wiki-builder
```bash

#### 2.2.2. GCP Deployment

1. **Create a Google Compute Engine Instance**:
  - Choose an appropriate machine type and OS (e.g., Debian).
  - Configure firewall rules to allow SSH and HTTP traffic.

2. **SSH into the Instance**:
   ```bash
   gcloud compute ssh your-instance-name
```python

3. **Install Git Wiki Builder**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

4. **Set Environment Variables**:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```bash

5. **Generate Wiki**:
   ```bash
   git-wiki-builder
```bash

#### 2.2.3. Azure Deployment

1. **Create an Azure Virtual Machine**:
  - Select a suitable image (e.g., Ubuntu).
  - Configure inbound port rules to allow SSH and HTTP.

2. **Connect to the VM**:
   ```bash
   ssh azureuser@your-vm-ip
```python

3. **Install Git Wiki Builder**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

4. **Configure Environment Variables**:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```bash

5. **Run Git Wiki Builder**:
   ```bash
   git-wiki-builder
```bash

## 3. Environment Configuration

To configure your environment for Git Wiki Builder, create a `.git-wiki-builder.yml` file in your project root:

```yaml
ai:
  provider: "github"  # or "openai", "anthropic"
  model: "gpt-4"      # Specify the AI model

output:
  directory: "./wiki-output"  # Local output directory

validation:
  skip: false  # Enable markdown validation
```yaml

## 4. CI/CD Deployment

To automate the deployment of Git Wiki Builder using GitHub Actions, create a workflow file at `.github/workflows/wiki.yml`:

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main, master]
    paths: ['README.md', 'docs/**', 'src/**', '*.md']
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  generate-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install git-wiki-builder
      - run: git-wiki-builder
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITHUB_REPOSITORY: ${{ github.repository }}
```python

## 5. Monitoring and Logging Setup

To monitor and log the performance of Git Wiki Builder:

1. **Use GitHub Actions Logs**: Check the logs in the Actions tab of your GitHub repository for any errors during the wiki generation process.

2. **Local Logging**:
  - Enable verbose logging during local runs:
   ```bash
   git-wiki-builder --verbose
```bash

3. **Integrate with Monitoring Tools**: Consider using tools like Prometheus or Grafana for advanced monitoring if deploying on cloud platforms.

## 6. Scaling and Performance Considerations

- **Horizontal Scaling**: If running multiple instances, ensure they can share the same GitHub repository and environment variables.
- **Performance Tuning**: Optimize the AI model selection based on your needs (e.g., use lighter models for faster responses).
- **Caching**: Implement caching strategies for frequently accessed data to reduce load times.

## 7. Security Best Practices

- **Use Environment Variables**: Store sensitive information such as API keys and tokens in environment variables instead of hardcoding them.
- **Limit Permissions**: Ensure the GitHub token has the minimum required permissions.
- **Regular Updates**: Keep Git Wiki Builder and its dependencies updated to mitigate vulnerabilities.

## 8. Backup and Disaster Recovery

- **Backup Wiki Content**: Regularly back up your generated wiki content. You can do this by cloning the wiki repository:
  ```bash
  git clone https://github.com/yourusername/yourrepo.wiki.git
```bash

- **Automated Backups**: Set up a cron job or a scheduled task to automate backups of the wiki repository.

## 9. Troubleshooting Deployment Issues

### Common Issues

1. **API Key Not Found**:
```json
   Error: OPENAI_API_KEY environment variable is required for OpenAI
```json
   **Solution**: Ensure you have set the environment variable correctly.

2. **GitHub Token Issues**:
```json
   Error: Invalid GitHub token
```text
   **Solution**: Check if the token has the necessary permissions and is not expired.

3. **Repository Not Found**:
```text
   Error: Repository owner/repo not found or no access
```text
   **Solution**: Verify the repository name and access rights.

4. **Wiki Disabled**:
```text
   Warning: Repository wiki may be disabled
```bash
   **Solution**: Enable the wiki in your repository settings.

5. **Markdown Validation Errors**:
```bash
   Warning: Validation issues for page_name: [errors]
```bash
   **Solution**: Fix the markdown issues or skip validation using:
   ```bash
   git-wiki-builder --skip-validation
```bash

### Debugging Steps

- Enable verbose logging:
  ```bash
  git-wiki-builder --verbose
```bash

- Run a dry run to check for issues:
  ```bash
  git-wiki-builder --dry-run
```bash

By following this comprehensive deployment documentation, you can successfully set up and manage Git Wiki Builder across various environments, ensuring a smooth and efficient documentation process for your projects.
