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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It leverages AI to analyze project files and generate a structured wiki, making documentation easier and more efficient.

---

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
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables**:
   Ensure you have the following environment variables set for local development:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```python

---

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://pep8.org/) for Python coding standards.
- **Docstrings**: Use [Google style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for docstrings.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [Type]: Short description

  Longer description if necessary.
```text
  Types can include: `Fix`, `Add`, `Update`, `Refactor`, etc.

---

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
│       ├── validator.py
│       └── ...
├── tests/
│   └── test_git_wiki_builder.py
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

---

## Testing Procedures

1. **Run Tests**:
   Use `pytest` to run tests locally:
   ```bash
   pytest
```python

2. **Test Coverage**:
   To check test coverage, you may use:
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

3. **Continuous Testing**:
   Ensure tests are run in the CI/CD pipeline on every push to the repository.

---

## CI/CD Pipeline

The CI/CD pipeline is configured using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline:

- **Trigger**: The pipeline runs on pushes to the `main` branch or when manually triggered.
- **Checkout Code**: Uses `actions/checkout` to pull the latest code.
- **Setup Python**: Uses `actions/setup-python` to set up the Python environment.
- **Install Dependencies**: Installs the required packages using `pip`.
- **Run Git Wiki Builder**: Executes the `git-wiki-builder` command to generate and publish the wiki.

### Example Workflow File:

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main]
    paths: ['README.md', 'docs/**', 'src/**', '*.md']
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

---

## Contribution Guidelines

1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your changes and ensure they follow coding standards.
4. **Run Tests**: Ensure all tests pass before committing.
5. **Commit Changes**: Use clear commit messages.
6. **Push and Create a Pull Request**: Push your changes and create a pull request to the main repository.

---

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to get detailed logs during execution.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check the GitHub Actions logs for any errors during CI/CD execution.

---

## Build and Release Processes

1. **Build**: The project is built using standard Python packaging tools. Ensure all dependencies are listed in `requirements.txt`.
2. **Release**: Create a new release on GitHub by tagging the commit and pushing the tag:
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```python

---

## Code Review Procedures

1. **Pull Requests**: All contributions must be made via pull requests.
2. **Review Process**: Code reviews should focus on:
  - Code quality and adherence to standards.
  - Test coverage and functionality.
  - Documentation updates if necessary.
3. **Approval**: At least one approval from a maintainer is required before merging.

---

## Development Tools

- **Code Editor**: Use any code editor that supports Python (e.g., VSCode, PyCharm).
- **Version Control**: Git for version control.
- **Testing Framework**: [pytest](https://docs.pytest.org/en/stable/) for testing.
- **CI/CD**: GitHub Actions for continuous integration and deployment.

---

This documentation provides a comprehensive guide for developers working on Git Wiki Builder. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
