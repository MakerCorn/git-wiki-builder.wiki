# Known Issues - Git Wiki Builder FAQ

Welcome to the **Known Issues** section of the Git Wiki Builder FAQ. This page aims to provide transparency regarding common problems users may encounter while using Git Wiki Builder, along with potential workarounds and solutions.

## Table of Contents

- [1. General Issues](#1-general-issues)
- [2. Installation Issues](#2-installation-issues)
- [3. Configuration Issues](#3-configuration-issues)
- [4. Generation Issues](#4-generation-issues)
- [5. Publishing Issues](#5-publishing-issues)
- [6. API and AI Provider Issues](#6-api-and-ai-provider-issues)
- [7. Markdown Validation Issues](#7-markdown-validation-issues)
- [8. Getting Help](#8-getting-help)

## 1. General Issues

### Issue: Documentation Not Generated

**Description:** Sometimes, users find that the documentation is not generated as expected.

**Potential Causes:**
- Insufficient permissions on the GitHub repository.
- Missing required files (e.g., `README.md`).

**Workaround/Solution:**
- Ensure that your repository is public or that you have the correct permissions set for private repositories.
- Verify that the `README.md` file exists in the root directory of your project.

## 2. Installation Issues

### Issue: Installation Fails

**Description:** Users may encounter errors during the installation of Git Wiki Builder.

**Potential Causes:**
- Incompatible Python version.
- Missing dependencies.

**Workaround/Solution:**
- Ensure you are using Python 3.8 or higher. You can check your Python version with:
  ```bash
  python --version
```python
- If you encounter missing dependencies, try reinstalling with:
  ```bash
  pip install --upgrade git-wiki-builder
```python

## 3. Configuration Issues

### Issue: Configuration File Not Recognized

**Description:** The custom configuration file is not being recognized by Git Wiki Builder.

**Potential Causes:**
- Incorrect file path or name.

**Workaround/Solution:**
- Ensure that the configuration file is named `.git-wiki-builder.yml` and is located in the root directory of your project. You can specify a different file using the `--config-file` option:
  ```bash
  git-wiki-builder --config-file ./path/to/your-config.yml
```bash

## 4. Generation Issues

### Issue: Incomplete Documentation Generated

**Description:** The generated documentation is missing sections or content.

**Potential Causes:**
- Lack of relevant files or content in the repository.
- AI model limitations.

**Workaround/Solution:**
- Ensure your project includes all relevant documentation files (e.g., `docs/`, `src/`).
- Review the content of your README and other documentation files to ensure they are comprehensive.

## 5. Publishing Issues

### Issue: Wiki Not Updating

**Description:** Changes made in the repository do not reflect in the GitHub Wiki.

**Potential Causes:**
- GitHub Actions workflow not triggered.
- Errors in the workflow configuration.

**Workaround/Solution:**
- Check the Actions tab in your GitHub repository to see if the workflow ran successfully.
- Review the workflow configuration file (`.github/workflows/wiki.yml`) for any errors.

## 6. API and AI Provider Issues

### Issue: API Key Errors

**Description:** Users may encounter errors related to API keys when using external AI providers.

**Potential Causes:**
- Missing or incorrect API keys.

**Workaround/Solution:**
- Ensure that the API keys for OpenAI or Anthropic are set correctly in your environment variables:
  ```bash
  export OPENAI_API_KEY="your-openai-api-key"
  export ANTHROPIC_API_KEY="your-anthropic-api-key"
```bash

## 7. Markdown Validation Issues

### Issue: Markdown Validation Errors

**Description:** Users may receive warnings about markdown validation errors during the generation process.

**Potential Causes:**
- Improper markdown formatting in the source files.

**Workaround/Solution:**
- Review the markdown files for formatting issues. You can skip validation by using the `--skip-validation` option if necessary:
  ```bash
  git-wiki-builder --skip-validation
```bash

## 8. Getting Help

If you encounter issues not covered in this document, consider the following resources:

- **Documentation Wiki:** [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- **Report Issues:** [GitHub Issues](https://github.com/example/git-wiki-builder/issues)
- **Community Support:** [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)
- **Contact Support:** [Email Support](mailto:support@example.com)

---

This page is designed to help you troubleshoot common issues with Git Wiki Builder. For further assistance, please refer to the resources listed above or reach out to the community. Happy documenting!
