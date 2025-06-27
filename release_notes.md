# Release Notes - Git Wiki Builder

Welcome to the **Release Notes** section of the Git Wiki Builder changelog. This document provides a comprehensive overview of the changes, enhancements, and fixes made in each release of the Git Wiki Builder project. Stay updated with the latest improvements and features to enhance your experience with our AI-powered GitHub Wiki generator.

## Table of Contents

- [Version 1.0.0](#version-100)
  - [Release Date](#release-date)
  - [New Features](#new-features)
  - [Improvements](#improvements)
  - [Bug Fixes](#bug-fixes)
- [Version 0.9.0](#version-090)
  - [Release Date](#release-date-1)
  - [New Features](#new-features-1)
  - [Improvements](#improvements-1)
  - [Bug Fixes](#bug-fixes-1)
- [Version 0.8.0](#version-080)
  - [Release Date](#release-date-2)
  - [New Features](#new-features-2)
  - [Improvements](#improvements-2)
  - [Bug Fixes](#bug-fixes-2)
- [How to Upgrade](#how-to-upgrade)
- [Troubleshooting](#troubleshooting)

## Version 1.0.0

### Release Date
**October 15, 2023**

### New Features
- **AI Model Upgrade**: Integrated the latest GitHub AI models for improved content generation.
- **Custom Configuration Options**: Users can now specify custom prompts and configuration files to tailor the documentation output.
- **Enhanced Markdown Validation**: Improved markdown validation checks to ensure generated content adheres to best practices.

### Improvements
- **Performance Optimization**: Reduced the time taken for wiki generation by optimizing the content analysis algorithm.
- **Documentation Updates**: Updated the user guide and API reference to reflect the latest features and usage instructions.

### Bug Fixes
- **Fixed Issue with Empty README**: Resolved a bug where the generator would fail if the README.md file was empty.
- **Corrected Path Handling**: Fixed issues with path resolution for nested directories in the project structure.

## Version 0.9.0

### Release Date
**September 10, 2023**

### New Features
- **Multi-language Support**: Added support for generating documentation in multiple languages.
- **API Reference Generation**: Automatically generates API documentation if OpenAPI specifications are detected in the project.

### Improvements
- **User Interface Enhancements**: Improved command-line interface for better user experience and clearer error messages.
- **Expanded Example Projects**: Added more example projects in the documentation to illustrate usage.

### Bug Fixes
- **Fixed GitHub Actions Workflow**: Resolved issues with the GitHub Actions workflow not triggering correctly on certain events.
- **Markdown Rendering Issues**: Fixed rendering issues in generated markdown files that caused formatting errors.

## Version 0.8.0

### Release Date
**August 1, 2023**

### New Features
- **Initial Release**: Launched the first version of Git Wiki Builder with core functionalities for generating GitHub wikis from project documentation.

### Improvements
- **Basic Configuration Options**: Introduced basic configuration options for users to customize the output directory and AI model.

### Bug Fixes
- **Initial Bug Fixes**: Addressed several minor bugs related to file handling and command-line arguments.

## How to Upgrade

To upgrade to the latest version of Git Wiki Builder, run the following command:

```bash
pip install --upgrade git-wiki-builder
```

Ensure that you have the necessary permissions to install packages and that your environment is set up correctly.

## Troubleshooting

### Common Issues
- **Wiki Not Generating**: Ensure that your repository has a valid README.md file and that the wiki feature is enabled in the repository settings.
- **Markdown Validation Errors**: If you encounter validation errors, check the generated markdown files for formatting issues. You can skip validation using the `--skip-validation` flag if necessary.

### Getting Help
For further assistance, please refer to the [GitHub Issues](https://github.com/example/git-wiki-builder/issues) page or consult the [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki).

---

Stay tuned for more updates and enhancements as we continue to improve Git Wiki Builder!