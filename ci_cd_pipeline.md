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

**Git Wiki Builder** is an AI-powered tool that automatically generates comprehensive documentation for your projects by transforming your README, documentation files, and code structure into a well-organized GitHub Wiki.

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
   Ensure you have the necessary environment variables set for your development:
   ```bash
   export GITHUB_TOKEN="your-github-token"
   export OPENAI_API_KEY="your-openai-api-key"  # If using OpenAI
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) for Python code style.
- **Docstrings**: Use Google-style docstrings for all public methods and classes.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [Type] Short description (e.g., [Fix] Corrected typo in README)
```python

## Project Structure and Architecture

The project follows a modular structure. Below is an overview of the main components:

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
```javascript

### Main Components

- **src/git_wiki_builder/**: Contains the core functionality of the Git Wiki Builder.
- **tests/**: Contains unit tests for the project.
- **.github/workflows/**: Contains CI/CD workflow files for GitHub Actions.

## Testing Procedures

To run tests for Git Wiki Builder, use the following command:

```bash
pytest
```python

### Writing Tests

- Use the `pytest` framework for writing tests.
- Place test files in the `tests/` directory.
- Follow naming conventions: `test_<module>.py`.

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The main workflow is defined in `.github/workflows/wiki.yml`.

### Key Steps in the CI/CD Pipeline

1. **Trigger**: The workflow is triggered on pushes to the `main` branch or when manually dispatched.
2. **Checkout Code**: Uses `actions/checkout` to pull the latest code.
3. **Setup Python**: Uses `actions/setup-python` to set up the Python environment.
4. **Install Dependencies**: Runs `pip install git-wiki-builder`.
5. **Generate Wiki**: Executes `git-wiki-builder` to generate the wiki documentation.

## Contribution Guidelines

We welcome contributions! To contribute to Git Wiki Builder:

1. **Fork the Repository**: Create your own fork of the repository.
2. **Create a Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/my-feature
```bash
3. **Make Changes**: Implement your changes and write tests if applicable.
4. **Commit Changes**: Follow the commit message guidelines.
5. **Push Changes**: Push your branch to your fork.
   ```bash
   git push origin feature/my-feature
```bash
6. **Create a Pull Request**: Open a pull request against the `main` branch of the original repository.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag when running commands to get detailed logs.
- **Dry Run**: Use the `--dry-run` option to test generation without publishing.
- **Check Environment Variables**: Ensure all required environment variables are set correctly.
- **Review Workflow Logs**: Check GitHub Actions logs for errors during CI/CD.

## Build and Release Processes

1. **Build**: The project is built automatically during CI/CD using GitHub Actions.
2. **Release**: Tag releases in GitHub and create release notes in the `CHANGELOG.md`.

## Code Review Procedures

- All pull requests must be reviewed by at least one other contributor before merging.
- Reviewers should check for code quality, adherence to coding standards, and test coverage.
- Use GitHub's review features to comment and approve changes.

## Development Tools

- **IDE**: Use any IDE that supports Python (e.g., PyCharm, VSCode).
- **Linting**: Use `flake8` for linting Python code.
- **Testing**: Use `pytest` for running tests.
- **Version Control**: Use Git for version control.

---

This documentation provides a comprehensive guide to developing and contributing to the Git Wiki Builder project. For further assistance, refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
