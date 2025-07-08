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

**Git Wiki Builder** is an AI-powered tool designed to automate the creation of GitHub wikis for projects. It analyzes project files and generates comprehensive documentation, making it easier for developers to maintain up-to-date and professional documentation.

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
   Create a `.env` file in the root directory and add the following:
   ```env
   OPENAI_API_KEY=your-openai-api-key
   GITHUB_TOKEN=your-github-token
   GITHUB_REPOSITORY=owner/repo-name
```python

## Coding Standards and Guidelines

- **Language**: Python 3.8+
- **Style Guide**: Follow [PEP 8](https://pep8.org/) for Python coding standards.
- **Docstrings**: Use Google style for docstrings.
- **Commit Messages**: Use clear and concise commit messages. Follow the format:
```python
  [type] Short description (e.g., feat: add new feature)
```python
- **Branch Naming**: Use descriptive names for branches, e.g., `feature/add-api-support`.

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
│       ├── validator.py
│       └── utils.py
├── tests/
│   └── test_git_wiki_builder.py
├── .github/
│   └── workflows/
│       └── wiki.yml
├── .env
├── .gitignore
├── LICENSE
├── README.md
└── setup.py
```yaml

### Key Components

- **src/git_wiki_builder/**: Contains the main application code.
- **tests/**: Contains unit tests for the application.
- **.github/workflows/**: Contains CI/CD workflow configurations.

## Testing Procedures

To run tests, ensure you have installed the testing dependencies. You can run the tests using `pytest`:

```bash
pytest tests/
```python

### Writing Tests

- Use `pytest` for writing tests.
- Place test files in the `tests/` directory.
- Name test files starting with `test_` and functions with `test_`.

## CI/CD Pipeline

Git Wiki Builder uses GitHub Actions for CI/CD. The workflow is defined in `.github/workflows/wiki.yml`. The pipeline includes:

1. **Triggering Events**: The pipeline runs on pushes to the `main` or `master` branches and on pull requests.
2. **Jobs**:
  - **Checkout Code**: Uses `actions/checkout` to pull the latest code.
  - **Set Up Python**: Uses `actions/setup-python` to install the required Python version.
  - **Install Dependencies**: Installs the Git Wiki Builder package.
  - **Run Git Wiki Builder**: Executes the command to generate the wiki.

## Contribution Guidelines

We welcome contributions! Please follow these steps:

1. **Fork the Repository**: Create your own copy of the repository.
2. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes and Commit**:
   ```bash
   git commit -m "feat: add your feature"
```bash
4. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
```bash
5. **Create a Pull Request**: Submit a pull request to the main repository.

## Debugging and Troubleshooting Tips

- **Verbose Logging**: Use the `--verbose` flag when running commands to get detailed logs.
- **Dry Run**: Use the `--dry-run` option to test the wiki generation without publishing.
- **Common Issues**:
  - **API Key Not Found**: Ensure that the environment variables are set correctly.
  - **Invalid GitHub Token**: Check permissions for the GitHub token.

## Build and Release Processes

1. **Build**: Ensure all tests pass before building the release.
2. **Tagging**: Use semantic versioning for tagging releases:
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
```python
3. **Publishing**: Use `twine` to publish to PyPI:
   ```bash
   python setup.py sdist bdist_wheel
   twine upload dist/*
```python

## Code Review Procedures

- **Pull Requests**: All contributions must go through a pull request.
- **Review Process**: At least one other developer should review the code before merging.
- **Comments**: Provide constructive feedback and suggestions for improvement.

## Development Tools

- **Python**: Ensure Python 3.8+ is installed.
- **IDE**: Use any IDE of your choice (e.g., VSCode, PyCharm).
- **Version Control**: Use Git for version control.
- **Testing Framework**: Use `pytest` for testing.
- **CI/CD**: GitHub Actions for CI/CD automation.

---

This documentation serves as a comprehensive guide for developers working on the Git Wiki Builder project. For any further questions or clarifications, please refer to the project's [GitHub Issues](https://github.com/example/git-wiki-builder/issues) or reach out to the community.
