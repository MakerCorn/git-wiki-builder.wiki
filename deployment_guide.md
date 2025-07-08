# Git Wiki Builder Deployment Documentation

## Table of Contents

- [1. Overview](#1-overview)
- [2. Deployment Environments](#2-deployment-environments)
  - [2.1 Local Deployment](#21-local-deployment)
  - [2.2 Cloud Platform Deployment](#22-cloud-platform-deployment)
    - [2.2.1 AWS Deployment](#221-aws-deployment)
    - [2.2.2 GCP Deployment](#222-gcp-deployment)
    - [2.2.3 Azure Deployment](#223-azure-deployment)
- [3. Environment Configuration](#3-environment-configuration)
- [4. Monitoring and Logging Setup](#4-monitoring-and-logging-setup)
- [5. Scaling and Performance Considerations](#5-scaling-and-performance-considerations)
- [6. Security Best Practices](#6-security-best-practices)
- [7. Backup and Disaster Recovery](#7-backup-and-disaster-recovery)
- [8. CI/CD Deployment](#8-cicd-deployment)
- [9. Troubleshooting Deployment Issues](#9-troubleshooting-deployment-issues)

## 1. Overview

Git Wiki Builder is an AI-powered GitHub Wiki generator that automates the creation of comprehensive documentation for your projects. This document provides a comprehensive guide to deploying Git Wiki Builder across different environments, including local setups and cloud platforms.

## 2. Deployment Environments

### 2.1 Local Deployment

To deploy Git Wiki Builder locally, follow these steps:

1. **Install Git Wiki Builder**:
   ```bash
   pip install git-wiki-builder
```python

2. **Set Up Environment Variables**:
   Ensure you have the required environment variables set:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```bash

3. **Generate Wiki**:
   Navigate to your project directory and run:
   ```bash
   git-wiki-builder
```bash

### 2.2 Cloud Platform Deployment

#### 2.2.1 AWS Deployment

1. **Setup EC2 Instance**:
  - Launch an EC2 instance with Ubuntu or Amazon Linux.
  - SSH into your instance.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

3. **Configure Environment Variables**:
   Add environment variables to your `.bashrc` or `.bash_profile`:
   ```bash
   echo 'export GITHUB_TOKEN="your-github-token"' >> ~/.bashrc
   echo 'export GITHUB_REPOSITORY="owner/repo-name"' >> ~/.bashrc
   source ~/.bashrc
```bash

4. **Run Git Wiki Builder**:
   ```bash
   git-wiki-builder
```bash

#### 2.2.2 GCP Deployment

1. **Setup Google Cloud VM**:
  - Create a new VM instance using Google Cloud Console.
  - SSH into your VM.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

3. **Configure Environment Variables**:
   Add environment variables to your `.bashrc`:
   ```bash
   echo 'export GITHUB_TOKEN="your-github-token"' >> ~/.bashrc
   echo 'export GITHUB_REPOSITORY="owner/repo-name"' >> ~/.bashrc
   source ~/.bashrc
```bash

4. **Run Git Wiki Builder**:
   ```bash
   git-wiki-builder
```bash

#### 2.2.3 Azure Deployment

1. **Setup Azure VM**:
  - Create an Azure VM instance.
  - SSH into your VM.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip
   pip3 install git-wiki-builder
```python

3. **Configure Environment Variables**:
   Add environment variables to your `.bashrc`:
   ```bash
   echo 'export GITHUB_TOKEN="your-github-token"' >> ~/.bashrc
   echo 'export GITHUB_REPOSITORY="owner/repo-name"' >> ~/.bashrc
   source ~/.bashrc
```bash

4. **Run Git Wiki Builder**:
   ```bash
   git-wiki-builder
```bash

## 3. Environment Configuration

- Ensure that the following environment variables are set:
  - `GITHUB_TOKEN`: Your GitHub personal access token.
  - `GITHUB_REPOSITORY`: The repository in the format `owner/repo`.

## 4. Monitoring and Logging Setup

To monitor and log the performance of Git Wiki Builder, consider the following:

1. **Use Cloud Monitoring Tools**:
  - AWS CloudWatch for AWS instances.
  - Google Stackdriver for GCP.
  - Azure Monitor for Azure.

2. **Log Output**:
   Redirect the output of Git Wiki Builder to a log file:
   ```bash
   git-wiki-builder >> wiki-builder.log 2>&1
```bash

3. **Set Up Alerts**:
   Configure alerts in your cloud monitoring tool to notify you of any failures or performance issues.

## 5. Scaling and Performance Considerations

- **Horizontal Scaling**: Deploy multiple instances of Git Wiki Builder if you have a large number of repositories or high traffic.
- **Load Balancing**: Use a load balancer to distribute traffic across multiple instances.
- **Optimize Resource Usage**: Monitor CPU and memory usage and adjust instance types as necessary.

## 6. Security Best Practices

- **Use Secure Tokens**: Ensure your GitHub token has the least privilege necessary.
- **Environment Variables**: Store sensitive information in environment variables, not hard-coded in scripts.
- **Regularly Rotate Tokens**: Change your GitHub token periodically to enhance security.

## 7. Backup and Disaster Recovery

- **Regular Backups**: Schedule regular backups of your wiki content.
- **Version Control**: Use Git to version control your wiki content.
- **Disaster Recovery Plan**: Have a documented plan for restoring from backups in case of data loss.

## 8. CI/CD Deployment

To set up CI/CD for Git Wiki Builder, follow these steps:

1. **Create GitHub Actions Workflow**:
   Create a `.github/workflows/wiki.yml` file:
   ```yaml
   name: Generate Wiki Documentation

   on:
     push:
       branches: [main, master]
       paths: ['README.md', 'docs/**', 'src/**', '*.md']
     workflow_dispatch:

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

2. **Enable GitHub Actions**:
   Ensure GitHub Actions is enabled in your repository settings.

3. **Test the Workflow**:
   Push changes to your repository to trigger the workflow and verify that the wiki is generated successfully.

## 9. Troubleshooting Deployment Issues

### Common Issues

1. **"No README file found"**:
  - Ensure you have a `README.md` file in your repository root.

2. **"Invalid GitHub token"**:
  - Check that your GitHub token has the necessary permissions.

3. **"Repository not found"**:
  - Verify that the repository name is correct and that you have access.

4. **"Wiki generation failed"**:
  - Ensure your repository is public or configure an alternative AI provider with an API key.

5. **"Markdown validation errors"**:
  - Review the generated markdown files for formatting issues.

### Debugging Tips

- Use verbose logging to get more detailed output:
  ```bash
  git-wiki-builder --verbose
```bash

- Test locally before deploying:
  ```bash
  git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

By following this comprehensive deployment documentation, you can successfully set up and manage Git Wiki Builder in various environments, ensuring efficient and effective documentation generation for your projects.
