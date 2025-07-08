# Git Wiki Builder Development Documentation

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Development Environment Setup](#2-development-environment-setup)
- [3. Coding Standards and Guidelines](#3-coding-standards-and-guidelines)
- [4. Project Structure and Architecture](#4-project-structure-and-architecture)
- [5. Testing Procedures](#5-testing-procedures)
- [6. CI/CD Pipeline](#6-cicd-pipeline)
- [7. Contribution Guidelines](#7-contribution-guidelines)
- [8. Debugging and Troubleshooting Tips](#8-debugging-and-troubleshooting-tips)
- [9. Build and Release Processes](#9-build-and-release-processes)
- [10. Code Review Procedures](#10-code-review-procedures)
- [11. Development Tools](#11-development-tools)

---

## 1. Project Overview

**Project Name:** git-wiki-builder  
**Description:** AI-powered GitHub Wiki generator that automatically creates comprehensive documentation for your projects.  
**Repository:** [GitHub Repository](https://github.com/example/git-wiki-builder)  
**License:** MIT

---

## 2. Development Environment Setup

To set up your development environment for `git-wiki-builder`, follow these steps:

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)
- Git

### Installation Steps

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies:**
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables:**
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```python

---

## 3. Coding Standards and Guidelines

To maintain code quality and consistency, adhere to the following coding standards:

- **PEP 8 Compliance:** Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings:** Use docstrings to document all functions and classes.
- **Type Hinting:** Utilize type hints for function parameters and return types.
- **Commit Messages:** Write clear and concise commit messages. Use the format: `type(scope): description` (e.g., `fix(tests): correct test case for API validation`).

---

## 4. Project Structure and Architecture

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
│   └── test_*.py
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
- **.github/workflows/**: Contains CI/CD workflow configurations.

---

## 5. Testing Procedures

### Running Tests

To run the tests, use the following command:
```bash
pytest
```python

### Writing Tests

- Place your test files in the `tests/` directory.
- Use `pytest` conventions for naming test files and functions (e.g., `test_example.py`, `def test_function_name()`).

### Coverage

To check test coverage, you can use:
```bash
pytest --cov=src/git_wiki_builder tests/
```python

---

## 6. CI/CD Pipeline

The CI/CD pipeline is configured using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the Pipeline

1. **Trigger:** The workflow triggers on pushes to the `main` or `master` branches and when specific paths change (e.g., `README.md`, `docs/**`).
2. **Setup:** The workflow sets up Python and installs dependencies.
3. **Run Tests:** It runs tests to ensure code quality.
4. **Generate Wiki:** It generates the wiki using `git-wiki-builder`.
5. **Publish:** The generated wiki is pushed to the GitHub Wiki repository.

### Example Workflow File

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main, master]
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

## 7. Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository:** Create your own fork of the repository.
2. **Create a Branch:** Use a descriptive branch name for your feature or bug fix.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes:** Implement your changes and ensure all tests pass.
4. **Commit Changes:** Write clear commit messages.
   ```bash
   git commit -m "Add new feature"
```bash
5. **Push Changes:** Push your changes to your fork.
   ```bash
   git push origin feature/my-feature
```bash
6. **Create a Pull Request:** Submit a pull request to the main repository.

---

## 8. Debugging and Troubleshooting Tips

### Common Issues

- **Environment Variables Not Set:** Ensure all required environment variables are set correctly.
- **Dependency Issues:** If you encounter issues with dependencies, try reinstalling them:
  ```bash
  pip install -e ".[dev]"
```python

### Debugging Locally

To debug the application, you can run it with verbose logging:
```bash
git-wiki-builder --verbose
```bash

### Checking Logs

Review the logs in the GitHub Actions tab for CI/CD issues.

---

## 9. Build and Release Processes

### Building the Project

To build the project, ensure all dependencies are installed and run:
```bash
python setup.py sdist bdist_wheel
```python

### Releasing

1. **Tag the Release:**
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```bash
2. **Publish to PyPI:**
   ```bash
   twine upload dist/*
```bash

---

## 10. Code Review Procedures

- **Pull Requests:** All contributions must be made through pull requests.
- **Review Process:** At least one other developer should review the code before merging.
- **Feedback:** Provide constructive feedback and request changes if necessary.

---

## 11. Development Tools

- **Code Editor:** Use any code editor of your choice (e.g., VSCode, PyCharm).
- **Version Control:** Git for version control.
- **Testing Framework:** [pytest](https://docs.pytest.org/en/stable/) for testing.
- **CI/CD:** GitHub Actions for continuous integration and deployment.

---

This documentation aims to provide a comprehensive guide for developers working on the `git-wiki-builder` project. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or contact support.
