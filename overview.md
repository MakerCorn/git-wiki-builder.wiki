# Git Wiki Builder - Overview

## 🌟 Introduction

**Git Wiki Builder** is an AI-powered tool designed to simplify the creation of comprehensive documentation for your projects by automatically generating a GitHub Wiki. With Git Wiki Builder, you can transform your project's README, documentation files, and code structure into a well-organized and professional wiki, saving you time and effort.

[![PyPI version](https://badge.fury.io/py/git-wiki-builder.svg)](https://badge.fury.io/py/git-wiki-builder)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

## ✨ Key Benefits

- **🤖 AI-Powered**: Utilizes GitHub's hosted AI models (free for public repositories) to generate high-quality content.
- **🚀 Zero Configuration**: Works out-of-the-box with sensible defaults, requiring minimal setup.
- **⚡ Automated**: Integrates seamlessly with GitHub Actions for continuous documentation updates.
- **📚 Comprehensive**: Generates a complete wiki structure with multiple sections tailored to your project.
- **🎯 Intelligent**: Analyzes your project to detect APIs, Docker configurations, tests, and more.
- **✅ Quality Assured**: Features built-in markdown validation and auto-fixing capabilities.
- **🔧 Customizable**: Offers flexible prompts and configuration options to suit your needs.
- **💰 Cost-Effective**: Leverages free GitHub Models for public repositories, making it budget-friendly.

## 🏗️ What It Creates

Git Wiki Builder automatically generates a structured wiki that includes:

- **🏠 Home**: Project overview and navigation.
- **🚀 Getting Started**: Installation instructions, configuration, and first steps.
- **📖 User Guide**: Detailed features, usage examples, and tutorials.
- **🔌 API Reference**: Documentation for detected APIs.
- **👩‍💻 Development**: Guidelines for contributing, setup, and testing.
- **🚢 Deployment**: Best practices and guides for deployment.
- **❓ FAQ**: Answers to common questions and troubleshooting tips.
- **📝 Changelog**: Release notes and migration guides.

## 🚀 Quick Start

### 1. Install Git Wiki Builder

To get started, install Git Wiki Builder using pip:

```bash
pip install git-wiki-builder
```python

### 2. One-Command Setup

Run the following command in your repository root to set up everything automatically:

```bash
curl -sSL https://raw.githubusercontent.com/example/git-wiki-builder/main/setup-wiki.sh | bash
```bash

Alternatively, you can manually create the workflow file:

```bash
mkdir -p .github/workflows
```bash

Create the file `.github/workflows/wiki.yml` with the following content:

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main, master]
    paths: ['README.md', 'docs/**', 'src/**', '*.md']
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  generate-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install git-wiki-builder
      - run: git-wiki-builder
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITHUB_REPOSITORY: ${{ github.repository }}
```python

### 3. Enable Wiki & Push

1. **Enable Wiki in your repository**:
  - Navigate to **Settings** → **Features** → **Wikis** and check the box.

2. **Commit and push**:
   ```bash
   git add .github/workflows/wiki.yml
   git commit -m "Add automated wiki generation"
   git push
```bash

3. **Your wiki is ready!** 🎉
  - Visit `https://github.com/yourusername/yourrepo/wiki`
  - The wiki will automatically update whenever you modify `README.md`, `docs/`, or source code.

## 🎯 Why Git Wiki Builder?

### Traditional Documentation Problems

- ❌ Manual wiki creation is time-consuming.
- ❌ Documentation can quickly become outdated.
- ❌ Inconsistent structure across different projects.
- ❌ Requires dedicated technical writers for quality documentation.
- ❌ Difficult to maintain comprehensive coverage.

### Git Wiki Builder Solutions

- ✅ **Automated Generation**: AI creates content from your existing files.
- ✅ **Always Up-to-Date**: Regenerates documentation on every code change.
- ✅ **Consistent Structure**: Produces a professional, standardized wiki layout.
- ✅ **Developer-Friendly**: Integrates seamlessly with your existing workflow.
- ✅ **Comprehensive Coverage**: Analyzes the entire project structure for thorough documentation.

### Perfect For

- 🔧 **Open Source Projects**: Professional documentation attracts contributors.
- 🏢 **Enterprise Teams**: Ensures consistent documentation across all repositories.
- 📚 **API Projects**: Automatically generates API documentation.
- 🚀 **Startups**: Achieve a professional appearance without dedicated resources.
- 👨‍🎓 **Learning Projects**: Well-documented code enhances portfolios.

## 🛠️ Advanced Usage

### Local Testing

Before publishing, you can test the generation locally:

```bash

# Test locally before publishing

git-wiki-builder --dry-run --output-dir ./wiki-preview

# Use verbose logging for debugging

git-wiki-builder --verbose --dry-run
```yaml

### Custom Configuration

You can customize the behavior of Git Wiki Builder by creating a configuration file named `.git-wiki-builder.yml`:

```yaml

# AI Configuration

ai:
  provider: "github"      # Free for public repos
  model: "gpt-4o-mini"    # Fast and efficient

# Custom Wiki Structure

wiki_structure:
  "Home": ["overview", "quick_start"]
  "Documentation": ["user_guide", "api_docs"]
  "Development": ["contributing", "setup"]

# Validation

validation:
  skip: false  # Enable markdown validation
```json

### Alternative AI Providers

You can also use alternative AI providers by specifying them in your configuration:

```yaml

# Use OpenAI (requires API key)

ai:
  provider: "openai"
  model: "gpt-4"

# Use Anthropic Claude (requires API key)

ai:
  provider: "anthropic"
  model: "claude-3-sonnet-20240229"
```json

### Custom Prompts

To create custom prompts, create a file named `custom-prompts.yml`:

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

Use the custom prompts with the following command:

```bash
git-wiki-builder --prompt-file custom-prompts.yml
```python

## 📊 Supported Project Types

Git Wiki Builder is versatile and works with **any project**, but it provides enhanced support for:

| Technology | Auto-Detected Features |
|------------|------------------------|
| **Python** | Dependencies, virtual environments, testing frameworks |
| **Node.js** | Package.json, npm scripts, testing |
| **Docker** | Container deployment, compose files |
| **APIs** | OpenAPI specs, endpoint documentation |
| **CI/CD** | GitHub Actions, deployment pipelines |
| **Databases** | Schema documentation, migrations |

## 🔧 Command Line Options

You can run Git Wiki Builder with various options:

```bash
git-wiki-builder [OPTIONS]

Options:
  -r, --repo-path DIRECTORY    Repository path (default: current directory)
  -c, --config-file FILE       Custom configuration file
  -p, --prompt-file FILE       Custom prompt templates
  -o, --output-dir DIRECTORY    Local output directory
  --ai-provider [github|openai|anthropic]  AI provider (default: github)
  --ai-model TEXT              Specific model to use
  --dry-run                    Generate locally without publishing
  --verbose                    Enable detailed logging
  --skip-validation            Skip markdown validation
  --help                       Show help message
```json

## 🌍 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GITHUB_TOKEN` | GitHub token (auto-provided in Actions) | Yes |
| `GITHUB_REPOSITORY` | Repository name (auto-provided in Actions) | Yes |
| `OPENAI_API_KEY` | OpenAI API key | Only for OpenAI provider |
| `ANTHROPIC_API_KEY` | Anthropic API key | Only for Anthropic provider |

## 🔍 How It Works

1. **📖 Analysis**: Scans README, docs/, and source code.
2. **🧠 AI Generation**: Uses AI to create comprehensive content.
3. **✅ Validation**: Validates and fixes markdown formatting.
4. **📤 Publishing**: Commits to the GitHub Wiki repository.
5. **🔄 Automation**: Repeats on every relevant change.

## 🤝 Contributing

We welcome contributions! See our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup

To set up a development environment, clone the repository and install the dependencies:

```bash
git clone https://github.com/example/git-wiki-builder.git
cd git-wiki-builder
pip install -e ".[dev]"
pytest
```python

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🆘 Support & Resources

- 📚 [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki)
- 🐛 [Report Issues](https://github.com/example/git-wiki-builder/issues)
- 💬 [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)
- 📧 [Email Support](mailto:support@example.com)

## 🌟 Examples

See Git Wiki Builder in action:

- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)  
- [Example Docker App](https://github.com/example/docker-app/wiki)

---

**⭐ Star this repository if Git Wiki Builder helps your project!**

Made with ❤️ for the developer community.
