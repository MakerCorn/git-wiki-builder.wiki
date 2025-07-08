# First Steps with Git Wiki Builder

Welcome to the **First Steps** guide for **Git Wiki Builder**! This section will help you get started with generating your own GitHub Wiki documentation using our AI-powered tool. Follow the steps below to set up your project and create a comprehensive wiki effortlessly.

## Table of Contents

- [1. Overview](#1-overview)
- [2. Prerequisites](#2-prerequisites)
- [3. Installation](#3-installation)
- [4. Quick Setup](#4-quick-setup)
- [5. Generating Your First Wiki](#5-generating-your-first-wiki)
- [6. Customizing Your Wiki](#6-customizing-your-wiki)
- [7. Troubleshooting](#7-troubleshooting)
- [8. Additional Resources](#8-additional-resources)

## 1. Overview

**Git Wiki Builder** is designed to simplify the process of creating and maintaining documentation for your projects. By leveraging AI, it transforms your existing README files and project structure into a well-organized GitHub Wiki. This guide will walk you through the initial steps to get your wiki up and running.

## 2. Prerequisites

Before you begin, ensure you have the following:

- A GitHub account
- A repository where you want to enable the wiki
- Basic knowledge of using the command line
- Python 3.8 or higher installed on your machine

## 3. Installation

To install Git Wiki Builder, you can use pip, the Python package manager. Open your terminal and run:

```bash
pip install git-wiki-builder
```python

This command will download and install the latest version of Git Wiki Builder.

## 4. Quick Setup

### Option 1: One-Command Setup

For a quick and easy setup, you can run the following command in your repository root:

```bash
curl -sSL https://raw.githubusercontent.com/example/git-wiki-builder/main/setup-wiki.sh | bash
```bash

This script will automatically create the necessary GitHub Actions workflow and set up default configurations.

### Option 2: Manual Setup

If you prefer to set up manually, follow these steps:

1. **Create the Workflow Directory**:
   ```bash
   mkdir -p .github/workflows
```bash

2. **Create the Workflow File**:
   Create a file named `.github/workflows/wiki.yml` and add the following content:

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

3. **Enable Wiki in Your Repository**:
  - Go to your repository on GitHub.
  - Navigate to **Settings** → **Features**.
  - Ensure the **Wikis** option is checked.

4. **Commit and Push Your Changes**:
   ```bash
   git add .github/workflows/wiki.yml
   git commit -m "Add automated wiki generation"
   git push
```bash

## 5. Generating Your First Wiki

Once your setup is complete, you can generate your first wiki by simply pushing changes to your repository. The GitHub Actions workflow will automatically trigger and generate the wiki based on your README and other documentation files.

1. **Make Changes**: Edit your `README.md` or add documentation files in the `docs/` or `src/` directories.
2. **Push Changes**:
   ```bash
   git add README.md
   git commit -m "Update README for wiki generation"
   git push
```bash

3. **Access Your Wiki**: After the workflow completes, visit your wiki at:
```yaml
   https://github.com/yourusername/yourrepo/wiki
```yaml

## 6. Customizing Your Wiki

You can customize the generated wiki by creating a configuration file named `.git-wiki-builder.yml` in your repository root. Here’s an example configuration:

```yaml

# AI Configuration

ai:
  provider: "github"      # Options: "github", "openai", "anthropic"
  model: "gpt-4o-mini"    # Fast and efficient model

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

# Validation

validation:
  skip: false  # Enable markdown validation
```yaml

### Custom Prompts

You can also create custom prompts to guide the AI in generating specific content. Create a file named `custom-prompts.yml`:

```yaml
home: |
  Create a welcoming home page for {project_name}.
  Highlight: {key_features}
  Make it beginner-friendly and engaging.

api_reference: |
  Document the API for {project_name}.
  Include authentication, endpoints, and examples.
```json

Use this file in your configuration:

```yaml
prompt:
  file: "./custom-prompts.yml"
```json

## 7. Troubleshooting

### Common Issues

- **Wiki Not Generating**: Ensure that the GitHub Actions workflow is enabled and that the wiki feature is activated in your repository settings.
- **API Key Issues**: If using an external AI provider, ensure that your API keys are set correctly in your environment variables.
- **Markdown Validation Errors**: Check the generated markdown files for any formatting issues. You can skip validation by setting `skip: true` in your configuration.

### Debugging Tips

- Use the `--dry-run` option to test the generation locally without publishing:
  ```bash
  git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

- Enable verbose logging for more detailed output:
  ```bash
  git-wiki-builder --verbose
```bash

## 8. Additional Resources

- [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Markdown Guide](https://www.markdownguide.org/)

---

Congratulations! You are now ready to start using Git Wiki Builder to generate and maintain your project documentation. If you have any questions or need further assistance, feel free to reach out through our [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues). Happy documenting!
