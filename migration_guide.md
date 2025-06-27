# Migration Guide for Git Wiki Builder

Welcome to the **Migration Guide** for the **Git Wiki Builder**! This document provides comprehensive instructions for users who are migrating from previous versions of Git Wiki Builder or transitioning from other documentation solutions to Git Wiki Builder.

## Table of Contents

- [Introduction](#introduction)
- [Key Changes](#key-changes)
- [Migration Steps](#migration-steps)
  - [Step 1: Backup Your Existing Documentation](#step-1-backup-your-existing-documentation)
  - [Step 2: Install the Latest Version](#step-2-install-the-latest-version)
  - [Step 3: Update Configuration Files](#step-3-update-configuration-files)
  - [Step 4: Review and Adjust Custom Prompts](#step-4-review-and-adjust-custom-prompts)
  - [Step 5: Test the Migration](#step-5-test-the-migration)
- [Troubleshooting](#troubleshooting)
- [Additional Resources](#additional-resources)

## Introduction

The Git Wiki Builder is designed to simplify the process of creating and maintaining documentation for your projects. As we evolve, there may be significant changes in features, configurations, or workflows that require users to adapt their existing setups. This migration guide aims to facilitate a smooth transition to the latest version of Git Wiki Builder.

## Key Changes

Before proceeding with the migration, it's essential to understand the key changes introduced in the latest version:

- **Enhanced AI Capabilities**: Improved integration with AI providers for better content generation.
- **Configuration File Updates**: New structure for `.git-wiki-builder.yml` to support additional features.
- **New Command Line Options**: Additional options for customization and control over the documentation generation process.
- **Improved Markdown Validation**: More robust validation checks to ensure high-quality output.

## Migration Steps

### Step 1: Backup Your Existing Documentation

Before making any changes, ensure you have a backup of your existing documentation and configuration files. You can do this by copying your repository to a safe location:

```bash
cp -r your-repo your-repo-backup
```python

### Step 2: Install the Latest Version

To migrate to the latest version of Git Wiki Builder, you need to install or upgrade the package. Run the following command:

```bash
pip install --upgrade git-wiki-builder
```python

### Step 3: Update Configuration Files

The configuration file format may have changed. Create or update your `.git-wiki-builder.yml` file in the root of your project. Here’s an example of the new structure:

```yaml

# .git-wiki-builder.yml

ai:
  provider: "github"  # Options: "github", "openai", "anthropic"
  model: "gpt-4"      # Specify the AI model to use

output:
  directory: "./wiki-output"  # Local output directory for generated wiki

validation:
  skip: false  # Enable or disable markdown validation

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Support": ["faq", "troubleshooting"]
```json

### Step 4: Review and Adjust Custom Prompts

If you have been using custom prompts, review and update them to align with the new features. Create or modify your `custom-prompts.yml` file:

```yaml
home: |
  Create an engaging home page for {project_name}.
  Highlight: {key_features}
  Make it beginner-friendly and engaging.

installation: |
  Write clear installation instructions for {project_name}.
```bash

### Step 5: Test the Migration

After completing the above steps, test the migration by generating the wiki documentation:

```bash
git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

Review the output in the `wiki-preview` directory to ensure everything is generated correctly. If you encounter issues, refer to the troubleshooting section below.

## Troubleshooting

If you experience any issues during the migration, consider the following common problems:

1. **Configuration Errors**: Ensure your `.git-wiki-builder.yml` file is correctly formatted and adheres to the new structure.
2. **AI Provider Issues**: Verify that you have the necessary API keys and permissions set for the selected AI provider.
3. **Markdown Validation Failures**: If markdown validation fails, check the output for specific errors and adjust your documentation accordingly.

## Additional Resources

For further assistance and resources, refer to the following:

- [Official Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [GitHub Issues](https://github.com/example/git-wiki-builder/issues) for reporting bugs or requesting features.
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) for community support and sharing experiences.

---

By following this migration guide, you should be able to transition smoothly to the latest version of Git Wiki Builder and take advantage of its enhanced features for generating comprehensive documentation. Happy documenting!
