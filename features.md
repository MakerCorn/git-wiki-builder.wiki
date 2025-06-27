# Features of Git Wiki Builder

Welcome to the **Features** page of the Git Wiki Builder User Guide! This section provides an in-depth overview of the key features that make Git Wiki Builder an essential tool for generating comprehensive GitHub Wikis for your projects.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Generated Wiki Structure](#generated-wiki-structure)
- [Customization Options](#customization-options)
- [Supported Project Types](#supported-project-types)
- [Troubleshooting](#troubleshooting)
- [Conclusion](#conclusion)

## Overview

Git Wiki Builder is an **AI-powered GitHub Wiki generator** that transforms your project's README, documentation files, and code structure into a well-organized GitHub Wiki. It automates the documentation process, ensuring that your project is always up-to-date and professionally presented.

## Key Features

### 🤖 AI-Powered

- Utilizes GitHub's hosted AI models (free for public repositories) to generate high-quality content.
- Automatically analyzes your project to create relevant documentation.

### 🚀 Zero Configuration

- Works out-of-the-box with sensible defaults, requiring minimal setup to get started.

### ⚡ Automated Documentation

- Integrates seamlessly with GitHub Actions for continuous documentation updates.
- Automatically regenerates the wiki whenever changes are made to the README.md, documentation files, or source code.

### 📚 Comprehensive Wiki Structure

- Generates a complete wiki structure with multiple sections, ensuring thorough coverage of your project.

### 🎯 Intelligent Analysis

- Detects APIs, Docker configurations, tests, and other project components to tailor the documentation accordingly.

### ✅ Quality Assurance

- Built-in markdown validation and auto-fixing features ensure that the generated content adheres to best practices.

### 🔧 Customizable

- Offers flexible prompts and configuration options to tailor the documentation generation process to your specific needs.

### 💰 Cost-Effective

- Leverages free GitHub Models for public repositories, making it an economical choice for open-source projects.

## Generated Wiki Structure

Git Wiki Builder automatically creates a comprehensive wiki structure that includes:

- **🏠 Home**: Overview of the project and navigation links.
- **🚀 Getting Started**: Installation instructions, configuration steps, and initial usage.
- **📖 User Guide**: Detailed features, usage examples, and tutorials.
- **🔌 API Reference**: Documentation for detected APIs, including endpoints and usage examples.
- **👩‍💻 Development**: Guidelines for contributing, setup instructions, and testing procedures.
- **🚢 Deployment**: Best practices and guides for deploying your project.
- **❓ FAQ**: Answers to common questions and troubleshooting tips.
- **📝 Changelog**: Release notes and migration guides.

## Customization Options

### Custom Configuration

You can customize the behavior of Git Wiki Builder by creating a `.git-wiki-builder.yml` file in your project root. Below is an example configuration:

```yaml

# AI Configuration

ai:
  provider: "github"      # Options: "github", "openai", "anthropic"
  model: "gpt-4o-mini"    # Fast and efficient model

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

You can also create custom prompts to tailor the content generation. For example, create a `custom-prompts.yml` file:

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
```python

## Supported Project Types

Git Wiki Builder is designed to work with **any project**, but it provides enhanced support for the following technologies:

| Technology | Auto-Detected Features |
|------------|------------------------|
| **Python** | Dependencies, virtual environments, testing frameworks |
| **Node.js** | Package.json, npm scripts, testing |
| **Docker** | Container deployment, compose files |
| **APIs** | OpenAPI specs, endpoint documentation |
| **CI/CD** | GitHub Actions, deployment pipelines |
| **Databases** | Schema documentation, migrations |

## Troubleshooting

### Common Issues

1. **API Key Not Found**
  - **Error**: `OPENAI_API_KEY environment variable is required for OpenAI`
  - **Solution**: Ensure you have set the `OPENAI_API_KEY` environment variable.

2. **GitHub Token Issues**
  - **Error**: `Invalid GitHub token`
  - **Solution**: Check that your token has the necessary permissions and is not expired.

3. **Repository Not Found**
  - **Error**: `Repository owner/repo not found or no access`
  - **Solution**: Verify the repository name format and ensure you have access.

4. **Wiki Disabled**
  - **Warning**: `Repository wiki may be disabled`
  - **Solution**: Enable the wiki feature in your repository settings.

5. **Markdown Validation Errors**
  - **Warning**: `Validation issues for page_name: [errors]`
  - **Solution**: Fix the markdown issues or skip validation using `--skip-validation`.

## Conclusion

Git Wiki Builder is a powerful tool that streamlines the process of creating and maintaining documentation for your projects. With its AI-powered features, comprehensive wiki structure, and customization options, it ensures that your documentation is always up-to-date and professionally presented.

For further assistance, please refer to the [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki) or reach out through our [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).

---

**⭐ Star this repository if Git Wiki Builder helps your project!**
