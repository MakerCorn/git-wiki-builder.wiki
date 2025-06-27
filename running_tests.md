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

**Git Wiki Builder** is an AI-powered GitHub Wiki generator that automatically creates comprehensive documentation for your projects. It analyzes your project intelligently and generates professional documentation that follows industry best practices.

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
   Create a `.env` file in the root of your project and add the following variables:
   ```env
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use [Google style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for docstrings.
- **Type Hinting**: Use type hints for function signatures to improve code readability and maintainability.

### Example of a Function with Docstring and Type Hinting

```python
def add(a: int, b: int) -> int:
    """Add two integers.

    Args:
        a (int): The first integer.
        b (int): The second integer.

    Returns:
        int: The sum of a and b.
    """
    return a + b
```text

## Project Structure and Architecture

The project follows a modular structure. Below is the directory layout and a brief description of each component:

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
│       └── tests/
│           └── test_*.py
│
├── .github/
│   └── workflows/
│       └── wiki.yml
│
├── .env
├── .gitignore
├── LICENSE
└── README.md
```bash

### Key Components

- **`src/git_wiki_builder/`**: Contains the main application code.
- **`tests/`**: Contains unit tests for the application.
- **`config.py`**: Configuration settings for the application.
- **`cli.py`**: Command-line interface for interacting with the application.

## Testing Procedures

To run tests, follow these steps:

1. **Install Testing Dependencies**:
   ```bash
   pip install pytest
```python

2. **Run Tests**:
   ```bash
   pytest
```python

3. **Test Coverage** (optional):
   Install coverage tool:
   ```bash
   pip install coverage
```python
   Run coverage:
   ```bash
   coverage run -m pytest
   coverage report
```python

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The pipeline is defined in `.github/workflows/wiki.yml`. It triggers on pushes to the main branches and runs the following steps:

1. **Checkout Code**: Uses the `actions/checkout` action to pull the latest code.
2. **Set Up Python**: Uses the `actions/setup-python` action to configure the Python environment.
3. **Install Dependencies**: Installs the Git Wiki Builder package.
4. **Generate Wiki**: Runs the `git-wiki-builder` command to generate the wiki.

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

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Feature Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Your Changes**: Implement your feature or fix.
4. **Commit Your Changes**: Write clear and concise commit messages.
   ```bash
   git commit -m "Add feature: your feature description"
```bash
5. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit a pull request to the main repository.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to enable detailed logging when running commands.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing changes.
- **Check Logs**: Review the GitHub Actions logs for errors during CI/CD runs.

### Common Issues

- **API Key Not Found**: Ensure that environment variables are set correctly.
- **Wiki Not Generating**: Check if the wiki feature is enabled in your GitHub repository settings.

## Build and Release Processes

1. **Versioning**: Follow [Semantic Versioning](https://semver.org/) for versioning releases.
2. **Release Process**:
  - Update the version in `setup.py`.
  - Commit changes and push to the main branch.
  - Create a GitHub release through the GitHub UI or CLI.

### Example of Updating Version in `setup.py`

```python
setup(
    name='git-wiki-builder',
    version='1.0.0',  # Update this version
    ...
)
```css

## Code Review Procedures

- **Pull Request Reviews**: All pull requests must be reviewed by at least one other contributor.
- **Review Checklist**:
  - Code adheres to style guidelines.
  - Tests are included or updated.
  - Documentation is updated if necessary.
  - No critical issues or bugs.

## Development Tools

- **Code Editor**: Use any code editor of your choice (e.g., Visual Studio Code, PyCharm).
- **Version Control**: Git for version control.
- **CI/CD**: GitHub Actions for continuous integration and deployment.
- **Testing**: Pytest for running tests and coverage analysis.

---

This documentation serves as a comprehensive guide for developers contributing to the Git Wiki Builder project. For any further questions or clarifications, feel free to reach out via GitHub Discussions or Issues. Happy coding!
