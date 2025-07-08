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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It intelligently analyzes project files and generates a structured wiki, ensuring that documentation is always up-to-date and consistent.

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
   Configure necessary environment variables for local development:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export GITHUB_TOKEN="your-github-token"
   export GITHUB_REPOSITORY="owner/repo-name"
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for docstrings.
- **Type Annotations**: Use type hints for function signatures to improve code readability and maintainability.
- **Commit Messages**: Use clear and descriptive commit messages. Follow the format:
```python
  [TYPE] Subject line (max 50 chars)

  Detailed description (if necessary).
```text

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
│   ├── test_generator.py
│   ├── test_publisher.py
│   └── ...
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
└── README.md
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main source code for the application.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow configurations.

## Testing Procedures

To run tests for the Git Wiki Builder, use the following command:

```bash
pytest
```python

### Writing Tests

- Place your tests in the `tests/` directory.
- Use `pytest` framework for writing and running tests.
- Follow the naming convention `test_*.py` for test files.

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The workflow is defined in `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

1. **Trigger**: The workflow is triggered on push events to the main branch or when a pull request is created.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Set Up Python**: Uses `actions/setup-python` to configure the Python environment.
4. **Install Dependencies**: Installs the required packages.
5. **Run Tests**: Executes the test suite to ensure code quality.
6. **Generate Wiki**: Runs the `git-wiki-builder` command to generate and publish the wiki.

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create a personal fork of the repository.
2. **Create a Branch**: Use a descriptive branch name for your feature or bug fix.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your changes and ensure they follow the coding standards.
4. **Run Tests**: Ensure all tests pass before submitting a pull request.
5. **Submit a Pull Request**: Provide a clear description of your changes and why they are necessary.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag when running `git-wiki-builder` to get detailed logs.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing changes.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review GitHub Actions Logs**: If the CI/CD pipeline fails, check the logs in the Actions tab of the repository for detailed error messages.

## Build and Release Processes

1. **Build**: Ensure all dependencies are installed and tests are passing.
2. **Release**: Tag the release in Git and push to the main branch.
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```bash

## Code Review Procedures

- **Pull Request Review**: All contributions must go through a pull request.
- **Review Checklist**:
  - Code adheres to PEP 8 standards.
  - Tests are included and passing.
  - Documentation is updated if necessary.
  - No unnecessary code or comments.

## Development Tools

- **Code Editor**: Use any code editor of your choice (e.g., VSCode, PyCharm).
- **Version Control**: Git for version control.
- **Testing Framework**: [pytest](https://docs.pytest.org/en/stable/) for running tests.
- **CI/CD**: GitHub Actions for continuous integration and deployment.

---

This documentation serves as a comprehensive guide for developers working on Git Wiki Builder. For any questions or further assistance, please refer to the [Support & Resources](https://github.com/example/git-wiki-builder/wiki) section of the project.
