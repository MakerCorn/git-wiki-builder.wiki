# Release Notes for Git Wiki Builder

Welcome to the **Release Notes** section of the Git Wiki Builder changelog. This document provides a comprehensive overview of the changes, improvements, and fixes made in each release of the Git Wiki Builder project. 

## Table of Contents

- [Overview](#overview)
- [Release Notes](#release-notes)
  - [Version 1.0.0](#version-100)
  - [Version 1.1.0](#version-110)
  - [Version 1.2.0](#version-120)
  - [Version 1.3.0](#version-130)
- [How to Contribute](#how-to-contribute)
- [Troubleshooting](#troubleshooting)
- [Related Links](#related-links)

## Overview

Git Wiki Builder is an AI-powered tool that automatically generates comprehensive documentation for your projects, transforming your README, documentation files, and code structure into a well-organized GitHub Wiki. This section details the evolution of the project through its release notes.

## Release Notes

### Version 1.0.0 (October 1, 2023)

- **Initial Release**: The first stable version of Git Wiki Builder.
- **Features**:
  - Automated wiki generation from README and documentation files.
  - Integration with GitHub Actions for continuous documentation updates.
  - Support for multiple project types including Python, Node.js, and Docker.
  - Basic markdown validation and auto-fixing capabilities.
  
- **Improvements**:
  - Enhanced AI content generation using GitHub's hosted models.
  - Default configuration for zero-setup experience.

### Version 1.1.0 (November 15, 2023)

- **New Features**:
  - Added support for custom configuration files (`.git-wiki-builder.yml`).
  - Introduced custom prompts for more tailored documentation generation.
  
- **Bug Fixes**:
  - Fixed issues with markdown validation causing false positives.
  - Resolved problems with API detection in certain project structures.

- **Improvements**:
  - Improved performance of the content generation process.
  - Enhanced logging for better debugging and user experience.

### Version 1.2.0 (December 20, 2023)

- **New Features**:
  - Support for multiple AI providers: OpenAI and Anthropic.
  - Added command line options for specifying AI models and providers.
  
- **Improvements**:
  - Enhanced documentation with more examples and usage scenarios.
  - Improved error handling and user feedback during the generation process.

- **Bug Fixes**:
  - Fixed issues with GitHub Actions integration not triggering on certain file changes.

### Version 1.3.0 (January 30, 2024)

- **New Features**:
  - Introduced a preview mode for local testing of wiki generation.
  - Added support for additional project types, including CI/CD configurations.

- **Improvements**:
  - Streamlined the setup process with a one-command installation script.
  - Enhanced the user interface for configuration management.

- **Bug Fixes**:
  - Resolved issues with environment variable handling in CI/CD environments.
  - Fixed bugs related to the generation of API documentation.

## How to Contribute

We welcome contributions to Git Wiki Builder! If you would like to contribute, please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them with clear messages.
4. Push your changes to your forked repository.
5. Submit a pull request detailing your changes.

For more detailed guidelines, please refer to our [Contributing Guide](CONTRIBUTING.md).

## Troubleshooting

If you encounter issues while using Git Wiki Builder, consider the following troubleshooting tips:

- **API Key Issues**: Ensure that your API keys for OpenAI or Anthropic are correctly set in your environment variables.
- **GitHub Token Problems**: Verify that your GitHub token has the necessary permissions for repository access and wiki updates.
- **Markdown Validation Errors**: If you receive validation errors, check the markdown files for formatting issues or run the validation command with `--skip-validation` to bypass it temporarily.

For a comprehensive list of common issues and their solutions, please refer to the [Troubleshooting Guide](TROUBLESHOOTING.md).

## Related Links

- [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki)
- [GitHub Repository](https://github.com/example/git-wiki-builder)
- [Report Issues](https://github.com/example/git-wiki-builder/issues)
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)

---

Thank you for using Git Wiki Builder! We hope these release notes help you understand the changes and improvements made to the project. Happy documenting!