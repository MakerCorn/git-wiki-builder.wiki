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

**Git Wiki Builder** is an AI-powered tool designed to automatically generate comprehensive documentation for GitHub projects. It transforms project files into a well-structured GitHub Wiki, enhancing the documentation process and ensuring consistent quality.

---

## Development Environment Setup

To set up your development environment for Git Wiki Builder, follow these steps:

### Prerequisites

- Python 3.8 or higher
- Git
- Access to a terminal or command line interface

### Installation Steps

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
   Ensure you have the following environment variables set:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # If using OpenAI
```python

---

## Coding Standards and Guidelines

- **PEP 8 Compliance**: Follow PEP 8 style guidelines for Python code.
- **Docstrings**: Use docstrings for all public modules, classes, and functions.
- **Type Annotations**: Use type hints for function parameters and return types.
- **Commit Messages**: Write clear and concise commit messages. Use the format:
```python
  [Type] Short description (e.g., [Fix] Corrected typo in README)
```javascript

---

## Project Structure and Architecture

The project structure is organized as follows:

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
│       └── validator.py
│
├── tests/
│   └── test_git_wiki_builder.py
│
├── .github/
│   └── workflows/
│       └── wiki.yml
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```text

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

---

## Testing Procedures

### Running Tests

To run the tests, use the following command:
```bash
pytest
```bash

### Writing Tests

- Follow the naming convention `test_<module>.py` for test files.
- Use `pytest` for writing and running tests.
- Ensure that all new features and bug fixes are covered by tests.

---

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

1. **Trigger**: The workflow is triggered on pushes to the main branch or when specific paths change.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Set Up Python**: Uses `actions/setup-python` to set up the Python environment.
4. **Install Dependencies**: Installs the required packages.
5. **Run Git Wiki Builder**: Executes the command to generate the wiki.

### Example Workflow Configuration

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

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Branch**: Make changes in a separate branch.
   ```bash
   git checkout -b feature/your-feature
```bash
3. **Commit Your Changes**: Make sure to write clear commit messages.
4. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature
```bash
5. **Create a Pull Request**: Submit a pull request to the main repository.

---

## Debugging and Troubleshooting Tips

### Common Issues

- **Environment Variables Not Set**: Ensure all required environment variables are set correctly.
- **Dependency Issues**: Run `pip install -e ".[dev]"` to ensure all dependencies are installed.
- **CI/CD Failures**: Check the Actions tab in GitHub for logs and error messages.

### Debugging Commands

- Run Git Wiki Builder in verbose mode for detailed logs:
  ```bash
  git-wiki-builder --verbose
```bash

---

## Build and Release Processes

### Building the Project

To build the project, ensure all dependencies are installed and run:
```bash
python setup.py sdist bdist_wheel
```python

### Releasing

1. Update the version number in `setup.py`.
2. Create a new release on GitHub using the generated artifacts.

---

## Code Review Procedures

- **Pull Requests**: All contributions should be made via pull requests.
- **Review Process**: At least one other team member should review the code before merging.
- **Feedback**: Provide constructive feedback and suggestions for improvement.

---

## Development Tools

- **Code Editor**: Use any code editor of your choice (e.g., VSCode, PyCharm).
- **Version Control**: Git for version control.
- **Testing Framework**: `pytest` for running tests.
- **CI/CD**: GitHub Actions for continuous integration and deployment.

---

This documentation should provide a comprehensive guide for developers looking to contribute to or work with the Git Wiki Builder project. For further questions or clarifications, feel free to reach out via [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
