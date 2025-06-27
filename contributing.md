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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. It transforms your project’s README and code structure into a well-organized GitHub Wiki, leveraging AI to generate high-quality content.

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
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Up Environment Variables**:
   Create a `.env` file in the project root and add your API keys:
   ```plaintext
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use Google-style docstrings for all public methods and classes.
- **Type Annotations**: Utilize type hints for function parameters and return types.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [type]: [subject]
```javascript
  Where `type` can be `fix`, `feat`, `docs`, etc.

## Project Structure and Architecture

The project is structured as follows:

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
├── .env
├── README.md
└── setup.py
```javascript

### Key Components

- **src/git_wiki_builder/**: Contains the core logic and functionality of the application.
- **tests/**: Contains unit and integration tests.
- **.github/workflows/**: Contains CI/CD configuration files for GitHub Actions.

## Testing Procedures

To run tests, follow these steps:

1. **Run All Tests**:
   ```bash
   pytest
```bash

2. **Run Tests with Coverage**:
   ```bash
   pytest --cov=src/git_wiki_builder
```python

3. **Test Specific Module**:
   ```bash
   pytest tests/test_module.py
```python

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The CI/CD pipeline is defined in `.github/workflows/wiki.yml`.

### Key Steps in the Pipeline

- **Trigger**: The pipeline is triggered on pushes to the `main` branch or when manually dispatched.
- **Checkout Code**: Uses `actions/checkout` to pull the latest code.
- **Set Up Python**: Uses `actions/setup-python` to set up the Python environment.
- **Install Dependencies**: Installs the required packages.
- **Generate Wiki**: Runs the `git-wiki-builder` command to generate the documentation.

### Example CI/CD Configuration

```yaml
name: Generate Wiki Documentation

on:
  push:
    branches: [main]
    paths: ['README.md', 'docs/**', 'src/**']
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

We welcome contributions! Please follow these steps:

1. **Fork the Repository**: Click the "Fork" button on the top right of the repository page.
2. **Create a Branch**:
   ```bash
   git checkout -b feature/your-feature
```bash
3. **Make Your Changes** and commit them:
   ```bash
   git commit -m "Add your feature"
```bash
4. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature
```bash
5. **Open a Pull Request**: Go to the original repository and create a pull request.

## Debugging and Troubleshooting Tips

### Common Issues

- **API Key Not Found**:
  Ensure that your `.env` file is correctly set up and that the keys are valid.

- **GitHub Token Issues**:
  Make sure the token has the necessary permissions (repo and wiki).

### Debugging Commands

- **Verbose Logging**:
  Run the command with `--verbose` to get detailed logs:
  ```bash
  git-wiki-builder --verbose
```bash

- **Dry Run**:
  Test the generation without publishing:
  ```bash
  git-wiki-builder --dry-run --output-dir ./wiki-preview
```python

## Build and Release Processes

1. **Build the Package**:
   ```bash
   python setup.py sdist bdist_wheel
```python

2. **Upload to PyPI**:
   ```bash
   twine upload dist/*
```bash

3. **Tagging Releases**:
   Use semantic versioning for tagging releases:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
```bash

## Code Review Procedures

1. **Pull Requests**: All contributions must be made via pull requests.
2. **Review Process**:
  - At least one reviewer must approve the pull request.
  - Ensure all tests pass before merging.
  - Review for adherence to coding standards and documentation.

## Development Tools

- **Python**: Version 3.8 or higher.
- **Pytest**: For testing.
- **Twine**: For uploading packages to PyPI.
- **GitHub Actions**: For CI/CD automation.
- **VS Code**: Recommended IDE with Python extensions.

---

This documentation serves as a comprehensive guide for developers working on the Git Wiki Builder project. For any further questions or clarifications, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [open an issue](https://github.com/example/git-wiki-builder/issues).
