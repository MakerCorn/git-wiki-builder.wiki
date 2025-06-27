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

**Git Wiki Builder** is an AI-powered GitHub Wiki generator that automatically creates comprehensive documentation for your projects. It transforms your project's README, documentation files, and code structure into a well-organized GitHub Wiki, ensuring that your documentation is always up-to-date and follows industry best practices.

## Development Environment Setup

To set up your development environment for Git Wiki Builder, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   cd git-wiki-builder
```python

2. **Create a Virtual Environment**:
   It is recommended to use a virtual environment to manage dependencies.
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```python

3. **Install Dependencies**:
   Install the required packages using pip:
   ```bash
   pip install -e ".[dev]"
```python

4. **Set Up Environment Variables**:
   Create a `.env` file in the project root and add the necessary environment variables:
   ```plaintext
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code.
- **Docstrings**: Use docstrings for all public modules, functions, and classes.
- **Type Hinting**: Use type hints for function parameters and return types.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [Type] Short description (e.g., [Fix] Corrected typo in README)
```javascript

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
├── .gitignore
├── LICENSE
└── README.md
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit and integration tests.
- **.github/workflows/**: Contains CI/CD workflow files.
- **README.md**: Project documentation and usage instructions.

## Testing Procedures

To ensure code quality and functionality, follow these testing procedures:

1. **Run Tests**:
   Use `pytest` to run the test suite:
   ```bash
   pytest
```bash

2. **Code Coverage**:
   Generate a coverage report:
   ```bash
   pytest --cov=src/git_wiki_builder tests/
```python

3. **Linting**:
   Use `flake8` for linting:
   ```bash
   flake8 src/git_wiki_builder/
```python

## CI/CD Pipeline

The CI/CD pipeline is set up using GitHub Actions. The workflow file is located at `.github/workflows/wiki.yml`. It triggers on pushes to the main branch and when specific paths change.

### Key Steps in the Workflow:

- **Checkout Code**: Uses `actions/checkout@v4` to fetch the repository.
- **Set Up Python**: Uses `actions/setup-python@v4` to set the Python version.
- **Install Dependencies**: Installs the Git Wiki Builder package.
- **Generate Wiki**: Runs the `git-wiki-builder` command to generate the wiki.

## Contribution Guidelines

We welcome contributions! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Feature Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Your Changes**: Implement your feature or fix.
4. **Commit Your Changes**: Use clear commit messages.
5. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit a pull request to the main repository.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag to enable detailed logging during execution.
- **Dry Run**: Use the `--dry-run` option to simulate the wiki generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check the GitHub Actions logs for errors during CI/CD runs.

## Build and Release Processes

To build and release a new version of Git Wiki Builder:

1. **Update Version**: Modify the version in `setup.py`.
2. **Build the Package**:
   ```bash
   python setup.py sdist bdist_wheel
```python
3. **Upload to PyPI**:
   ```bash
   twine upload dist/*
```python

## Code Review Procedures

- **Pull Request Reviews**: All contributions must go through a pull request.
- **Review Criteria**:
  - Code quality and adherence to standards.
  - Proper documentation and comments.
  - Adequate test coverage.
- **Approval**: At least one other team member must approve the pull request before merging.

## Development Tools

- **Python**: Version 3.8 or higher
- **PyPI**: For package management
- **pytest**: For testing
- **flake8**: For linting
- **twine**: For uploading packages to PyPI
- **GitHub Actions**: For CI/CD automation

---

For further information, please refer to the [Git Wiki Builder Wiki](https://github.com/example/git-wiki-builder/wiki) or contact the maintainers via [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
