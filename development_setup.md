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

**Git Wiki Builder** is an AI-powered tool designed to automatically generate comprehensive documentation for GitHub projects. It transforms your project's README, documentation files, and code structure into a well-organized GitHub Wiki, ensuring that your documentation is always up-to-date and professionally structured.

## Development Environment Setup

### Prerequisites

- Python 3.8 or higher
- Git
- Access to a terminal or command line interface

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Set Up a Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies**
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Environment Variables**
   Ensure to set the necessary environment variables:
   ```bash
   export GITHUB_TOKEN="your_github_token"
   export OPENAI_API_KEY="your_openai_api_key"  # If using OpenAI
```python

## Coding Standards and Guidelines

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python coding style.
- Use meaningful variable and function names.
- Write docstrings for all public modules, functions, and classes.
- Ensure code is well-commented where necessary.
- Maintain a consistent indentation style (4 spaces).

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
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .gitignore
├── LICENSE
└── README.md
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow configurations.

## Testing Procedures

To run tests, ensure you have installed the testing dependencies. Use `pytest` to execute the tests:

```bash
pytest tests/
```python

### Writing Tests

- Follow the naming convention `test_*.py` for test files.
- Use `pytest` fixtures for setup and teardown.
- Aim for 80% code coverage.

## CI/CD Pipeline

The CI/CD pipeline is configured using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

1. **Trigger**: The workflow triggers on push events to the `main` or `master` branches and on changes to specific paths.
2. **Checkout**: Uses `actions/checkout` to pull the repository code.
3. **Setup Python**: Uses `actions/setup-python` to set up the Python environment.
4. **Install Dependencies**: Installs the required packages.
5. **Run Git Wiki Builder**: Executes the command to generate the wiki.

### Example Workflow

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

## Contribution Guidelines

We welcome contributions! Please follow these steps:
1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Commit Your Changes**: Write clear commit messages.
   ```bash
   git commit -m "Add feature X"
```bash
5. **Push to Your Fork**:
   ```bash
   git push origin feature/my-feature
```bash
6. **Create a Pull Request**: Submit your changes for review.

## Debugging and Troubleshooting Tips

- Use `--verbose` flag for detailed output when running commands.
- Check the logs in the GitHub Actions tab for CI/CD issues.
- If you encounter errors, ensure all environment variables are set correctly.
- For local testing, use `--dry-run` to simulate the wiki generation without publishing.

## Build and Release Processes

1. **Build**: Ensure all tests pass before merging to the main branch.
2. **Release**: Tag the release in GitHub and create a corresponding release note.
3. **Publish**: The CI/CD pipeline will automatically publish the wiki upon merging changes.

## Code Review Procedures

- All pull requests must be reviewed by at least one other contributor.
- Ensure that the code adheres to the coding standards.
- Check for adequate test coverage and documentation updates.

## Development Tools

- **Python**: Programming language used for development.
- **Git**: Version control system.
- **Pytest**: Testing framework.
- **GitHub Actions**: CI/CD tool for automation.
- **VS Code**: Recommended code editor with Python support.

For further information, refer to the [Git Wiki Builder Wiki](https://github.com/example/git-wiki-builder/wiki) and the [issues page](https://github.com/example/git-wiki-builder/issues) for any questions or concerns.
