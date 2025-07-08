# Git Wiki Builder Configuration Documentation

## Table of Contents

- [Overview](#overview)
- [Configuration File](#configuration-file)
  - [Configuration Options](#configuration-options)
  - [Example Configuration Files](#example-configuration-files)
- [Environment Variables](#environment-variables)
- [Default Values and Recommended Settings](#default-values-and-recommended-settings)
- [Configuration File Locations](#configuration-file-locations)
- [Different Environments](#different-environments)
- [Security Considerations](#security-considerations)
- [Validation and Testing Steps](#validation-and-testing-steps)
- [Troubleshooting Configuration Issues](#troubleshooting-configuration-issues)
- [Related Sections](#related-sections)

## Overview

Git Wiki Builder allows you to automate the generation of your project's GitHub Wiki using AI. This documentation covers the configuration options available to customize the behavior of Git Wiki Builder to suit your project's needs.

## Configuration File

The main configuration for Git Wiki Builder is done through a YAML file named `.git-wiki-builder.yml`. This file should be placed in the root of your project directory.

### Configuration Options

Here are the primary configuration options you can set in the `.git-wiki-builder.yml` file:

| Option                | Description                                                                 | Default Value               |
|-----------------------|-----------------------------------------------------------------------------|-----------------------------|
| `ai.provider`         | The AI provider to use for content generation. Options: `github`, `openai`, `anthropic`. | `github`                    |
| `ai.model`            | The specific AI model to use.                                              | `gpt-4o-mini`               |
| `wiki_structure`      | Custom structure for the generated wiki.                                   | Standard structure          |
| `output.directory`    | Directory where the generated wiki files will be stored locally.           | `./wiki-output`             |
| `validation.skip`     | Whether to skip markdown validation during generation.                     | `false`                     |
| `prompt.file`         | Path to a custom prompts file for AI generation.                           | `null`                      |

### Example Configuration Files

Here are examples of how to configure the `.git-wiki-builder.yml` file:

#### Basic Configuration

```yaml
ai:
  provider: "github"
  model: "gpt-4o-mini"

output:
  directory: "./wiki-output"

validation:
  skip: false
```

#### Advanced Configuration with Custom Prompts

```yaml
ai:
  provider: "openai"
  model: "gpt-4"

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

output:
  directory: "./generated-wiki"

validation:
  skip: false

prompt:
  file: "./custom-prompts.yml"
```

## Environment Variables

Git Wiki Builder requires certain environment variables to function correctly, particularly when integrating with GitHub Actions. Here are the required environment variables:

| Variable                | Description                                                       | Required |
|-------------------------|-------------------------------------------------------------------|----------|
| `GITHUB_TOKEN`          | GitHub token for authentication (auto-provided in Actions).      | Yes      |
| `GITHUB_REPOSITORY`     | Repository name in the format `owner/repo`.                      | Yes      |
| `OPENAI_API_KEY`       | OpenAI API key (only needed if using OpenAI as the AI provider). | No       |
| `ANTHROPIC_API_KEY`    | Anthropic API key (only needed if using Anthropic as the AI provider). | No       |

### Setting Environment Variables

You can set environment variables in your terminal or CI/CD pipeline as follows:

```bash
export GITHUB_TOKEN="your-github-token"
export GITHUB_REPOSITORY="owner/repo-name"
export OPENAI_API_KEY="your-openai-api-key"  # Only if using OpenAI
```

## Default Values and Recommended Settings

### Default Values

- **AI Provider**: `github` (free for public repositories)
- **Model**: `gpt-4o-mini`
- **Output Directory**: `./wiki-output`
- **Validation**: Enabled (`false`)

### Recommended Settings

- For public repositories, use the default AI provider (`github`) to leverage free models.
- Customize the `wiki_structure` to better fit your project's documentation needs.
- Always enable validation unless you are debugging.

## Configuration File Locations

The configuration file should be placed in the root of your project directory as `.git-wiki-builder.yml`. This allows Git Wiki Builder to automatically detect and apply your settings when executed.

## Different Environments

### Development

For development environments, you may want to use a different configuration file or set specific environment variables. You can create a `.git-wiki-builder.dev.yml` file and specify it when running the builder:

```bash
git-wiki-builder --config-file .git-wiki-builder.dev.yml
```

### Staging and Production

For staging and production environments, ensure that sensitive information such as API keys are managed securely, possibly using secret management tools or environment variables.

## Security Considerations

- **API Keys**: Never hard-code sensitive information in your configuration files. Use environment variables instead.
- **GitHub Token**: Ensure that the token has the minimum required permissions (e.g., `repo`, `wiki`) and is stored securely.
- **Access Control**: Limit access to your repository and its settings to trusted collaborators only.

## Validation and Testing Steps

To validate your configuration and test the generation process:

1. **Run a Dry-Run**: This allows you to see what would happen without actually publishing the wiki.

   ```bash
   git-wiki-builder --dry-run --output-dir ./wiki-preview
   ```

2. **Check for Errors**: Review the output for any validation errors or warnings.

3. **Verbose Logging**: Use the `--verbose` flag to enable detailed logging for debugging.

   ```bash
   git-wiki-builder --verbose
   ```

## Troubleshooting Configuration Issues

### Common Issues

1. **Invalid Configuration File**:
   - **Error**: "YAML parsing error"
   - **Solution**: Check your `.git-wiki-builder.yml` for syntax errors.

2. **API Key Not Found**:
   - **Error**: "OPENAI_API_KEY environment variable is required for OpenAI"
   - **Solution**: Ensure the environment variable is set if using OpenAI.

3. **GitHub Token Issues**:
   - **Error**: "Invalid GitHub token"
   - **Solution**: Verify that the token has the correct permissions and is not expired.

4. **Wiki Not Generating**:
   - **Error**: "Wiki generation failed"
   - **Solution**: Check if the wiki feature is enabled in your repository settings.

## Related Sections

- [Quick Start Guide](#quick-start)
- [Command Line Options](#command-line-options)
- [GitHub Actions Integration](#github-actions-integration)
- [Custom Prompts](#custom-prompts)
- [Support & Resources](#support--resources)

---

This documentation provides a comprehensive overview of configuring Git Wiki Builder. For further assistance, feel free to reach out through the support channels provided in the [README](https://github.com/example/git-wiki-builder).