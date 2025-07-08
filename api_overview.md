# Git Wiki Builder API Documentation

## Overview

Git Wiki Builder is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. This API documentation provides a detailed overview of the endpoints, methods, parameters, and responses available for interacting with the Git Wiki Builder.

## Architecture

The Git Wiki Builder API is built using Python and follows a modular architecture. The core components include:

- **Content Analyzer**: Analyzes project files to extract relevant information.
- **AI Client**: Interfaces with AI models to generate documentation content.
- **Validator**: Ensures that the generated markdown is valid and well-structured.
- **Publisher**: Publishes the generated content to the GitHub Wiki.

## Authentication and Authorization

To interact with the Git Wiki Builder API, you need to authenticate using a GitHub Personal Access Token. This token should have the `repo` and `wiki` permissions.

### Environment Variables

| Variable         | Description                                    | Required |
|------------------|------------------------------------------------|----------|
| `GITHUB_TOKEN`   | GitHub Personal Access Token                   | Yes      |
| `GITHUB_REPOSITORY` | Repository name in the format `owner/repo` | Yes      |

## API Endpoints

### 1. Generate Wiki Documentation

**Endpoint**: `/generate`

**Method**: `POST`

#### Parameters

| Parameter        | Type   | Description                                      | Required |
|------------------|--------|--------------------------------------------------|----------|
| `repo_path`      | string | Path to the repository (default: current directory) | No       |
| `config_file`    | string | Path to a custom configuration file              | No       |
| `prompt_file`    | string | Path to a custom prompt file                     | No       |
| `output_dir`     | string | Local output directory for generated wiki files  | No       |
| `ai_provider`    | string | AI provider to use (`github`, `openai`, `anthropic`) | No       |
| `ai_model`       | string | Specific AI model to use                         | No       |
| `dry_run`        | boolean| If true, performs a dry run without publishing   | No       |
| `verbose`        | boolean| If true, enables detailed logging                | No       |
| `skip_validation`| boolean| If true, skips markdown validation               | No       |

#### Request Example

```bash
curl -X POST https://api.example.com/generate \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "repo_path": "./my-project",
    "config_file": ".git-wiki-builder.yml",
    "prompt_file": "custom-prompts.yml",
    "output_dir": "./generated-wiki",
    "ai_provider": "openai",
    "ai_model": "gpt-4",
    "dry_run": false,
    "verbose": true
  }'
```javascript

#### Response Example

```json
{
  "status": "success",
  "message": "Wiki documentation generated successfully.",
  "output_path": "./generated-wiki"
}
```text

### 2. Validate Markdown

**Endpoint**: `/validate`

**Method**: `POST`

#### Parameters

| Parameter    | Type   | Description                                   | Required |
|--------------|--------|-----------------------------------------------|----------|
| `markdown`   | string | Markdown content to validate                  | Yes      |

#### Request Example

```bash
curl -X POST https://api.example.com/validate \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "markdown": "# Sample Markdown\nThis is a sample content."
  }'
```javascript

#### Response Example

```json
{
  "status": "success",
  "valid": true,
  "errors": []
}
```text

### 3. Publish Wiki

**Endpoint**: `/publish`

**Method**: `POST`

#### Parameters

| Parameter        | Type   | Description                                      | Required |
|------------------|--------|--------------------------------------------------|----------|
| `output_dir`     | string | Directory containing the generated wiki files    | Yes      |

#### Request Example

```bash
curl -X POST https://api.example.com/publish \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "output_dir": "./generated-wiki"
  }'
```javascript

#### Response Example

```json
{
  "status": "success",
  "message": "Wiki published successfully."
}
```javascript

## Error Handling and Status Codes

| Status Code | Description                                   |
|-------------|-----------------------------------------------|
| 200         | OK - The request was successful.              |
| 400         | Bad Request - The request was invalid.        |
| 401         | Unauthorized - Authentication failed.         |
| 403         | Forbidden - Insufficient permissions.         |
| 404         | Not Found - The requested resource was not found. |
| 500         | Internal Server Error - An unexpected error occurred. |

## Rate Limiting

The Git Wiki Builder API is subject to GitHub's rate limiting policies. Ensure that your application handles rate limit responses appropriately. For more information, refer to the [GitHub API Rate Limiting documentation](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting).

## SDK/Client Library Information

To facilitate interaction with the Git Wiki Builder API, you can use the following SDKs:

- **Python SDK**: Available via PyPI. Install using:
  ```bash
  pip install git-wiki-builder-sdk
```python

- **JavaScript SDK**: Available via npm. Install using:
  ```bash
  npm install git-wiki-builder-sdk
```javascript

## Interactive Examples

### cURL Commands

Here are some interactive examples using cURL:

1. **Generate Wiki Documentation**:
   ```bash
   curl -X POST https://api.example.com/generate -H "Authorization: token YOUR_GITHUB_TOKEN" -d '{...}'
```bash

2. **Validate Markdown**:
   ```bash
   curl -X POST https://api.example.com/validate -H "Authorization: token YOUR_GITHUB_TOKEN" -d '{...}'
```bash

3. **Publish Wiki**:
   ```bash
   curl -X POST https://api.example.com/publish -H "Authorization: token YOUR_GITHUB_TOKEN" -d '{...}'
```bash

## Versioning and Backwards Compatibility

The Git Wiki Builder API follows [Semantic Versioning](https://semver.org/). Breaking changes will be documented in the release notes, and previous versions will be maintained for a limited time to ensure backwards compatibility.

## Code Examples

For more detailed examples and usage, please refer to the following links:

- [Python Example](https://github.com/example/python-project/wiki)
- [Node.js Example](https://github.com/example/nodejs-api/wiki)
- [Docker Example](https://github.com/example/docker-app/wiki)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API. For further assistance, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
