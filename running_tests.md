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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub repositories. It intelligently analyzes project files and generates a well-structured wiki, making documentation easier and more efficient.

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

4. **Set Environment Variables**:
   Ensure you set the necessary environment variables for your development:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```python

## Coding Standards and Guidelines

- **Code Style**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Documentation**: Use docstrings to document all functions and classes. Follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [type]: [subject]
  
  [body]
```css
  Types can include `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.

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
│   └── ...
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
└── README.md
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests and integration tests.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

## Testing Procedures

To run tests for Git Wiki Builder, follow these steps:

1. **Install Testing Dependencies**:
   Ensure you have `pytest` and other testing libraries installed:
   ```bash
   pip install pytest
```python

2. **Run Tests**:
   Execute the tests using:
   ```bash
   pytest
```python

3. **Test Coverage** (optional):
   To check test coverage, install `pytest-cov` and run:
   ```bash
   pip install pytest-cov
   pytest --cov=src/git_wiki_builder
```python

## CI/CD Pipeline

Git Wiki Builder utilizes GitHub Actions for CI/CD. The configuration is located in `.github/workflows/wiki.yml`. The pipeline includes:

- **Triggers**: Runs on pushes to the `main` branch and on pull requests.
- **Jobs**:
  - **Checkout**: Checks out the repository.
  - **Setup Python**: Sets up the Python environment.
  - **Install Dependencies**: Installs the required packages.
  - **Generate Wiki**: Runs the `git-wiki-builder` command to generate the wiki.

### Example CI/CD Workflow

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
2. **Create a Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your changes and ensure they follow coding standards.
4. **Run Tests**: Ensure all tests pass before submitting.
5. **Submit a Pull Request**: Provide a clear description of your changes.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag when running `git-wiki-builder` to get detailed logs.
- **Dry Run**: Use the `--dry-run` option to preview changes without publishing.
- **Common Issues**:
  - **API Key Errors**: Ensure your API keys are set correctly in the environment.
  - **Markdown Validation Errors**: Check the generated markdown files for formatting issues.

## Build and Release Processes

1. **Build**: Ensure all dependencies are installed and tests pass.
2. **Release**: Tag the release in Git and push to the main branch.
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
```python

3. **Publish**: Use PyPI to publish the package:
   ```bash
   python setup.py sdist bdist_wheel
   twine upload dist/*
```python

## Code Review Procedures

- **Pull Requests**: All contributions must be made via pull requests.
- **Review Process**: At least one other team member should review the code.
- **Feedback**: Provide constructive feedback and request changes if necessary.
- **Merge**: Once approved, the code can be merged into the main branch.

## Development Tools

- **Code Editor**: Use any code editor of your choice (e.g., VSCode, PyCharm).
- **Version Control**: Git for version control.
- **Testing Framework**: `pytest` for running tests.
- **CI/CD**: GitHub Actions for continuous integration and deployment.

---

This documentation serves as a comprehensive guide for developers working on Git Wiki Builder. For further details, refer to the [README](README.md) and the [GitHub Wiki](https://github.com/example/git-wiki-builder/wiki).
