# Git Wiki Builder Development Documentation

## Table of Contents

- [Project Overview](#project-overview)
- [Development Environment Setup](#development-environment-setup)
- [Coding Standards and Guidelines](#coding-standards-and-guidelines)
- [Project Structure and Architecture](#project-structure-and-architecture)
- [Testing Procedures](#testing-procedures)
- [CI/CD Pipeline](#cicd-pipeline)
- [Contribution Guidelines](#contribution-guidelines)
- [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
- [Build and Release Processes](#build-and-release-processes)
- [Code Review Procedures](#code-review-procedures)
- [Development Tools](#development-tools)

---

## Project Overview

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It analyzes project files and generates a structured wiki, enhancing documentation quality and consistency.

## Development Environment Setup

To set up the development environment for Git Wiki Builder, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies**:
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables**:
   Ensure you have the necessary environment variables set for API keys and repository access:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # if using OpenAI
   export ANTHROPIC_API_KEY="your-anthropic-api-key"  # if using Anthropic
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use Google-style docstrings for all public methods and classes.
- **Commit Messages**: Use clear and descriptive commit messages. Follow the format:
```python
  [Type] Short description (max 50 chars)

  Detailed description (if necessary).
```text

## Project Structure and Architecture

The project is structured as follows:

```yaml
git-wiki-builder/
│
├── src/
│   └── git_wiki_builder/
│       ├── __init__.py
│       ├── ai_client.py
│       ├── cli.py
│       ├── config.py
│       ├── content_analyzer.py
│       ├── generator.py
│       ├── prompt_manager.py
│       ├── publisher.py
│       ├── utils.py
│       ├── validator.py
│       └── ...
│
├── tests/
│   ├── test_generator.py
│   ├── test_validator.py
│   └── ...
│
├── .github/
│   └── workflows/
│       └── wiki.yml
│
├── .gitignore
├── README.md
└── requirements.txt
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflows for automated deployment.

## Testing Procedures

To run tests, follow these steps:

1. **Ensure your virtual environment is activated**.
2. **Run Tests**:
   ```bash
   pytest
```python

3. **Coverage Report** (optional):
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The workflow is defined in `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline:

1. **Trigger**: The workflow is triggered on pushes to the `main` branch or when manually dispatched.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Set Up Python**: Uses `actions/setup-python` to set the Python version.
4. **Install Dependencies**: Installs the required packages.
5. **Run Git Wiki Builder**: Executes the command to generate the wiki.

### Example Workflow Configuration:

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main]
    paths: ['README.md', 'docs/**', 'src/**']
  workflow_dispatch:

jobs:
  generate-wiki:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install git-wiki-builder
      - run: git-wiki-builder
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITHUB_REPOSITORY: ${{ github.repository }}
```python

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the project.
2. **Create a Branch**: Use a descriptive branch name.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your changes and ensure they follow coding standards.
4. **Run Tests**: Ensure all tests pass.
5. **Submit a Pull Request**: Provide a clear description of your changes.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag when running the application to get detailed logs.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check the Actions tab in GitHub for logs related to CI/CD runs.

## Build and Release Processes

1. **Build**: The project is built automatically during the CI/CD process.
2. **Release**: Tag the release in GitHub and create a new release in the repository.

### Example Command to Tag a Release:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```bash

## Code Review Procedures

1. **Pull Request Review**: All contributions must be submitted via pull requests.
2. **Review Criteria**:
  - Code quality and adherence to standards.
  - Test coverage and passing tests.
  - Clear and descriptive commit messages.
3. **Approval**: At least one other contributor must approve the pull request before merging.

## Development Tools

- **Python**: Ensure Python 3.8+ is installed.
- **Pytest**: For testing.
- **Git**: For version control.
- **GitHub**: For hosting and collaboration.
- **Visual Studio Code**: Recommended IDE with Python support.

---

This documentation provides a comprehensive guide for developers working on Git Wiki Builder. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
