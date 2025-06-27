# Features of Git Wiki Builder

Welcome to the **Features** page of the Git Wiki Builder User Guide! This section outlines the key functionalities of Git Wiki Builder, highlighting how it can streamline your documentation process and enhance the overall quality of your project's wiki.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [What It Creates](#what-it-creates)
- [Supported Project Types](#supported-project-types)
- [Customization Options](#customization-options)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

## Overview

Git Wiki Builder is an **AI-powered GitHub Wiki generator** that transforms your project's README and documentation files into a comprehensive, well-organized GitHub Wiki. By leveraging advanced AI models, it automates the documentation process, ensuring that your project is represented accurately and professionally.

## Key Features

### 🤖 AI-Powered Documentation

- **Intelligent Content Generation**: Utilizes GitHub's hosted AI models to generate high-quality content based on your existing documentation and code structure.
- **Free for Public Repositories**: Take advantage of powerful AI capabilities without incurring costs.

### 🚀 Zero Configuration

- **Out-of-the-Box Functionality**: Git Wiki Builder works seamlessly with sensible defaults, allowing you to get started without extensive setup.

### ⚡ Automated Workflow

- **GitHub Actions Integration**: Automatically updates your wiki whenever changes are made to your README or documentation files, ensuring your wiki is always current.

### 📚 Comprehensive Wiki Structure

- **Multiple Sections**: Automatically creates a well-organized wiki structure that includes sections such as Home, Getting Started, User Guide, API Reference, Development, Deployment, FAQ, and Changelog.

### 🎯 Intelligent Analysis

- **Project Structure Detection**: Analyzes your project to identify APIs, Docker configurations, tests, and more, generating relevant documentation accordingly.

### ✅ Quality Assurance

- **Markdown Validation**: Built-in validation checks for markdown formatting and automatically fixes common issues, ensuring a professional appearance.

### 🔧 Customizable Options

- **Flexible Configuration**: Allows users to customize prompts and configuration settings to tailor the generated content to their specific needs.

### 💰 Cost-Effective Solution

- **Free Usage for Public Repositories**: Leverages GitHub's AI models, making it an economical choice for open-source projects.

## What It Creates

Git Wiki Builder generates a complete wiki structure that includes:

- **🏠 Home**: Provides an overview of the project and navigation links.
- **🚀 Getting Started**: Contains installation instructions, configuration details, and first steps to help users get up and running quickly.
- **📖 User Guide**: Offers features, usage examples, and tutorials to assist users in understanding how to utilize the project effectively.
- **🔌 API Reference**: Documents API endpoints if APIs are detected within the project.
- **👩‍💻 Development**: Includes contributing guidelines, setup instructions, and testing information for developers.
- **🚢 Deployment**: Provides deployment guides and best practices for getting your project into production.
- **❓ FAQ**: Addresses common questions and troubleshooting tips.
- **📝 Changelog**: Lists release notes and migration guides to keep users informed about changes.

## Supported Project Types

Git Wiki Builder is versatile and can work with **any project**, but it provides enhanced support for specific technologies:

| Technology | Auto-Detected Features |
|------------|------------------------|
| **Python** | Dependencies, virtual environments, testing frameworks |
| **Node.js** | Package.json, npm scripts, testing |
| **Docker** | Container deployment, compose files |
| **APIs** | OpenAPI specs, endpoint documentation |
| **CI/CD** | GitHub Actions, deployment pipelines |
| **Databases** | Schema documentation, migrations |

## Customization Options

### Custom Configuration

You can create a `.git-wiki-builder.yml` file in your project root to customize the behavior of Git Wiki Builder. Here’s an example configuration:

```yaml

# AI Configuration

ai:
  provider: "github"      # Options: "github", "openai", "anthropic"
  model: "gpt-4o-mini"    # Specify the AI model to use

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

You can also create a `custom-prompts.yml` file to define how specific sections of your wiki should be generated:

```yaml
home: |
  Create a welcoming home page for {project_name}.
  Highlight: {key_features}
  Make it beginner-friendly and engaging.

api_reference: |
  Document the API for {project_name}.
  Include authentication, endpoints, and examples.
  Code structure: {code_structure}
```bash

Use the custom prompts with the command:

```bash
git-wiki-builder --prompt-file custom-prompts.yml
```bash

## Troubleshooting

### Common Issues

1. **API Key Not Found**: Ensure that the required API keys are set in your environment variables.
2. **GitHub Token Issues**: Verify that your GitHub token has the necessary permissions for repository access and wiki management.
3. **Repository Not Found**: Check that the repository name is correctly formatted and accessible.
4. **Wiki Disabled**: Ensure that the wiki feature is enabled in your repository settings.

### Debugging Tips

- Use the `--verbose` flag to enable detailed logging for troubleshooting.
- Run a dry run to preview the generated wiki without publishing:

```bash
git-wiki-builder --dry-run --output-dir ./wiki-preview
```bash

## Conclusion

Git Wiki Builder is a powerful tool that simplifies the process of creating and maintaining comprehensive documentation for your projects. With its AI-powered capabilities, automated workflows, and customizable options, it ensures that your GitHub Wiki remains up-to-date and professional.

For more information, check out the [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki) or reach out through [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) for support.

---

**Happy documenting!** 🎉
