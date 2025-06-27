# Git Wiki Builder Installation Documentation

## Table of Contents
- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Using pip](#using-pip)
  - [Using conda](#using-conda)
  - [From Source](#from-source)
- [Platform-Specific Instructions](#platform-specific-instructions)
  - [Windows](#windows)
  - [macOS](#macos)
  - [Linux](#linux)
- [Dependency Installation](#dependency-installation)
- [Verification Steps](#verification-steps)
- [Troubleshooting Common Installation Issues](#troubleshooting-common-installation-issues)
- [Related Documentation](#related-documentation)

## Overview

Git Wiki Builder is an AI-powered tool designed to automate the creation of comprehensive documentation for your projects by transforming your README, documentation files, and code structure into a well-organized GitHub Wiki.

## System Requirements

- **Python Version**: 3.8 or higher
- **Operating System**: Windows, macOS, or Linux
- **Internet Connection**: Required for downloading dependencies and using AI features

## Installation Methods

### Using pip

The recommended method to install Git Wiki Builder is via `pip`, the Python package manager.

```bash
pip install git-wiki-builder
```

### Using conda

If you prefer using `conda`, you can create a new environment and install Git Wiki Builder as follows:

```bash
conda create -n git-wiki-builder python=3.11
conda activate git-wiki-builder
pip install git-wiki-builder
```

### From Source

To install Git Wiki Builder from the source code, follow these steps:

1. Clone the repository:

   ```bash
   git clone https://github.com/example/git-wiki-builder.git
   ```

2. Navigate to the cloned directory:

   ```bash
   cd git-wiki-builder
   ```

3. Install the package in editable mode:

   ```bash
   pip install -e .
   ```

## Platform-Specific Instructions

### Windows

1. Open Command Prompt or PowerShell.
2. Ensure Python and pip are installed. You can verify this by running:

   ```bash
   python --version
   pip --version
   ```

3. Follow the installation method of your choice (pip or conda).

### macOS

1. Open Terminal.
2. Ensure Python and pip are installed. You can verify this by running:

   ```bash
   python3 --version
   pip3 --version
   ```

3. Follow the installation method of your choice (pip or conda).

### Linux

1. Open Terminal.
2. Ensure Python and pip are installed. You can verify this by running:

   ```bash
   python3 --version
   pip3 --version
   ```

3. Follow the installation method of your choice (pip or conda).

## Dependency Installation

Git Wiki Builder has several dependencies that will be installed automatically when you install the package. These dependencies include:

- `python-dotenv`
- `pathspec`
- `jinja2`
- `gitpython`
- `rich`
- `anthropic`
- `click`
- `requests`
- `openai`
- `pyyaml`

If you encounter any issues with dependencies, you can manually install them using pip:

```bash
pip install python-dotenv pathspec jinja2 gitpython rich anthropic click requests openai pyyaml
```

## Verification Steps

To verify that Git Wiki Builder has been installed correctly, run the following command:

```bash
git-wiki-builder --help
```

If the installation was successful, you should see the help documentation for Git Wiki Builder.

## Troubleshooting Common Installation Issues

### Issue: `pip` command not found

**Solution**: Ensure that Python and pip are installed and added to your system's PATH. You can download Python from [python.org](https://www.python.org/downloads/).

### Issue: Permission denied during installation

**Solution**: Try running the installation command with elevated permissions. On Windows, you can run Command Prompt as an Administrator. On macOS and Linux, prepend `sudo` to the installation command:

```bash
sudo pip install git-wiki-builder
```

### Issue: Missing dependencies

**Solution**: If you encounter errors related to missing dependencies, try reinstalling the package or manually installing the dependencies listed above.

### Issue: Environment variable not set

**Solution**: Ensure that you have set the necessary environment variables (e.g., `OPENAI_API_KEY`, `GITHUB_TOKEN`, `GITHUB_REPOSITORY`) as described in the [Git Wiki Builder documentation](https://github.com/example/git-wiki-builder/wiki).

## Related Documentation

- [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder)
- [Git Wiki Builder Usage Guide](https://github.com/example/git-wiki-builder/wiki/Usage-Guide)
- [Contributing to Git Wiki Builder](https://github.com/example/git-wiki-builder/blob/main/CONTRIBUTING.md)

---

This documentation provides a comprehensive guide to installing Git Wiki Builder. If you have any further questions or issues, please refer to the related documentation or reach out for support.