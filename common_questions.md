# Git Wiki Builder - FAQ

## Table of Contents

- [General Questions](#general-questions)
- [Installation and Setup](#installation-and-setup)
- [Configuration and Usage](#configuration-and-usage)
- [Performance and Troubleshooting](#performance-and-troubleshooting)
- [Compatibility and Requirements](#compatibility-and-requirements)
- [Best Practices and Recommendations](#best-practices-and-recommendations)
- [Security and Privacy Concerns](#security-and-privacy-concerns)
- [Integration and API Questions](#integration-and-api-questions)
- [Additional Resources](#additional-resources)

## General Questions

### What is Git Wiki Builder?

**Git Wiki Builder** is an AI-powered tool that automatically generates comprehensive documentation for your projects by transforming your README, documentation files, and code structure into a well-organized GitHub Wiki.

### How does Git Wiki Builder work?

Git Wiki Builder analyzes your project files, uses AI to generate content, validates markdown formatting, and publishes the generated wiki to your GitHub repository.

## Installation and Setup

### How do I install Git Wiki Builder?

You can install Git Wiki Builder via pip with the following command:
```bash
pip install git-wiki-builder
```python

### What is the one-command setup?

You can set up Git Wiki Builder automatically by running:
```bash
curl -sSL https://raw.githubusercontent.com/example/git-wiki-builder/main/setup-wiki.sh | bash
```bash
This script will create the necessary GitHub Actions workflow and update your `.gitignore`.

### How do I enable the wiki feature in my GitHub repository?

1. Go to your repository's **Settings**.
2. Scroll to the **Features** section.
3. Check the box for **Wikis**.

## Configuration and Usage

### How do I customize the configuration for Git Wiki Builder?

You can create a configuration file named `.git-wiki-builder.yml` in your project root. This file allows you to customize AI provider settings, wiki structure, and validation options.

### Can I use custom prompts for content generation?

Yes! You can create a `custom-prompts.yml` file to define specific prompts for different sections of your wiki. Use the `--prompt-file` option to specify your custom prompts during generation.

### How do I run Git Wiki Builder?

You can run Git Wiki Builder from your project directory with:
```bash
git-wiki-builder
```bash
You can also use various options like `--dry-run` to preview the output without publishing.

## Performance and Troubleshooting

### What should I do if the wiki is not generating?

1. Ensure the wiki feature is enabled in your repository settings.
2. Check the workflow logs in the **Actions** tab of your repository for errors.
3. Test locally using:
   ```bash
   git-wiki-builder --dry-run --verbose
```bash

### How can I troubleshoot common issues?

- **"No README file found"**: Ensure you have a `README.md` in your repository root.
- **"Repository not found"**: Verify repository permissions and ensure your `GITHUB_TOKEN` has proper access.
- **"Wiki generation failed"**: Check if your repository is public or configure an alternative AI provider with an API key.

## Compatibility and Requirements

### What are the requirements for using Git Wiki Builder?

- Python 3.8 or higher
- GitHub account with access to the repository
- For private repositories, a valid GitHub token with appropriate permissions

### Which project types are supported?

Git Wiki Builder works with any project but provides enhanced support for Python, Node.js, Docker, APIs, CI/CD, and databases.

## Best Practices and Recommendations

### What are some best practices for using Git Wiki Builder?

- Ensure your project has a clear and descriptive `README.md`.
- Organize your documentation logically within a `docs/` directory.
- Regularly update generated content and review custom prompts for improvements.

### How can I maintain high-quality documentation?

- Write clear, descriptive README files.
- Include code examples and usage instructions.
- Use consistent formatting across all documentation.

## Security and Privacy Concerns

### How does Git Wiki Builder handle sensitive data?

- Ensure sensitive data, such as API keys, are stored in environment variables and not hardcoded in your configuration files.
- Use GitHub secrets for managing sensitive information in workflows.

## Integration and API Questions

### Can I integrate Git Wiki Builder with CI/CD pipelines?

Yes! You can set up GitHub Actions to automatically generate and publish your wiki whenever changes are made to relevant files in your repository.

### How do I use alternative AI providers?

You can specify alternative AI providers in your `.git-wiki-builder.yml` configuration file. Ensure you have the necessary API keys for providers like OpenAI or Anthropic.

## Additional Resources

- [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki)
- [Report Issues](https://github.com/example/git-wiki-builder/issues)
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)
- [Email Support](mailto:support@example.com)

---

This FAQ aims to address common questions and issues related to Git Wiki Builder. For more detailed information, please refer to the official documentation and resources linked above.
