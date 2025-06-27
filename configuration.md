# Git Wiki Builder Configuration Documentation

**AI-powered GitHub Wiki generator that automatically creates comprehensive documentation for your projects.**

## Table of Contents

- [Overview](#overview)
- [Configuration Options](#configuration-options)
- [Configuration File Examples](#configuration-file-examples)
- [Environment Variable Setup](#environment-variable-setup)
- [Default Values and Recommended Settings](#default-values-and-recommended-settings)
- [Configuration File Locations](#configuration-file-locations)
- [Different Environments](#different-environments)
- [Security Considerations](#security-considerations)
- [Validation and Testing Steps](#validation-and-testing-steps)
- [Troubleshooting Configuration Issues](#troubleshooting-configuration-issues)
- [Related Sections](#related-sections)

## Overview

Git Wiki Builder automates the creation of GitHub Wikis by analyzing your project files and generating structured documentation. This documentation can be customized through configuration files and environment variables, allowing for flexibility in different environments.

## Configuration Options

The configuration for Git Wiki Builder can be specified in a YAML file named `.git-wiki-builder.yml`. Below are the main configuration options available:

### AI Configuration

- **provider**: The AI provider to use for content generation.
  - Options: `github`, `openai`, `anthropic`
  - **Default**: `github` (free for public repos)
  
- **model**: The specific AI model to use.
  - **Default**: `gpt-4o-mini` (for GitHub provider)

### Wiki Structure

- **wiki_structure**: Defines the structure of the generated wiki.
  - Example:
    ```yaml
    wiki_structure:
      "Home": ["overview", "quick_start"]
      "Documentation": ["user_guide", "api_docs"]
```json

### Validation

- **validation**: Controls markdown validation.
  - **skip**: Set to `true` to skip validation.
  - **Default**: `false`

### Custom Prompts

- **prompt**: Path to a custom prompts file.
  - Example:
    ```yaml
    prompt:
      file: "./custom-prompts.yml"
```yaml

## Configuration File Examples

### Basic Configuration

```yaml
ai:
  provider: "github"
  model: "gpt-4o-mini"

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]

validation:
  skip: false
```json

### Advanced Configuration with Custom Prompts

```yaml
ai:
  provider: "openai"
  model: "gpt-4"

wiki_structure:
  "Home": ["overview", "features"]
  "Documentation": ["user_guide", "api_docs"]
  "Support": ["faq", "troubleshooting"]

validation:
  skip: false

prompt:
  file: "./custom-prompts.yml"
```json

## Environment Variable Setup

Environment variables are essential for configuring Git Wiki Builder, especially when using AI providers that require API keys. Below are the required environment variables:

| Variable                | Description                                          | Required |
|-------------------------|------------------------------------------------------|----------|
| `GITHUB_TOKEN`          | GitHub token for accessing the repository            | Yes      |
| `GITHUB_REPOSITORY`     | Repository name in the format `owner/repo`          | Yes      |
| `OPENAI_API_KEY`       | OpenAI API key (if using OpenAI provider)           | Yes (if using OpenAI) |
| `ANTHROPIC_API_KEY`    | Anthropic API key (if using Anthropic provider)     | Yes (if using Anthropic) |

### Setting Environment Variables

You can set environment variables in your terminal or CI/CD environment:

```bash
export GITHUB_TOKEN="your-github-token"
export GITHUB_REPOSITORY="username/repo-name"
export OPENAI_API_KEY="your-openai-api-key"  # if using OpenAI
export ANTHROPIC_API_KEY="your-anthropic-api-key"  # if using Anthropic
```bash

## Default Values and Recommended Settings

### Default Values

- **AI Provider**: `github`
- **Model**: `gpt-4o-mini`
- **Validation**: `false` (skip validation)

### Recommended Settings

- For public repositories, use the default GitHub AI provider.
- For private repositories or specific needs, consider using OpenAI or Anthropic with their respective API keys.

## Configuration File Locations

The configuration file should be placed in the root of your project directory, named `.git-wiki-builder.yml`. This allows Git Wiki Builder to automatically detect and utilize the configuration when generating the wiki.

## Different Environments

### Development

- Use local testing with `--dry-run` to validate configurations without publishing.
- Set environment variables locally for testing.

### Staging

- Use a separate GitHub repository or branch for staging.
- Ensure that the staging environment has the same configuration file and environment variables as production.

### Production

- Ensure that all environment variables are set correctly and securely.
- Use GitHub Actions for automated wiki generation on code changes.

## Security Considerations

- **API Keys**: Never hard-code API keys in your configuration files. Use environment variables instead.
- **Token Permissions**: Ensure that the GitHub token has the minimum required permissions (e.g., `repo`, `wiki`).
- **Access Control**: Limit access to the repository and its settings to trusted contributors only.

## Validation and Testing Steps

1. **Local Testing**: Use the following command to test your configuration locally:
   ```bash
   git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

2. **Verbose Logging**: Enable verbose logging for debugging:
   ```bash
   git-wiki-builder --verbose
```bash

3. **Check Output**: Review the generated files in the specified output directory to ensure correctness.

## Troubleshooting Configuration Issues

### Common Issues

1. **Missing Environment Variables**:
  - Ensure all required environment variables are set. Check for typos.

2. **Invalid GitHub Token**:
  - Verify that the token has the correct permissions and is not expired.

3. **Wiki Not Generating**:
  - Check if the wiki feature is enabled in the repository settings.

4. **Validation Errors**:
  - If markdown validation fails, review the generated markdown files for errors.

### Debugging Steps

- Use the `--verbose` flag to get detailed logs during execution.
- Test configurations locally with `--dry-run` to identify issues before pushing changes.

## Related Sections

- [Quick Start Guide](#quick-start)
- [Command Line Options](#command-line-options)
- [GitHub Actions Integration](#github-actions-integration)
- [Custom Prompts](#custom-prompts)
- [Support & Resources](#support--resources)

---

This documentation provides a comprehensive overview of configuring Git Wiki Builder. For further assistance, refer to the related sections or reach out to the community for support.
