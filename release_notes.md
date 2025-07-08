# Release Notes for Git Wiki Builder

Welcome to the **Release Notes** section of the Git Wiki Builder's changelog. This document provides a comprehensive overview of the changes, enhancements, and fixes made in each release of the Git Wiki Builder project. Keeping track of these changes will help you stay informed about the latest features and improvements.

## Table of Contents

- [Versioning](#versioning)
- [Release Notes](#release-notes)
  - [Version 1.0.0](#version-100)
  - [Version 1.1.0](#version-110)
  - [Version 1.2.0](#version-120)
- [How to Contribute](#how-to-contribute)
- [Troubleshooting](#troubleshooting)
- [Related Links](#related-links)

## Versioning

Git Wiki Builder follows [Semantic Versioning](https://semver.org/) (SemVer). Each version number consists of three parts: **MAJOR.MINOR.PATCH**.

- **MAJOR** version: Increments when there are incompatible API changes.
- **MINOR** version: Increments when functionality is added in a backward-compatible manner.
- **PATCH** version: Increments when backward-compatible bug fixes are introduced.

## Release Notes

### Version 1.0.0 (October 1, 2023)

- **Initial Release**: Launched the Git Wiki Builder with core functionalities.
- **Features**:
  - Automated generation of GitHub Wiki from project README and documentation.
  - AI-powered content creation using GitHub's hosted models.
  - Zero configuration setup with sensible defaults.
  - Comprehensive wiki structure including Home, Getting Started, User Guide, API Reference, Development, Deployment, FAQ, and Changelog.
- **Installation**:
  - Available via PyPI: `pip install git-wiki-builder`.
- **Documentation**: Complete user guide and examples provided.

### Version 1.1.0 (October 15, 2023)

- **Enhancements**:
  - Added support for custom configuration files (`.git-wiki-builder.yml`).
  - Introduced the ability to specify custom prompts for AI content generation.
  - Improved markdown validation and auto-fixing capabilities.
- **Bug Fixes**:
  - Fixed issues with incorrect API detection in certain project structures.
  - Resolved bugs related to environment variable handling.
- **Documentation Updates**: Expanded examples and troubleshooting sections.

### Version 1.2.0 (October 30, 2023)

- **New Features**:
  - Added support for alternative AI providers (OpenAI and Anthropic).
  - Introduced a dry-run mode for local testing without publishing.
  - Enhanced logging capabilities for better debugging.
- **Improvements**:
  - Optimized the content analysis algorithm for better accuracy.
  - Improved the user interface of the generated wiki.
- **Bug Fixes**:
  - Fixed issues with GitHub Actions integration for private repositories.
  - Resolved markdown formatting issues in generated content.
- **Documentation Updates**: Added detailed sections on advanced usage and custom prompts.

## How to Contribute

We welcome contributions to Git Wiki Builder! If you would like to contribute, please follow these steps:

1. **Fork the Repository**: Create a personal copy of the repository.
2. **Create a Branch**: Use a descriptive name for your branch.
   ```bash
   git checkout -b feature/your-feature-name
```bash
3. **Make Changes**: Implement your feature or fix.
4. **Commit Your Changes**: Write a clear commit message.
   ```bash
   git commit -m "Add new feature or fix"
```bash
5. **Push to Your Branch**:
   ```bash
   git push origin feature/your-feature-name
```bash
6. **Create a Pull Request**: Submit your changes for review.

For more details, please refer to our [Contributing Guide](CONTRIBUTING.md).

## Troubleshooting

If you encounter issues while using Git Wiki Builder, consider the following troubleshooting tips:

- **Common Issues**:
  - **"No README file found"**: Ensure that your project has a `README.md` file in the root directory.
  - **"Invalid GitHub token"**: Verify that your GitHub token has the necessary permissions.
  - **"Wiki generation failed"**: Check if your repository is public or configure an alternative AI provider.

- **Debugging**: Enable verbose logging to get more detailed error messages:
  ```bash
  git-wiki-builder --verbose
```bash

## Related Links

- [GitHub Repository](https://github.com/example/git-wiki-builder)
- [Documentation Wiki](https://github.com/example/git-wiki-builder/wiki)
- [Report Issues](https://github.com/example/git-wiki-builder/issues)
- [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions)

---

Stay updated with the latest changes and improvements to Git Wiki Builder. Happy documenting!
