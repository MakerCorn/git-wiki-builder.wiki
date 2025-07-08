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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It intelligently analyzes project files and generates a structured GitHub Wiki, ensuring that documentation remains up-to-date and consistent.

---

## Development Environment Setup

### Prerequisites

- Python 3.8 or higher
- Git
- pip (Python package installer)

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies**
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Up Environment Variables**
   Create a `.env` file in the project root and add the following:
   ```plaintext
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

---

## Coding Standards and Guidelines

### Style Guide

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- Use 4 spaces per indentation level.
- Keep lines under 79 characters.
- Use meaningful variable and function names.

### Documentation

- Use docstrings for all public modules, functions, and classes.
- Follow the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) for docstring format.

### Commit Messages

- Use the following format for commit messages:
```python
  [type]: [subject]

  [body]
```css
  - **Type**: feat, fix, docs, style, refactor, perf, test, chore
  - **Subject**: Short summary of the change
  - **Body**: Detailed explanation (optional)

---

## Project Structure and Architecture

### Directory Structure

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
│   ├── test_validator.py
│   └── ...
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .env
├── .gitignore
├── LICENSE
├── README.md
└── setup.py
```javascript

### Architecture Overview

- **Modules**: Each module in `src/git_wiki_builder/` is responsible for a specific functionality such as configuration management, content generation, and validation.
- **CLI**: The `cli.py` module provides command-line interface functionality for user interaction.
- **AI Integration**: The `ai_client.py` module handles interactions with AI models for content generation.

---

## Testing Procedures

### Running Tests

1. **Install Testing Dependencies**
   ```bash
   pip install pytest
```python

2. **Run Tests**
   ```bash
   pytest tests/
```javascript

### Writing Tests

- Place tests in the `tests/` directory.
- Use descriptive names for test functions.
- Follow the Arrange-Act-Assert pattern for structuring tests.

---

## CI/CD Pipeline

### GitHub Actions

The CI/CD pipeline is configured using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Workflow Overview

- **Triggers**: The workflow is triggered on pushes to the `main` or `master` branches and on pull requests.
- **Steps**:
  1. Checkout the repository.
  2. Set up Python.
  3. Install dependencies.
  4. Run the `git-wiki-builder` command to generate the wiki.

### Example Workflow Configuration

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

### How to Contribute

1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Commit Your Changes**:
   ```bash
   git commit -m "feat: add new feature"
```bash
5. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit your changes for review.

### Code of Conduct

Please adhere to our [Code of Conduct](CODE_OF_CONDUCT.md) while contributing.

---

## Debugging and Troubleshooting Tips

### Common Issues

- **Environment Variable Errors**: Ensure all required environment variables are set in your `.env` file.
- **Dependency Issues**: If you encounter issues with dependencies, try reinstalling them:
  ```bash
  pip install -e ".[dev]"
```python

### Debugging Commands

- Use verbose mode to get detailed logs:
  ```bash
  git-wiki-builder --verbose
```bash

---

## Build and Release Processes

### Building the Project

To build the project for distribution, use:
```bash
python setup.py sdist bdist_wheel
```python

### Releasing

1. **Create a Release Tag**:
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```bash

2. **Publish to PyPI**:
   ```bash
   twine upload dist/*
```bash

---

## Code Review Procedures

### Review Process

1. **Pull Request Review**: All pull requests should be reviewed by at least one other contributor.
2. **Review Criteria**:
  - Code quality and adherence to style guidelines.
  - Proper documentation and tests.
  - No breaking changes without proper versioning.

### Tools

- Use GitHub's built-in review tools to comment and approve changes.

---

## Development Tools

- **Code Editor**: [Visual Studio Code](https://code.visualstudio.com/)
- **Version Control**: [Git](https://git-scm.com/)
- **Testing Framework**: [pytest](https://docs.pytest.org/en/stable/)
- **CI/CD**: [GitHub Actions](https://github.com/features/actions)
- **Package Management**: [pip](https://pip.pypa.io/en/stable/)

---

This documentation serves as a comprehensive guide for developers working on the Git Wiki Builder project. For further assistance, please refer to the project's [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [Discussions](https://github.com/example/git-wiki-builder/discussions).
