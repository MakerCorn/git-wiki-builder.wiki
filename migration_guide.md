# Migration Guide

Welcome to the **Migration Guide** for the **git-wiki-builder** project. This document provides comprehensive instructions and best practices for migrating your existing documentation to the Git Wiki Builder framework. Whether you are transitioning from a different documentation system or upgrading from an earlier version of Git Wiki Builder, this guide will help you navigate the process smoothly.

## Table of Contents

- [1. Overview](#1-overview)
- [2. Prerequisites](#2-prerequisites)
- [3. Migration Steps](#3-migration-steps)
  - [3.1. Backup Your Existing Documentation](#31-backup-your-existing-documentation)
  - [3.2. Install Git Wiki Builder](#32-install-git-wiki-builder)
  - [3.3. Configure Your Project](#33-configure-your-project)
  - [3.4. Generate Wiki Documentation](#34-generate-wiki-documentation)
  - [3.5. Review and Customize](#35-review-and-customize)
- [4. Troubleshooting](#4-troubleshooting)
- [5. Additional Resources](#5-additional-resources)

## 1. Overview

The **git-wiki-builder** is designed to simplify the process of creating and maintaining documentation for your projects. This migration guide will assist you in moving your existing documentation into the Git Wiki Builder framework, ensuring that you can take full advantage of its AI-powered features and automated updates.

## 2. Prerequisites

Before you begin the migration process, ensure that you have the following:

- Access to your existing documentation files (e.g., README.md, docs/).
- A GitHub repository where you want to set up the Git Wiki.
- Basic knowledge of Git and command-line operations.

## 3. Migration Steps

### 3.1. Backup Your Existing Documentation

Before making any changes, it is crucial to back up your existing documentation. You can do this by creating a copy of your documentation files in a separate directory.

```bash
mkdir -p ~/backup-docs
cp -r /path/to/your/docs/* ~/backup-docs/
```python

### 3.2. Install Git Wiki Builder

If you haven't already installed Git Wiki Builder, you can do so using pip. Run the following command in your terminal:

```bash
pip install git-wiki-builder
```python

### 3.3. Configure Your Project

Create a configuration file named `.git-wiki-builder.yml` in the root of your project. This file will define how Git Wiki Builder should process your documentation.

```yaml

# .git-wiki-builder.yml

ai:
  provider: "github"      # Use GitHub's AI models
  model: "gpt-4o-mini"    # Fast and efficient model

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

# Validation

validation:
  skip: false  # Enable markdown validation
```bash

### 3.4. Generate Wiki Documentation

Once your configuration is set up, you can generate the wiki documentation. Run the following command in your project root:

```bash
git-wiki-builder
```bash

This command will analyze your project files and create a structured GitHub Wiki based on your configuration.

### 3.5. Review and Customize

After the generation process is complete, review the generated wiki documentation. You may want to customize certain sections or add additional content. To do this, simply edit the markdown files in the generated wiki directory.

## 4. Troubleshooting

If you encounter issues during the migration process, consider the following troubleshooting tips:

- **No README file found**: Ensure that your README.md file is located in the root of your project.
- **Invalid GitHub token**: Check that your GitHub token has the necessary permissions for writing to the wiki.
- **Wiki generation failed**: Verify that your repository is public if you are using GitHub's free AI models, or configure an alternative AI provider with an API key.

For detailed error messages, run the command with verbose logging:

```bash
git-wiki-builder --verbose
```bash

## 5. Additional Resources

For more information on using Git Wiki Builder, refer to the following resources:

- [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [GitHub Issues](https://github.com/example/git-wiki-builder/issues) - Report any issues you encounter.
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) - Join the community for support and suggestions.

---

By following this migration guide, you should be able to successfully transition your existing documentation to the Git Wiki Builder framework. Enjoy the benefits of automated, AI-powered documentation generation!
