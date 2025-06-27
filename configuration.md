# Git Wiki Builder Configuration Documentation

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for your projects by generating a well-structured GitHub Wiki. This document provides detailed configuration options, environment variable setups, and troubleshooting steps to ensure a smooth experience.

## Table of Contents

- [Configuration Overview](#configuration-overview)
- [Configuration File Options](#configuration-file-options)
- [Environment Variables](#environment-variables)
- [Default Values and Recommended Settings](#default-values-and-recommended-settings)
- [Configuration File Locations](#configuration-file-locations)
- [Different Environments](#different-environments)
- [Security Considerations](#security-considerations)
- [Validation and Testing Steps](#validation-and-testing-steps)
- [Troubleshooting Configuration Issues](#troubleshooting-configuration-issues)
- [Related Sections](#related-sections)

## Configuration Overview

Git Wiki Builder uses a configuration file to customize its behavior. The default configuration works out-of-the-box, but you can modify it to suit your project's specific needs.

### Configuration File Format

The configuration file is written in YAML format and typically named `.git-wiki-builder.yml`. Below is a sample structure:

```yaml

# .git-wiki-builder.yml

ai:
  provider: "github"      # AI provider (options: github, openai, anthropic)
  model: "gpt-4o-mini"    # AI model to use

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

validation:
  skip: false  # Enable markdown validation
```json

## Configuration File Options

### AI Configuration

- **provider**: Specifies the AI provider to use.
  - Options: `github`, `openai`, `anthropic`
  - Default: `github`
  
- **model**: Defines the specific AI model to use.
  - Default: `gpt-4o-mini` (for GitHub provider)

### Custom Wiki Structure

- **wiki_structure**: Allows you to define the sections of the wiki.
  - Example:
    ```yaml
    wiki_structure:
      "Home": ["overview", "quick_start"]
      "Documentation": ["user_guide", "api_docs"]
      "Development": ["contributing", "setup"]
```json

### Validation Settings

- **validation**: Controls markdown validation.
  - **skip**: Set to `true` to skip validation, `false` to enable it.
  - Default: `false`

## Environment Variables

To run Git Wiki Builder effectively, you need to set up several environment variables. Below is the list of required and optional variables:

| Variable               | Description                                         | Required                  |
|------------------------|-----------------------------------------------------|---------------------------|
| `GITHUB_TOKEN`         | GitHub token for authentication (auto-provided in Actions) | Yes                       |
| `GITHUB_REPOSITORY`    | Repository name in the format `owner/repo`        | Yes                       |
| `OPENAI_API_KEY`      | OpenAI API key (if using OpenAI provider)         | Only for OpenAI provider  |
| `ANTHROPIC_API_KEY`   | Anthropic API key (if using Anthropic provider)   | Only for Anthropic provider|

### Setting Environment Variables

You can set environment variables in your terminal session or in your CI/CD environment. For example, in a Unix-based system, you can set them as follows:

```bash
export GITHUB_TOKEN="your_github_token"
export GITHUB_REPOSITORY="owner/repo-name"
export OPENAI_API_KEY="your_openai_api_key"  # if using OpenAI
export ANTHROPIC_API_KEY="your_anthropic_api_key"  # if using Anthropic
```bash

## Default Values and Recommended Settings

Git Wiki Builder comes with sensible defaults, which you can adjust based on your needs:

- **AI Provider**: `github` (recommended for public repositories)
- **Model**: `gpt-4o-mini` (fast and efficient)
- **Validation**: `false` (recommended to keep it enabled for quality assurance)

## Configuration File Locations

The configuration file should be located in the root directory of your project. The default filename is `.git-wiki-builder.yml`. You can specify a different configuration file using the `--config-file` option in the command line.

## Different Environments

### Development

For development environments, you may want to use a local AI provider or skip certain validations. Example configuration:

```yaml
ai:
  provider: "github"
  model: "gpt-4o-mini"

validation:
  skip: true  # Skip validation during development
```yaml

### Staging

In staging, you can use the same settings as production but enable verbose logging for debugging:

```yaml
ai:
  provider: "openai"
  model: "gpt-4"

validation:
  skip: false  # Enable validation
```yaml

### Production

For production, ensure that all validations are enabled and use the recommended AI provider:

```yaml
ai:
  provider: "github"
  model: "gpt-4o-mini"

validation:
  skip: false  # Ensure validation is enabled
```json

## Security Considerations

- **API Keys**: Never hard-code API keys in your configuration files. Use environment variables instead.
- **Token Permissions**: Ensure that your GitHub token has the minimum required permissions (e.g., `repo`, `wiki`).
- **Access Control**: Limit access to your repository and its settings to trusted individuals only.

## Validation and Testing Steps

To validate your configuration and test the wiki generation:

1. **Dry Run**: Use the `--dry-run` option to generate the wiki without publishing.
   ```bash
   git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

2. **Verbose Logging**: Enable verbose logging for debugging:
   ```bash
   git-wiki-builder --verbose
```bash

3. **Check Output**: Review the generated files in the specified output directory.

## Troubleshooting Configuration Issues

### Common Issues

1. **Invalid GitHub Token**
  - **Error**: `Error: Invalid GitHub token`
  - **Solution**: Ensure the token has the required permissions and is correctly set in the environment.

2. **API Key Not Found**
  - **Error**: `Error: OPENAI_API_KEY environment variable is required for OpenAI`
  - **Solution**: Set the `OPENAI_API_KEY` environment variable.

3. **Wiki Generation Failed**
  - **Error**: `Error: Repository owner/repo not found or no access`
  - **Solution**: Check the repository name format and ensure the token has access.

4. **Markdown Validation Errors**
  - **Error**: `Warning: Validation issues for page_name: [errors]`
  - **Solution**: Review the markdown files for errors or skip validation using `--skip-validation`.

## Related Sections

- [Quick Start Guide](#quick-start-guide)
- [Command Line Options](#command-line-options)
- [GitHub Actions Integration](#github-actions-integration)
- [Custom Prompts](#custom-prompts)

---

This documentation aims to provide a comprehensive understanding of configuring Git Wiki Builder for your projects. For further assistance, refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
