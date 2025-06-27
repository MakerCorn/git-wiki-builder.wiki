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

**Git Wiki Builder** is an AI-powered GitHub Wiki generator that automatically creates comprehensive documentation for your projects. It intelligently analyzes your project structure and generates professional documentation that follows industry best practices.

## Development Environment Setup

To set up your development environment for Git Wiki Builder, follow these steps:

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

4. **Set Up Environment Variables**:
   Create a `.env` file in the project root and add your API keys:
   ```plaintext
   OPENAI_API_KEY=your-openai-api-key
   ANTHROPIC_API_KEY=your-anthropic-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python coding standards.
- **Docstrings**: Use [Google style](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for function and class docstrings.
- **Commit Messages**: Use the format `type(scope): subject` (e.g., `feat(cli): add new command option`).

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
├── .env
├── .gitignore
├── LICENSE
└── README.md
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow definitions.

## Testing Procedures

To run tests for Git Wiki Builder, follow these steps:

1. **Run All Tests**:
   ```bash
   pytest
```bash

2. **Run Tests with Coverage**:
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

3. **Test Specific File**:
   ```bash
   pytest tests/test_git_wiki_builder.py
```python

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The workflow file is located at `.github/workflows/wiki.yml`. The pipeline includes:

- **Trigger**: Runs on pushes to the `main` branch and on pull requests.
- **Steps**:
  - Checkout the repository.
  - Set up Python.
  - Install dependencies.
  - Run the `git-wiki-builder` command to generate the wiki.

### Example Workflow File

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

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Feature Branch**: Use descriptive names for branches (e.g., `feature/add-new-command`).
   ```bash
   git checkout -b feature/add-new-command
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Run Tests**: Ensure all tests pass.
5. **Commit Changes**: Use clear commit messages.
   ```bash
   git commit -m "feat(cli): add new command option"
```bash
6. **Push to Your Fork**:
   ```bash
   git push origin feature/add-new-command
```python
7. **Open a Pull Request**: Describe your changes and why they are needed.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to enable detailed logging during execution.
- **Dry Run**: Use the `--dry-run` option to test the generation process without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check the GitHub Actions logs for errors if the CI/CD pipeline fails.

## Build and Release Processes

1. **Building**: Use `setuptools` for packaging the application.
   ```bash
   python setup.py sdist bdist_wheel
```python

2. **Release**: Tag the release in Git and push to the repository.
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
```bash

3. **Publish to PyPI**:
   ```bash
   twine upload dist/*
```bash

## Code Review Procedures

- **Pull Requests**: All contributions must be submitted via pull requests.
- **Review Process**: At least one other developer should review the code before merging.
- **Checklist**:
  - Code adheres to style guidelines.
  - Tests are included or updated.
  - Documentation is updated if necessary.

## Development Tools

- **Python**: [Download Python](https://www.python.org/downloads/)
- **Pytest**: For testing - [Pytest Documentation](https://docs.pytest.org/en/stable/)
- **Twine**: For publishing packages - [Twine Documentation](https://twine.readthedocs.io/en/stable/)
- **GitHub Actions**: For CI/CD - [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

This documentation provides a comprehensive guide for developers working on Git Wiki Builder. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or the [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki).
