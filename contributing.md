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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It intelligently analyzes project files and generates a structured wiki, making documentation easier and more efficient.

## Development Environment Setup

To set up the development environment for Git Wiki Builder, follow these steps:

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

4. **Set Up Environment Variables**:
   Create a `.env` file in the project root and add your API keys:
   ```plaintext
   OPENAI_API_KEY=your_openai_api_key
   GITHUB_TOKEN=your_github_token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for docstrings.
- **Type Annotations**: Use type hints for function signatures.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [TYPE] Short description (e.g., feat: add new feature)
```javascript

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
│       ├── validator.py
│       └── ...
│
├── tests/
│   ├── test_generator.py
│   ├── test_publisher.py
│   └── ...
│
├── .github/
│   └── workflows/
│       └── wiki.yml
│
├── .env
├── .gitignore
├── LICENSE
├── README.md
└── setup.py
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow configurations.

## Testing Procedures

To run tests, ensure you have installed the testing dependencies and then execute:

```bash
pytest
```python

### Writing Tests

- Place your tests in the `tests/` directory.
- Use `pytest` as the testing framework.
- Follow the naming convention `test_*.py` for test files.

## CI/CD Pipeline

Git Wiki Builder utilizes GitHub Actions for CI/CD. The workflow is defined in `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline:

1. **Trigger**: The workflow is triggered on pushes to the `main` branch or when manually dispatched.
2. **Checkout Code**: The repository is checked out using `actions/checkout`.
3. **Set Up Python**: Python is set up using `actions/setup-python`.
4. **Install Dependencies**: The project dependencies are installed.
5. **Run Git Wiki Builder**: The command `git-wiki-builder` is executed to generate the wiki.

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

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create a personal fork of the repository.
2. **Create a Feature Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your changes and ensure they follow the coding standards.
4. **Run Tests**: Ensure all tests pass before committing.
5. **Commit and Push**:
   ```bash
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit a pull request to the `main` branch.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to enable detailed logging.
- **Dry Run**: Use the `--dry-run` option to test the generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check GitHub Actions logs for any errors during CI/CD runs.

## Build and Release Processes

1. **Build**: The project is built automatically during the CI/CD pipeline.
2. **Release**: Use GitHub Releases to tag and release new versions. Follow semantic versioning.

### Example Release Process

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```bash

## Code Review Procedures

- **Pull Requests**: All contributions must be submitted as pull requests.
- **Review Process**: At least one other developer should review the code before merging.
- **Code Quality**: Ensure the code adheres to the coding standards and passes all tests.

## Development Tools

- **Python**: [Python 3.8+](https://www.python.org/downloads/)
- **Pytest**: [Pytest Documentation](https://docs.pytest.org/en/stable/)
- **GitHub Actions**: [GitHub Actions Documentation](https://docs.github.com/en/actions)
- **Prettier**: For code formatting (if applicable).
- **VSCode**: Recommended IDE with Python extensions.

---

This documentation provides a comprehensive guide for developers working on Git Wiki Builder. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
