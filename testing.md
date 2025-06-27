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

**Git Wiki Builder** is an AI-powered tool designed to automatically generate comprehensive documentation for GitHub projects. It analyzes project files and structures to create a well-organized GitHub Wiki, reducing the time and effort required for manual documentation.

---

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

4. **Set Environment Variables**:
   Ensure you have the following environment variables set:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # If using OpenAI
   export ANTHROPIC_API_KEY="your-anthropic-api-key"  # If using Anthropic
```python

---

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use docstrings to document all public classes and methods. Follow [Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for formatting.
- **Commit Messages**: Use clear and descriptive commit messages. Format: `type(scope): subject` (e.g., `fix(tests): correct test case for API validation`).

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
├── tests/
│   ├── test_generator.py
│   ├── test_validator.py
│   └── ...
├── .github/
│   └── workflows/
│       └── wiki.yml
├── README.md
├── LICENSE
└── .gitignore
```javascript

### Key Components:

- **src/git_wiki_builder/**: Contains the core functionality of the Git Wiki Builder.
- **tests/**: Contains unit tests for the project.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

---

## Testing Procedures

To run tests, ensure you have installed the development dependencies. You can run the tests using `pytest`:

```bash
pytest tests/
```javascript

### Writing Tests

- Use `pytest` for writing and running tests.
- Place test files in the `tests/` directory.
- Follow naming conventions: `test_*.py` for test files and `test_*` for test functions.

---

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The pipeline is defined in `.github/workflows/wiki.yml`. It triggers on pushes to the main branch and on pull requests.

### Key Steps in the CI/CD Pipeline:

1. **Checkout Code**: Uses `actions/checkout` to fetch the repository code.
2. **Set Up Python**: Uses `actions/setup-python` to set the Python version.
3. **Install Dependencies**: Installs Git Wiki Builder and its dependencies.
4. **Run Git Wiki Builder**: Executes the command to generate the wiki.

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

We welcome contributions! To contribute to Git Wiki Builder:

1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Feature Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Commit Your Changes**: Write clear commit messages.
5. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit your changes for review.

---

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to get detailed logs during execution.
- **Dry Run**: Use the `--dry-run` option to simulate the generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check the GitHub Actions logs for any errors during CI/CD execution.

---

## Build and Release Processes

1. **Build**: The project is built automatically during the CI/CD process.
2. **Release**: To create a new release:
  - Update the version in `setup.py`.
  - Commit changes and push to the main branch.
  - Create a new release on GitHub.

---

## Code Review Procedures

- **Pull Requests**: All contributions must be made through pull requests.
- **Review Process**: At least one other team member should review the code before merging.
- **Checklist**:
  - Code adheres to coding standards.
  - Tests are included for new features.
  - Documentation is updated if necessary.

---

## Development Tools

- **Code Editor**: [Visual Studio Code](https://code.visualstudio.com/)
- **Python Environment**: [Pyenv](https://github.com/pyenv/pyenv) for managing Python versions.
- **Testing Framework**: [pytest](https://docs.pytest.org/en/stable/)
- **Linting**: [flake8](https://flake8.pycqa.org/en/latest/) for code style checks.
- **Version Control**: [Git](https://git-scm.com/) for source code management.

---

This documentation serves as a comprehensive guide for developers working on Git Wiki Builder. For further information, refer to the [README.md](README.md) and other related documentation files.
