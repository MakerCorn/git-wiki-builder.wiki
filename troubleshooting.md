# Git Wiki Builder Deployment Documentation

This document provides comprehensive deployment instructions for **Git Wiki Builder**, covering various environments, including cloud platforms, CI/CD integration, and best practices for security, monitoring, and disaster recovery.

## Table of Contents

1. [Deployment Environments](#deployment-environments)
  - [Local Deployment](#local-deployment)
  - [Cloud Platform Deployment](#cloud-platform-deployment)
    - [AWS Deployment](#aws-deployment)
    - [GCP Deployment](#gcp-deployment)
    - [Azure Deployment](#azure-deployment)
2. [Environment Configuration](#environment-configuration)
3. [Monitoring and Logging Setup](#monitoring-and-logging-setup)
4. [Scaling and Performance Considerations](#scaling-and-performance-considerations)
5. [Security Best Practices](#security-best-practices)
6. [Backup and Disaster Recovery](#backup-and-disaster-recovery)
7. [CI/CD Deployment](#cicd-deployment)
8. [Troubleshooting Deployment Issues](#troubleshooting-deployment-issues)

---

## Deployment Environments

### Local Deployment

1. **Install Git Wiki Builder**:
   ```bash
   pip install git-wiki-builder
```python

2. **Run the generator**:
   Navigate to your project directory and run:
   ```bash
   git-wiki-builder
```bash

3. **Verify the generated wiki**:
   Check the output in the specified directory (default is the current directory).

### Cloud Platform Deployment

#### AWS Deployment

1. **Set Up an EC2 Instance**:
  - Launch an EC2 instance with Ubuntu or Amazon Linux.
  - SSH into your instance.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip git
```python

3. **Install Git Wiki Builder**:
   ```bash
   pip3 install git-wiki-builder
```python

4. **Run the generator**:
   ```bash
   git-wiki-builder
```python

5. **Set Up a Cron Job (Optional)**:
   To automate the wiki generation, add a cron job:
   ```bash
   crontab -e
```python
   Add the following line to run the generator every day at midnight:
   ```bash
   0 0 * * * /usr/bin/python3 /path/to/git-wiki-builder
```python

#### GCP Deployment

1. **Set Up a Compute Engine Instance**:
  - Create a new VM instance with a Linux distribution.
  - SSH into your instance.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip git
```python

3. **Install Git Wiki Builder**:
   ```bash
   pip3 install git-wiki-builder
```python

4. **Run the generator**:
   ```bash
   git-wiki-builder
```bash

5. **Automate with Cloud Scheduler (Optional)**:
   Use Google Cloud Scheduler to trigger the wiki generation script at specified intervals.

#### Azure Deployment

1. **Set Up an Azure VM**:
  - Create a new Linux VM in the Azure portal.
  - SSH into your VM.

2. **Install Dependencies**:
   ```bash
   sudo apt update
   sudo apt install python3-pip git
```python

3. **Install Git Wiki Builder**:
   ```bash
   pip3 install git-wiki-builder
```python

4. **Run the generator**:
   ```bash
   git-wiki-builder
```javascript

5. **Set Up Azure Functions (Optional)**:
   Use Azure Functions to automate the wiki generation process based on triggers.

---

## Environment Configuration

### Environment Variables

Ensure the following environment variables are set:

| Variable               | Description                                      | Required |
|------------------------|--------------------------------------------------|----------|
| `GITHUB_TOKEN`         | GitHub personal access token                     | Yes      |
| `GITHUB_REPOSITORY`    | Repository name in the format `owner/repo`      | Yes      |
| `OPENAI_API_KEY`      | OpenAI API key for GPT models                    | No (if using GitHub Models) |
| `ANTHROPIC_API_KEY`   | Anthropic API key for Claude models              | No       |

### Configuration File

Create a `.git-wiki-builder.yml` file in your project root to customize settings:

```yaml
ai:
  provider: "github"  # Options: "openai", "anthropic"
  model: "gpt-4"      # Specify the model to use

output:
  directory: "./wiki-output"  # Local output directory

validation:
  skip: false  # Enable markdown validation
```text

---

## Monitoring and Logging Setup

1. **Enable GitHub Actions Logs**:
  - Monitor the Actions tab in your GitHub repository for logs related to wiki generation.

2. **Use Logging Libraries**:
  - Implement logging in your scripts using Python's built-in `logging` module to capture detailed logs.

3. **Set Up Alerts**:
  - Use monitoring tools like AWS CloudWatch or GCP Stackdriver to set up alerts based on log patterns or errors.

---

## Scaling and Performance Considerations

- **Horizontal Scaling**: If running multiple instances, ensure that each instance has access to the same repository and environment variables.
- **Load Balancing**: Use a load balancer to distribute requests if deploying behind a web server.
- **Caching**: Implement caching strategies for frequently accessed documentation to improve performance.

---

## Security Best Practices

1. **Use Environment Variables**: Store sensitive information like API keys in environment variables instead of hardcoding them.
2. **Limit Token Permissions**: Ensure that the GitHub token has the minimum required permissions.
3. **Regularly Rotate Secrets**: Change API keys and tokens periodically to enhance security.
4. **Monitor Access Logs**: Keep track of access logs for any unauthorized access attempts.

---

## Backup and Disaster Recovery

1. **Regular Backups**:
  - Schedule regular backups of your wiki content using GitHub Actions or cloud provider backup services.

2. **Disaster Recovery Plan**:
  - Document a recovery plan that includes steps to restore the wiki from backups in case of data loss.

3. **Version Control**:
  - Use Git for version control of your documentation to easily revert to previous versions if needed.

---

## CI/CD Deployment

1. **Set Up GitHub Actions**:
   Create a `.github/workflows/wiki.yml` file in your repository:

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
           with:
             fetch-depth: 0
        - uses: actions/setup-python@v4
           with:
             python-version: '3.11'
        - run: pip install git-wiki-builder
        - run: git-wiki-builder
           env:
             GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
             GITHUB_REPOSITORY: ${{ github.repository }}
```python

2. **Triggering the Workflow**:
  - The workflow will trigger on pushes to the specified branches or when manually triggered.

---

## Troubleshooting Deployment Issues

### Common Issues

1. **API Key Not Found**:
```json
   Error: OPENAI_API_KEY environment variable is required for OpenAI
```json
   **Solution**: Ensure the environment variable is set correctly.

2. **GitHub Token Issues**:
```json
   Error: Invalid GitHub token
```text
   **Solution**: Verify the token has the necessary permissions and is not expired.

3. **Repository Not Found**:
```text
   Error: Repository owner/repo not found or no access
```text
   **Solution**: Check the repository name format and ensure you have access.

4. **Wiki Disabled**:
```text
   Warning: Repository wiki may be disabled
```text
   **Solution**: Enable the wiki feature in the repository settings.

5. **Markdown Validation Errors**:
```bash
   Warning: Validation issues for page_name: [errors]
```bash
   **Solution**: Fix the markdown issues or skip validation using `--skip-validation`.

### Debugging Tips

- Use verbose logging for detailed error messages:
  ```bash
  git-wiki-builder --verbose
```bash

- Test locally before pushing changes:
  ```bash
  git-wiki-builder --dry-run --output-dir ./debug-output
```bash

---

By following this deployment documentation, you can successfully set up and maintain Git Wiki Builder in various environments, ensuring a robust and efficient documentation process for your projects.
