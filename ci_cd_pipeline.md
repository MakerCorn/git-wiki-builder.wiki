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

## Project Overview

**Git Wiki Builder** is an AI-powered tool that automatically generates comprehensive documentation for your projects, transforming your README, documentation files, and code structure into a well-organized GitHub Wiki. It leverages AI to analyze your project and produce high-quality content that adheres to industry best practices.

## Development Environment Setup

To set up your development environment for Git Wiki Builder, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies**:
   Install the required packages using pip:
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables**:
   Ensure you have the necessary environment variables set for local development:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # If using OpenAI
   export ANTHROPIC_API_KEY="your-anthropic-api-key"  # If using Anthropic
```python

## Coding Standards and Guidelines

- **Python Version**: Ensure you are using Python 3.8 or higher.
- **Code Style**: Follow PEP 8 guidelines for Python code.
- **Documentation**: Use docstrings to document functions and classes. Each module should have a brief description at the top.
- **Commit Messages**: Use clear and concise commit messages. Follow the format: `[Type]: Brief description` (e.g., `Fix: Corrected typo in README`).
- **Branching**: Use feature branches for new features or bug fixes. Name branches descriptively (e.g., `feature/add-wiki-support`).

## Project Structure and Architecture

The project structure is organized as follows:

```yaml
git-wiki-builder/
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
│       └── validator.py
├── tests/
│   ├── test_generator.py
│   ├── test_publisher.py
│   └── test_validator.py
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
├── README.md
└── setup.py
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow files.
- **README.md**: Project documentation and usage instructions.
- **setup.py**: Package configuration file.

## Testing Procedures

To ensure the quality of the code, follow these testing procedures:

1. **Run Tests**:
   Use pytest to run the tests:
   ```bash
   pytest
```bash

2. **Coverage Report**:
   To check code coverage, use:
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

3. **Test Locally**:
   Before pushing changes, run tests locally to ensure everything works as expected.

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The pipeline is defined in `.github/workflows/wiki.yml`.

### Key Steps in the Pipeline

1. **Trigger**: The pipeline is triggered on pushes to the main branch and when specific paths are modified (e.g., `README.md`, `docs/**`).
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Setup Python**: Uses `actions/setup-python` to set up the Python environment.
4. **Install Dependencies**: Installs the required packages.
5. **Run Git Wiki Builder**: Executes the command to generate the wiki documentation.

### Example Workflow File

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

We welcome contributions! To contribute to Git Wiki Builder, please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Feature Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Run Tests**: Ensure all tests pass before submitting a pull request.
5. **Submit a Pull Request**: Provide a clear description of your changes and why they are needed.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to enable detailed logging when running commands.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing changes.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review GitHub Actions Logs**: If the CI/CD pipeline fails, check the logs in the Actions tab of your repository for errors.

## Build and Release Processes

1. **Build**: The project is built automatically during the CI/CD process.
2. **Release**: New releases can be tagged in GitHub. Use semantic versioning for tagging (e.g., `v1.0.0`).
3. **Changelog**: Maintain a changelog to document changes in each release.

## Code Review Procedures

1. **Pull Request Review**: All pull requests should be reviewed by at least one other contributor.
2. **Review Criteria**:
  - Code quality and adherence to coding standards.
  - Test coverage and passing tests.
  - Documentation updates if necessary.
3. **Approval**: Once reviewed, the pull request can be merged into the main branch.

## Development Tools

- **Python**: Version 3.8 or higher.
- **Pytest**: For testing.
- **GitHub Actions**: For CI/CD.
- **Prettier**: For formatting markdown files (if applicable).
- **Visual Studio Code**: Recommended IDE with Python extensions.

---

This documentation provides a comprehensive overview of the development practices for Git Wiki Builder. For further information, refer to the [GitHub Repository](https://github.com/example/git-wiki-builder).
