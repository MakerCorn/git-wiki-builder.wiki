# Migration Guide for Git Wiki Builder

Welcome to the **Migration Guide** for the **Git Wiki Builder**. This document provides comprehensive instructions for users transitioning from previous versions of Git Wiki Builder or other documentation systems to the latest version. It covers key changes, migration steps, and troubleshooting tips to ensure a smooth transition.

## Table of Contents

- [1. Overview](#1-overview)
- [2. Key Changes](#2-key-changes)
- [3. Migration Steps](#3-migration-steps)
  - [3.1. Preparing for Migration](#31-preparing-for-migration)
  - [3.2. Updating Configuration Files](#32-updating-configuration-files)
  - [3.3. Running Migration Commands](#33-running-migration-commands)
- [4. Common Migration Issues](#4-common-migration-issues)
- [5. Additional Resources](#5-additional-resources)

## 1. Overview

The Git Wiki Builder is an AI-powered tool designed to automate the creation of GitHub wikis from your project documentation. As the tool evolves, certain features and configurations may change, necessitating a migration process for existing users. This guide will help you navigate these changes effectively.

## 2. Key Changes

Before migrating, it's essential to understand the key changes in the latest version of Git Wiki Builder:

- **Configuration File Format**: The configuration file format has been updated to enhance flexibility and usability.
- **AI Provider Options**: New AI providers have been added, allowing for more customization in content generation.
- **Command Line Interface (CLI) Enhancements**: The CLI has been improved for better usability and additional options.
- **Markdown Validation**: Enhanced markdown validation features to ensure high-quality documentation.

## 3. Migration Steps

### 3.1. Preparing for Migration

1. **Backup Your Current Configuration**: Before making any changes, back up your existing configuration files and any generated wiki content.
   
   ```bash
   cp .git-wiki-builder.yml .git-wiki-builder.yml.bak
```bash

2. **Review Release Notes**: Check the [Changelog](https://github.com/example/git-wiki-builder/releases) for detailed information on changes and deprecated features.

### 3.2. Updating Configuration Files

The configuration file `.git-wiki-builder.yml` may require updates to align with the new format. Here’s an example of the updated structure:

```yaml

# Updated AI Configuration

ai:
  provider: "github"  # Options: "github", "openai", "anthropic"
  model: "gpt-4"      # Specify the model to use

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_reference"]
  "Development": ["contributing", "setup"]

# Validation Settings

validation:
  skip: false  # Set to true to skip markdown validation
```bash

### 3.3. Running Migration Commands

After updating your configuration, run the following command to generate the wiki with the new settings:

```bash
git-wiki-builder --config-file .git-wiki-builder.yml
```bash

If you want to test the changes without publishing, use the `--dry-run` option:

```bash
git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

## 4. Common Migration Issues

### Issue 1: Configuration File Errors

**Error Message**: `Invalid configuration file format`

**Solution**: Ensure your `.git-wiki-builder.yml` follows the new structure outlined in the [Configuration Documentation](https://github.com/example/git-wiki-builder/wiki/Configuration).

### Issue 2: AI Provider Not Found

**Error Message**: `AI provider not recognized`

**Solution**: Verify that you have specified a valid AI provider in your configuration file. Refer to the [AI Providers Documentation](https://github.com/example/git-wiki-builder/wiki/AI-Providers) for supported options.

### Issue 3: Markdown Validation Failures

**Error Message**: `Markdown validation errors detected`

**Solution**: Review the validation output to identify issues in your markdown files. You can temporarily skip validation by setting `skip: true` in your configuration file.

## 5. Additional Resources

- [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [Changelog](https://github.com/example/git-wiki-builder/releases)
- [Configuration Guide](https://github.com/example/git-wiki-builder/wiki/Configuration)
- [AI Providers](https://github.com/example/git-wiki-builder/wiki/AI-Providers)

---

By following this migration guide, you should be able to transition smoothly to the latest version of Git Wiki Builder. If you encounter any issues not covered here, please refer to the additional resources or reach out for support. Happy documenting!
