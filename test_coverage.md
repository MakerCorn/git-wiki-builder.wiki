# Git Wiki Builder Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)
4. [Project Structure and Architecture](#project-structure-and-architecture)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging and Troubleshooting Tips](#debugging-and-troubleshooting-tips)
9. [Build and Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Development Tools](#development-tools)

---

## Project Overview

**Git Wiki Builder** is an AI-powered tool that automatically generates comprehensive documentation for GitHub projects. It analyzes project files and structures to create a well-organized GitHub Wiki, enhancing the documentation process and ensuring it remains up-to-date.

## Development Environment Setup

To set up the development environment for Git Wiki Builder, follow these steps:

### Prerequisites

- Python 3.8 or higher
- Git
- Access to a terminal or command prompt

### Installation Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies:**
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables:**
   Ensure to set the necessary environment variables for API keys and repository information:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # If using OpenAI
   export ANTHROPIC_API_KEY="your-anthropic-api-key"  # If using Anthropic
```python

## Coding Standards and Guidelines

- **PEP 8 Compliance:** Follow the PEP 8 style guide for Python code.
- **Docstrings:** Use docstrings for all public modules, functions, classes, and methods.
- **Type Annotations:** Use type hints for function signatures to improve code clarity.
- **Commit Messages:** Use clear and descriptive commit messages. Follow the format:
```python
  [Type] Short description (e.g., Fix, Feature, Update)
```javascript
- **Branch Naming:** Use descriptive names for branches, e.g., `feature/add-new-api`, `bugfix/fix-typo`.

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
- **README.md**: Project documentation and usage instructions.

## Testing Procedures

To ensure the quality of the code, follow these testing procedures:

1. **Run Tests:**
   Use `pytest` to run the tests:
   ```bash
   pytest
```bash

2. **Test Coverage:**
   To check test coverage, you can use:
   ```bash
   pytest --cov=src/git_wiki_builder
```python

3. **Continuous Testing:**
   Set up GitHub Actions to run tests on every push or pull request.

## CI/CD Pipeline

The CI/CD pipeline is configured using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

- **Trigger:** The workflow is triggered on pushes to the `main` branch and when specific files are modified.
- **Checkout Code:** Uses `actions/checkout` to pull the latest code.
- **Setup Python:** Uses `actions/setup-python` to set up the Python environment.
- **Install Dependencies:** Installs the required packages using `pip`.
- **Generate Wiki:** Runs the `git-wiki-builder` command to generate and publish the wiki.

## Contribution Guidelines

We welcome contributions to Git Wiki Builder! Please follow these guidelines:

1. **Fork the Repository:** Create a personal fork of the repository.
2. **Create a Feature Branch:** Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes and Commit:**
   ```bash
   git add .
   git commit -m "Add my feature"
```bash
4. **Push to Your Fork:**
   ```bash
   git push origin feature/my-feature
```bash
5. **Create a Pull Request:** Open a pull request against the `main` branch of the original repository.

## Debugging and Troubleshooting Tips

- **Verbose Logging:** Use the `--verbose` flag when running commands to get detailed logs.
- **Dry Run:** Use the `--dry-run` option to simulate the generation process without publishing.
- **Check Environment Variables:** Ensure all required environment variables are set correctly.
- **Review GitHub Actions Logs:** Check the Actions tab in your repository for logs related to CI/CD runs.

## Build and Release Processes

1. **Versioning:** Follow [Semantic Versioning](https://semver.org/) for versioning releases.
2. **Tagging Releases:** Use Git tags to mark releases:
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```python
3. **Publishing to PyPI:** Use `twine` to upload the package to PyPI:
   ```bash
   python setup.py sdist bdist_wheel
   twine upload dist/*
```python

## Code Review Procedures

1. **Pull Request Review:** All contributions should be submitted as pull requests.
2. **Review Criteria:**
  - Code quality and adherence to coding standards.
  - Proper documentation and comments.
  - Sufficient test coverage.
3. **Approval Process:** At least one other team member should review and approve the pull request before merging.

## Development Tools

- **Python:** [Python 3.8+](https://www.python.org/downloads/)
- **IDE/Text Editor:** [Visual Studio Code](https://code.visualstudio.com/), [PyCharm](https://www.jetbrains.com/pycharm/)
- **Version Control:** [Git](https://git-scm.com/)
- **Testing Framework:** [pytest](https://docs.pytest.org/en/stable/)
- **Continuous Integration:** [GitHub Actions](https://docs.github.com/en/actions)

---

This documentation serves as a comprehensive guide for developers working on the Git Wiki Builder project. For any further questions, please refer to the [Support & Resources](https://github.com/example/git-wiki-builder/wiki) section in the main repository.
