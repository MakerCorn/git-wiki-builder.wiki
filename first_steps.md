# First Steps with Git Wiki Builder

Welcome to the **First Steps** guide for Git Wiki Builder! This section will help you quickly set up and start using Git Wiki Builder to generate your GitHub Wiki documentation effortlessly.

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
- [Quick Setup](#quick-setup)
- [Configuration](#configuration)
- [Generating Your Wiki](#generating-your-wiki)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [Resources](#resources)

## Introduction

Git Wiki Builder is an AI-powered tool that transforms your project's README, documentation files, and code structure into a well-organized GitHub Wiki. This guide will walk you through the initial steps to get started with Git Wiki Builder.

## Installation

To begin using Git Wiki Builder, you need to install it. Follow the steps below to install the package via PyPI:

### Using pip

```bash
pip install git-wiki-builder
```python

### From Source (Optional)

If you prefer to install from source, clone the repository and install it:

```bash
git clone https://github.com/example/git-wiki-builder.git
cd git-wiki-builder
pip install -e .
```python

## Quick Setup

The quickest way to set up Git Wiki Builder is to use the one-command setup script. This will create the necessary files and configurations automatically.

### One-Command Setup

Run the following command in your repository root:

```bash
curl -sSL https://raw.githubusercontent.com/example/git-wiki-builder/main/setup-wiki.sh | bash
```bash

This script will:
- Create the GitHub Actions workflow
- Set up default configuration
- Update your `.gitignore`
- Provide next steps for you to follow

### Manual Setup (If Needed)

If you prefer to set up manually, follow these steps:

1. **Create the Workflow Directory**:
   ```bash
   mkdir -p .github/workflows
```bash

2. **Create the Workflow File**: Add the following YAML configuration to `.github/workflows/wiki.yml`:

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
  - Navigate to your repository on GitHub.
  - Go to **Settings** → **Features** → Check the box for **Wikis**.

4. **Commit and Push Your Changes**:
   ```bash
   git add .github/workflows/wiki.yml
   git commit -m "Add automated wiki generation"
   git push
```bash

## Configuration

Git Wiki Builder works with sensible defaults, but you can customize its behavior by creating a configuration file named `.git-wiki-builder.yml` in your project root. Here’s an example configuration:

```yaml

# AI Configuration

ai:
  provider: "github"      # Options: "github", "openai", "anthropic"
  model: "gpt-4o-mini"    # Fast and efficient model

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Support": ["faq", "troubleshooting"]

# Validation

validation:
  skip: false  # Enable markdown validation
```bash

## Generating Your Wiki

Once you have everything set up, you can generate your wiki documentation. Simply run:

```bash
git-wiki-builder
```bash

This command will analyze your project and create a comprehensive wiki based on the content found in your README, documentation files, and source code.

### Previewing Locally

Before pushing to GitHub, you can preview the generated wiki locally:

```bash
git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

This command will generate the wiki files in the specified output directory without publishing them.

## Troubleshooting

If you encounter issues while setting up or generating your wiki, here are some common problems and their solutions:

### Common Issues

- **"No README file found"**: Ensure that you have a `README.md` file in your repository root.
- **"Repository not found"**: Check your repository permissions and ensure the `GITHUB_TOKEN` has the necessary access.
- **"Wiki generation failed"**: Verify that your repository is public (required for free GitHub Models) or configure an alternative AI provider with an API key.

### Debugging Tips

- Enable verbose logging for more detailed output:
  ```bash
  git-wiki-builder --verbose
```bash

- Use the dry-run option to test without publishing:
  ```bash
  git-wiki-builder --dry-run
```bash

## Next Steps

Now that you have your Git Wiki Builder set up, consider the following steps:

1. **Customize Your Configuration**: Tailor the `.git-wiki-builder.yml` file to better suit your project needs.
2. **Enhance Your Documentation**: Improve your README and other documentation files to generate better wiki content.
3. **Automate Updates**: Set up additional triggers or schedules for automatic wiki updates.

## Resources

- [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Markdown Guide](https://www.markdownguide.org/)

---

With these steps, you are now ready to leverage Git Wiki Builder to create and maintain comprehensive documentation for your projects. Enjoy documenting!
