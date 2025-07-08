# Known Issues

Welcome to the **Known Issues** section of the Git Wiki Builder FAQ. This page outlines common problems users may encounter while using Git Wiki Builder, along with their potential solutions. If you experience issues not listed here, please consider reaching out through our support channels.

## Table of Contents

- [1. General Issues](#1-general-issues)
- [2. Installation Issues](#2-installation-issues)
- [3. Configuration Issues](#3-configuration-issues)
- [4. Generation Issues](#4-generation-issues)
- [5. Publishing Issues](#5-publishing-issues)
- [6. API and Authentication Issues](#6-api-and-authentication-issues)
- [7. Markdown Validation Issues](#7-markdown-validation-issues)
- [8. Additional Resources](#8-additional-resources)

## 1. General Issues

### 1.1. Documentation Not Found

**Problem:** Users may encounter an error indicating that documentation files (e.g., `README.md`, `docs/`) are not found.

**Solution:**
- Ensure that the documentation files exist in the root directory of your repository.
- Verify the file names and paths for any typos or case sensitivity issues.

### 1.2. Unsupported Project Structure

**Problem:** The tool may not recognize the project structure, leading to incomplete wiki generation.

**Solution:**
- Ensure your project follows a standard structure with a clear `README.md` and organized `docs/` directory.
- Refer to the [Supported Project Types](#supported-project-types) section for guidance.

## 2. Installation Issues

### 2.1. Installation Fails

**Problem:** The installation of Git Wiki Builder fails with an error message.

**Solution:**
- Ensure you are using Python 3.8 or higher. You can check your Python version with:
  ```bash
  python --version
```python
- If you are using a virtual environment, ensure it is activated before running the installation command:
  ```bash
  pip install git-wiki-builder
```python

### 2.2. Dependency Issues

**Problem:** Missing dependencies or version conflicts during installation.

**Solution:**
- Upgrade `pip` and `setuptools`:
  ```bash
  pip install --upgrade pip setuptools
```python
- Check for specific dependency requirements in the [README](README.md).

## 3. Configuration Issues

### 3.1. Invalid Configuration File

**Problem:** The configuration file `.git-wiki-builder.yml` is not recognized or contains errors.

**Solution:**
- Validate your YAML syntax using an online YAML validator.
- Ensure that the configuration file is located in the root directory of your project.

### 3.2. Environment Variables Not Set

**Problem:** Required environment variables are not set, leading to errors during execution.

**Solution:**
- Ensure that the following environment variables are set:
  ```bash
  export GITHUB_TOKEN="your_github_token"
  export GITHUB_REPOSITORY="owner/repo-name"
```bash
- If using OpenAI or Anthropic, set the respective API keys:
  ```bash
  export OPENAI_API_KEY="your_openai_api_key"
  export ANTHROPIC_API_KEY="your_anthropic_api_key"
```bash

## 4. Generation Issues

### 4.1. Wiki Not Generating

**Problem:** The wiki does not generate after running the command.

**Solution:**
- Run the command with the `--verbose` flag to get detailed logs:
  ```bash
  git-wiki-builder --verbose
```bash
- Check if the required files are present and correctly named.

### 4.2. Incomplete Content

**Problem:** The generated wiki content is incomplete or missing sections.

**Solution:**
- Ensure that your project includes all necessary documentation files.
- Review the project structure to ensure it aligns with what Git Wiki Builder expects.

## 5. Publishing Issues

### 5.1. Wiki Not Updating

**Problem:** Changes to the documentation do not reflect in the wiki.

**Solution:**
- Ensure that the GitHub Actions workflow is set up correctly. Check the `.github/workflows/wiki.yml` file for proper configuration.
- Verify that the workflow is triggered on relevant events (e.g., pushes to `main` branch).

### 5.2. Permissions Error

**Problem:** Users may encounter permission errors when trying to publish to the wiki.

**Solution:**
- Ensure that the GitHub token used has the necessary permissions (`repo` and `wiki`).
- Check your repository settings to ensure that the wiki feature is enabled.

## 6. API and Authentication Issues

### 6.1. API Key Not Found

**Problem:** Error indicating that the API key is missing.

**Solution:**
- Ensure that the `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` environment variable is set if using those AI providers.

### 6.2. Invalid GitHub Token

**Problem:** The GitHub token is invalid or expired.

**Solution:**
- Generate a new GitHub token with the necessary permissions and update the environment variable.

## 7. Markdown Validation Issues

### 7.1. Validation Errors

**Problem:** Errors related to markdown formatting during validation.

**Solution:**
- Review the error messages for specific issues.
- Use a markdown linter or validator to check your markdown files for errors.

### 7.2. Skipping Validation

**Problem:** Users may want to skip markdown validation temporarily.

**Solution:**
- Use the `--skip-validation` flag when running the command:
  ```bash
  git-wiki-builder --skip-validation
```bash

## 8. Additional Resources

- 📚 [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki)
- 🐛 [Report Issues](https://github.com/example/git-wiki-builder/issues)
- 💬 [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)
- 📧 [Email Support](mailto:support@example.com)

---

If you encounter issues not covered in this document, please feel free to reach out for assistance. Your feedback helps us improve Git Wiki Builder for everyone!
