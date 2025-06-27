# Known Issues

Welcome to the **Known Issues** page for the **Git Wiki Builder** project. This document outlines common problems users may encounter while using Git Wiki Builder, along with potential solutions and workarounds. We aim to provide clarity and assistance to enhance your experience with our tool.

## Table of Contents

- [1. General Issues](#1-general-issues)
- [2. Installation Problems](#2-installation-problems)
- [3. Configuration Issues](#3-configuration-issues)
- [4. Generation Errors](#4-generation-errors)
- [5. GitHub Actions Failures](#5-github-actions-failures)
- [6. API Key Issues](#6-api-key-issues)
- [7. Markdown Validation Errors](#7-markdown-validation-errors)
- [8. Contact and Support](#8-contact-and-support)

## 1. General Issues

### Issue: Documentation Not Generated

**Description**: Users may find that the wiki documentation is not generated as expected.

**Solution**:
- Ensure that your project contains a `README.md` file in the root directory.
- Verify that the necessary directories (`docs/`, `src/`, etc.) exist and contain relevant files.
- Check the output logs for any error messages during the generation process.

### Issue: Incomplete Documentation

**Description**: Some sections of the generated wiki may be missing or incomplete.

**Solution**:
- Review the content of your `README.md` and other documentation files to ensure they are comprehensive.
- Use custom prompts to guide the AI in generating more specific content. Refer to the [Custom Prompts](#custom-prompts) section in the documentation for guidance.

## 2. Installation Problems

### Issue: Installation Fails

**Description**: Users may encounter errors when trying to install Git Wiki Builder.

**Solution**:
- Ensure you have Python 3.8 or higher installed. You can check your Python version with:
  ```bash
  python --version
```python
- If using `pip`, ensure it is up to date:
  ```bash
  pip install --upgrade pip
```python
- Try reinstalling Git Wiki Builder:
  ```bash
  pip uninstall git-wiki-builder
  pip install git-wiki-builder
```python

## 3. Configuration Issues

### Issue: Configuration File Not Recognized

**Description**: The custom configuration file is not being recognized.

**Solution**:
- Ensure the configuration file is named `.git-wiki-builder.yml` and is located in the root of your project.
- Validate the YAML syntax in your configuration file. You can use online YAML validators to check for errors.

### Issue: Environment Variables Not Set

**Description**: Required environment variables are not set, leading to errors.

**Solution**:
- Make sure to export the necessary environment variables before running the command:
  ```bash
  export GITHUB_TOKEN="your-github-token"
  export GITHUB_REPOSITORY="owner/repo-name"
```bash
- You can also set these variables in your CI/CD environment if using GitHub Actions.

## 4. Generation Errors

### Issue: AI Generation Fails

**Description**: The AI fails to generate documentation due to various reasons.

**Solution**:
- Check the logs for specific error messages related to the AI provider.
- Ensure that the AI provider is correctly specified in your configuration file.
- If using OpenAI or Anthropic, ensure that the respective API keys are valid and have the necessary permissions.

## 5. GitHub Actions Failures

### Issue: Workflow Fails to Trigger

**Description**: The GitHub Actions workflow does not run as expected.

**Solution**:
- Ensure that the workflow file is correctly set up in `.github/workflows/wiki.yml`.
- Verify that the `on` triggers are correctly configured to respond to changes in the specified branches and paths.
- Check the Actions tab in your GitHub repository for any failed runs and review the logs for errors.

### Issue: Permissions Error

**Description**: The workflow encounters permission issues when trying to write to the wiki.

**Solution**:
- Ensure that the GitHub token used in the workflow has `repo` and `wiki` permissions.
- Check the repository settings to confirm that the wiki feature is enabled.

## 6. API Key Issues

### Issue: Invalid API Key

**Description**: Users may receive errors indicating that the API key is invalid.

**Solution**:
- Double-check that the API key is correctly set in your environment variables.
- Ensure that the API key has not expired or been revoked.
- If using OpenAI or Anthropic, verify that the key has the necessary permissions for the requested operations.

## 7. Markdown Validation Errors

### Issue: Markdown Validation Fails

**Description**: The generated markdown fails validation checks.

**Solution**:
- Review the validation errors provided in the logs. Common issues include:
  - Unclosed tags
  - Incorrect syntax
- If necessary, skip validation by using the `--skip-validation` flag during generation.

## 8. Contact and Support

If you continue to experience issues or have questions not covered in this document, please reach out for support:

- **GitHub Issues**: [Report Issues](https://github.com/example/git-wiki-builder/issues)
- **GitHub Discussions**: [Join the Discussion](https://github.com/example/git-wiki-builder/discussions)
- **Email Support**: [support@example.com](mailto:support@example.com)

---

This **Known Issues** document aims to assist you in troubleshooting common problems with Git Wiki Builder. For more detailed information, please refer to the [Full Documentation](https://github.com/example/git-wiki-builder/wiki). Thank you for using Git Wiki Builder!
