# Features of Git Wiki Builder

Welcome to the **Features** page of the Git Wiki Builder User Guide! This section provides a comprehensive overview of the key features that make Git Wiki Builder an essential tool for generating AI-powered documentation for your projects.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [What It Creates](#what-it-creates)
- [Supported Project Types](#supported-project-types)
- [Customization Options](#customization-options)
- [Troubleshooting Tips](#troubleshooting-tips)
- [Conclusion](#conclusion)

## Overview

Git Wiki Builder is an AI-powered tool that automatically generates comprehensive documentation for your projects, transforming your README, documentation files, and code structure into a well-organized GitHub Wiki. It streamlines the documentation process, making it easier and faster to maintain up-to-date project information.

## Key Features

### 🤖 AI-Powered Documentation

- **Intelligent Content Generation**: Utilizes GitHub's hosted AI models to analyze your project and generate high-quality content.
- **Free for Public Repositories**: Leverage powerful AI capabilities without incurring costs.

### 🚀 Zero Configuration

- **Out-of-the-Box Functionality**: Works seamlessly with sensible defaults, requiring minimal setup to get started.

### ⚡ Automated Updates

- **Continuous Documentation**: Integrates with GitHub Actions to automatically regenerate the wiki whenever relevant files change (e.g., README.md, docs/, or source code).

### 📚 Comprehensive Wiki Structure

- **Multi-Section Generation**: Automatically creates a complete wiki structure, including sections like Home, Getting Started, User Guide, API Reference, Development, Deployment, FAQ, and Changelog.

### 🎯 Intelligent Project Analysis

- **Feature Detection**: Analyzes your project to detect APIs, Docker configurations, tests, and more, ensuring comprehensive documentation coverage.

### ✅ Quality Assurance

- **Markdown Validation**: Built-in validation checks for markdown formatting, with auto-fixing capabilities to ensure high-quality output.

### 🔧 Customizable Options

- **Flexible Configuration**: Customize prompts and configuration settings to tailor the generated content to your project's specific needs.

### 💰 Cost-Effective

- **Utilizes Free Resources**: For public repositories, Git Wiki Builder uses free GitHub Models, making it a budget-friendly solution for documentation.

## What It Creates

Git Wiki Builder automatically generates a well-structured wiki with the following sections:

- **🏠 Home**: Provides an overview of the project and navigation links.
- **🚀 Getting Started**: Includes installation instructions, configuration steps, and first steps to help users get up and running quickly.
- **📖 User Guide**: Contains features, usage examples, and tutorials to assist users in utilizing the project effectively.
- **🔌 API Reference**: Automatically generated documentation for APIs detected within the project.
- **👩‍💻 Development**: Offers contributing guidelines, setup instructions, and testing information for developers.
- **🚢 Deployment**: Provides deployment guides and best practices for getting the project into production.
- **❓ FAQ**: Addresses common questions and troubleshooting tips to help users resolve issues.
- **📝 Changelog**: Keeps track of release notes and migration guides for version updates.

## Supported Project Types

Git Wiki Builder is versatile and works with any project type, but it provides enhanced support for the following technologies:

| Technology | Auto-Detected Features |
|------------|------------------------|
| **Python** | Dependencies, virtual environments, testing frameworks |
| **Node.js** | Package.json, npm scripts, testing |
| **Docker** | Container deployment, compose files |
| **APIs** | OpenAPI specs, endpoint documentation |
| **CI/CD** | GitHub Actions, deployment pipelines |
| **Databases** | Schema documentation, migrations |

## Customization Options

Git Wiki Builder allows for extensive customization to meet your project’s needs:

### Custom Configuration File

You can create a `.git-wiki-builder.yml` file in your project root to specify custom settings:

```yaml

# AI Configuration

ai:
  provider: "openai"  # Specify the AI provider
  model: "gpt-4"      # Choose the model to use

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

# Validation Settings

validation:
  skip: false  # Enable markdown validation
```yaml

### Custom Prompts

You can create a `custom-prompts.yml` file to define specific prompts for content generation:

```yaml
home: |
  Create a welcoming home page for {project_name}.
  Highlight: {key_features}
  Make it beginner-friendly and engaging.

api_reference: |
  Document the API for {project_name}.
  Include authentication, endpoints, and examples.
  Code structure: {code_structure}
```json

## Troubleshooting Tips

While Git Wiki Builder is designed to be user-friendly, you may encounter some common issues. Here are a few troubleshooting tips:

- **API Key Issues**: Ensure that your API keys are correctly set in your environment variables.
- **Wiki Not Generating**: Check if the wiki feature is enabled in your GitHub repository settings.
- **Markdown Validation Errors**: Review the generated markdown files for formatting issues, and consider using the `--skip-validation` option if necessary.

## Conclusion

Git Wiki Builder is a powerful tool that simplifies the documentation process for developers. With its AI-powered content generation, automated updates, and customizable options, it ensures that your project documentation remains comprehensive, up-to-date, and easily accessible. Whether you're working on an open-source project or an enterprise application, Git Wiki Builder can help you maintain high-quality documentation with minimal effort.

For further information, please refer to the [User Guide](usage-guide.md) or explore the [GitHub repository](https://github.com/example/git-wiki-builder) for more resources.
