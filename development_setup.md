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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It analyzes your project's structure and generates a well-organized GitHub Wiki, enhancing the documentation process and ensuring it remains up-to-date.

---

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
   Create a `.env` file in the root directory and add the following:
   ```env
   OPENAI_API_KEY=your_openai_api_key
   GITHUB_TOKEN=your_github_token
   GITHUB_REPOSITORY=owner/repo-name
```python

---

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use docstrings for all public modules, functions, and classes. Follow the [Google Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings).
- **Type Annotations**: Use type hints for function signatures to improve code readability.
- **Commit Messages**: Use clear and descriptive commit messages. Follow the format:
```python
  [type]: [subject]
  
  [body]
```text
  Where `type` can be `feat`, `fix`, `docs`, etc.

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
├── .env
├── .gitignore
├── LICENSE
├── README.md
└── setup.py
```text

### Key Components:

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.env**: Environment variables for local development.
- **README.md**: Project documentation and usage instructions.

---

## Testing Procedures

To run tests for Git Wiki Builder, follow these steps:

1. **Install Testing Dependencies**:
   Ensure you have the testing dependencies installed:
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
   pytest --cov=src/git_wiki_builder tests/
```python

---

## CI/CD Pipeline

Git Wiki Builder utilizes GitHub Actions for CI/CD. The workflow is defined in `.github/workflows/wiki.yml`.

### Key Features:

- **Triggers**: The workflow is triggered on pushes to the `main` branch and on pull requests.
- **Steps**:
  - Checkout the repository.
  - Set up Python.
  - Install dependencies.
  - Run the `git-wiki-builder` command to generate the wiki.

### Example Workflow Configuration:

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

1. **Fork the Repository**: Create a personal fork of the repository.
2. **Create a Branch**: Use a descriptive branch name for your feature or bug fix.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your changes and ensure they follow the coding standards.
4. **Run Tests**: Ensure all tests pass before submitting a pull request.
5. **Submit a Pull Request**: Provide a clear description of your changes and why they are necessary.

---

## Debugging and Troubleshooting Tips

### Common Issues:

- **API Key Errors**: Ensure your API keys are correctly set in the `.env` file.
- **GitHub Token Issues**: Check that your GitHub token has the necessary permissions.
- **Wiki Not Generating**: Verify that the workflow is enabled in your GitHub repository settings.

### Debugging Commands:

- Use verbose logging to get more information:
  ```bash
  git-wiki-builder --verbose
```bash

---

## Build and Release Processes

1. **Build**: Ensure all dependencies are installed and tests are passing.
2. **Release**: Tag the release in Git and push to the main branch.
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
```python

3. **Publish**: If applicable, publish to PyPI:
   ```bash
   python setup.py sdist bdist_wheel
   twine upload dist/*
```python

---

## Code Review Procedures

1. **Pull Request Review**: All contributions must be submitted via a pull request.
2. **Review Criteria**:
  - Code quality and adherence to standards.
  - Proper documentation and comments.
  - Successful completion of all tests.
3. **Approval**: At least one other team member must approve the pull request before merging.

---

## Development Tools

- **Python**: [Python 3.8+](https://www.python.org/downloads/)
- **Package Management**: [pip](https://pip.pypa.io/en/stable/)
- **Testing Framework**: [pytest](https://docs.pytest.org/en/stable/)
- **CI/CD**: [GitHub Actions](https://docs.github.com/en/actions)
- **Code Quality**: [flake8](https://flake8.pycqa.org/en/latest/)

---

This documentation provides a comprehensive overview of the development practices and procedures for Git Wiki Builder. For any further questions or clarifications, please refer to the project's [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or contact the maintainers.
