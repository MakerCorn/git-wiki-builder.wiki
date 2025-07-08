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

**Git Wiki Builder** is an AI-powered tool that automatically generates comprehensive documentation for your projects by transforming your project's README, documentation files, and code structure into a well-organized GitHub Wiki.

---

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
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
```python

3. **Install Dependencies**:
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Up Environment Variables**:
   Create a `.env` file in the project root and add necessary environment variables:
   ```env
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

---

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python coding standards.
- **Docstrings**: Use docstrings for all public modules, functions, classes, and methods.
- **Type Annotations**: Use type hints for function parameters and return types.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [Type] Short description (e.g., Fix, Add, Update)
```javascript

---

## Project Structure and Architecture

The project follows a modular structure, making it easy to navigate and maintain. Below is the directory structure:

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
│       └── tests/
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .env
├── README.md
└── setup.py
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the core logic of the application.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

---

## Testing Procedures

Testing is crucial for maintaining code quality. The project uses `pytest` for testing.

### Running Tests

To run the tests, execute the following command in the project root:

```bash
pytest
```javascript

### Writing Tests

- Place your tests in the `tests/` directory.
- Follow the naming convention `test_*.py` for test files.
- Use descriptive names for test functions.

---

## CI/CD Pipeline

The CI/CD pipeline is set up using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

1. **Trigger**: The workflow triggers on pushes to the `main` or `master` branches or when manually dispatched.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Set Up Python**: Uses `actions/setup-python` to set up the Python environment.
4. **Install Dependencies**: Installs the Git Wiki Builder package.
5. **Generate Wiki**: Runs the `git-wiki-builder` command to generate the wiki.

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

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Branch**: Use a descriptive name for your branch:
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Run Tests**: Ensure all tests pass before committing.
5. **Commit Changes**: Follow the commit message guidelines.
6. **Push and Create a Pull Request**: Push your changes and create a pull request.

---

## Debugging and Troubleshooting Tips

### Common Issues

- **API Key Not Found**: Ensure that the `OPENAI_API_KEY` and `GITHUB_TOKEN` are set correctly in your environment.
- **Repository Not Found**: Verify that the `GITHUB_REPOSITORY` is correctly formatted and accessible.
- **Wiki Generation Failed**: Check the logs in the GitHub Actions tab for detailed error messages.

### Debugging Locally

Run the following command to generate a dry run of the wiki without publishing:

```bash
git-wiki-builder --dry-run --output-dir ./debug-output
```bash

Use verbose logging for more detailed output:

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

1. **Versioning**: Update the version number in `setup.py`.
2. **Tagging**: Create a new git tag:
   ```bash
   git tag vX.Y.Z
   git push origin vX.Y.Z
```bash
3. **Publishing**: Publish to PyPI:
   ```bash
   twine upload dist/*
```bash

---

## Code Review Procedures

1. **Pull Request Review**: All pull requests must be reviewed by at least one other contributor.
2. **Review Checklist**:
  - Code adheres to PEP 8 standards.
  - Tests are included and pass.
  - Documentation is updated if necessary.
  - No unnecessary changes or commented-out code.

---

## Development Tools

- **Python**: Version 3.8 or higher.
- **PyPI**: For package management.
- **pytest**: For testing.
- **twine**: For publishing packages to PyPI.
- **GitHub Actions**: For CI/CD automation.

---

This documentation serves as a comprehensive guide for developers working on the Git Wiki Builder project. For any further questions or clarifications, please refer to the project's [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [Discussions](https://github.com/example/git-wiki-builder/discussions).
