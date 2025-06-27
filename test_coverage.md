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

**Git Wiki Builder** is an AI-powered tool designed to automatically generate comprehensive documentation for GitHub projects. It analyzes project files and structures, producing a well-organized GitHub Wiki that adheres to industry best practices.

---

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

4. **Set Environment Variables**:
   Ensure you have the following environment variables set:
   ```bash
   export GITHUB_TOKEN="your_github_token"
   export OPENAI_API_KEY="your_openai_api_key"  # If using OpenAI
   export ANTHROPIC_API_KEY="your_anthropic_api_key"  # If using Anthropic
```python

---

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python coding standards.
- **Docstrings**: Use [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for all public methods and classes.
- **Naming Conventions**:
  - Use `snake_case` for variables and functions.
  - Use `CamelCase` for class names.
- **Commit Messages**: Use the following format for commit messages:
```python
  [TYPE] Short description of the change
```python
  Where `TYPE` can be `feat`, `fix`, `docs`, `style`, `refactor`, `test`, or `chore`.

---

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
│   └── test_git_wiki_builder.py
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```javascript

### Architecture Overview

- **src/git_wiki_builder/**: Contains the core functionality of the Git Wiki Builder.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD configuration files for GitHub Actions.
- **README.md**: Project documentation and usage instructions.

---

## Testing Procedures

To run tests for Git Wiki Builder, follow these steps:

1. **Install Testing Dependencies** (if not already installed):
   ```bash
   pip install pytest pytest-cov
```python

2. **Run Tests**:
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

3. **Check Coverage**:
   Coverage reports will be generated, showing which parts of the code are tested.

---

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The CI/CD pipeline is defined in the `.github/workflows/wiki.yml` file.

### Key Steps in the CI/CD Pipeline:

1. **Trigger**: The workflow runs on pushes to the `main` branch and on pull requests.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Set Up Python**: Uses `actions/setup-python` to set the Python version.
4. **Install Dependencies**: Installs the Git Wiki Builder package.
5. **Generate Wiki**: Runs the `git-wiki-builder` command to generate and publish the wiki.

### Example Workflow File:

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

We welcome contributions to Git Wiki Builder! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Branch**: Use a descriptive branch name for your feature or bug fix.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your changes and ensure they adhere to coding standards.
4. **Run Tests**: Ensure all tests pass before submitting your changes.
5. **Submit a Pull Request**: Provide a clear description of your changes and why they are needed.

---

## Debugging and Troubleshooting Tips

When encountering issues, consider the following:

1. **Verbose Logging**: Run the command with the `--verbose` flag to get detailed logs.
   ```bash
   git-wiki-builder --verbose
```bash

2. **Dry Run**: Use the `--dry-run` option to simulate the generation without publishing.
   ```bash
   git-wiki-builder --dry-run
```bash

3. **Check Environment Variables**: Ensure all required environment variables are set correctly.

4. **Review Logs**: Check GitHub Actions logs for any errors if running in CI/CD.

5. **Common Errors**:
  - **API Key Issues**: Ensure your API keys are valid and have the necessary permissions.
  - **Repository Access**: Verify that the GitHub token has access to the repository.

---

## Build and Release Processes

1. **Build**: The build process is handled automatically during the CI/CD pipeline when changes are pushed to the main branch.
2. **Release**: To create a new release:
  - Tag the commit with a version number.
  - Push the tag to the repository.
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
```bash

3. **Changelog**: Update the `CHANGELOG.md` with details of the changes made in the release.

---

## Code Review Procedures

1. **Pull Request Review**: All pull requests should be reviewed by at least one other contributor.
2. **Review Checklist**:
  - Ensure code adheres to coding standards.
  - Check for adequate test coverage.
  - Validate that the code is well-documented.
  - Ensure that no unnecessary changes are included.

3. **Approval**: Once reviewed, the pull request can be approved and merged into the main branch.

---

## Development Tools

- **Python**: Version 3.8 or higher.
- **IDE**: Recommended IDEs include [PyCharm](https://www.jetbrains.com/pycharm/) or [Visual Studio Code](https://code.visualstudio.com/).
- **Testing**: [pytest](https://docs.pytest.org/en/stable/) for testing framework.
- **Linting**: Use [flake8](https://flake8.pycqa.org/en/latest/) for code linting.
- **Version Control**: [Git](https://git-scm.com/) for version control.

---

This documentation provides a comprehensive overview of the development processes and guidelines for contributing to the Git Wiki Builder project. For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
