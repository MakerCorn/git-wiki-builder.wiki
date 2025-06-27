# Git Wiki Builder API Documentation

## Overview

The **Git Wiki Builder** API allows developers to automate the generation of GitHub wikis using AI. This API is designed to transform project documentation into a structured and comprehensive wiki format, enhancing the accessibility and usability of project information.

### Architecture

The API is built on a modular architecture, consisting of various components that handle different aspects of wiki generation:

- **Content Analyzer**: Analyzes the project structure and existing documentation.
- **AI Client**: Interacts with AI models to generate content.
- **Validator**: Ensures the generated markdown adheres to formatting standards.
- **Publisher**: Commits the generated content to the GitHub wiki repository.
- **CLI**: Command-line interface for user interaction.

## Authentication and Authorization

The API requires a valid GitHub token for authentication. This token must have the following permissions:

- `repo`: Read access to repository contents.
- `wiki`: Write access to the wiki.

### Environment Variables

| Variable            | Description                                     | Required |
|---------------------|-------------------------------------------------|----------|
| `GITHUB_TOKEN`      | GitHub personal access token                    | Yes      |
| `GITHUB_REPOSITORY` | Repository name in the format `owner/repo`     | Yes      |

## Endpoints

### 1. Generate Wiki

**Method**: `POST`  
**Endpoint**: `/generate-wiki`

#### Parameters

| Parameter         | Type   | Description                                      | Required |
|--------------------|--------|--------------------------------------------------|----------|
| `repo_path`        | string | Path to the repository (default: current directory) | No       |
| `config_file`      | string | Path to a custom configuration file              | No       |
| `prompt_file`      | string | Path to custom prompt templates                   | No       |
| `output_dir`       | string | Local output directory for generated files       | No       |
| `ai_provider`      | string | AI provider to use (options: `github`, `openai`, `anthropic`) | No       |
| `ai_model`         | string | Specific model to use (optional)                 | No       |
| `dry_run`          | boolean| If true, generates locally without publishing     | No       |
| `verbose`          | boolean| Enable detailed logging                           | No       |
| `skip_validation`  | boolean| Skip markdown validation                          | No       |

#### Request Example

```bash
curl -X POST "https://api.example.com/generate-wiki" \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/repo",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml",
  "output_dir": "./wiki-output",
  "ai_provider": "openai",
  "ai_model": "gpt-4",
  "dry_run": true,
  "verbose": true
}'
```javascript

#### Response

```json
{
  "status": "success",
  "message": "Wiki generated successfully.",
  "output_dir": "./wiki-output"
}
```text

### 2. Validate Markdown

**Method**: `POST`  
**Endpoint**: `/validate-markdown`

#### Parameters

| Parameter         | Type   | Description                                      | Required |
|--------------------|--------|--------------------------------------------------|----------|
| `markdown_file`    | string | Path to the markdown file to validate            | Yes      |

#### Request Example

```bash
curl -X POST "https://api.example.com/validate-markdown" \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_file": "./wiki-output/Home.md"
}'
```javascript

#### Response

```json
{
  "status": "success",
  "valid": true,
  "errors": []
}
```text

### 3. Publish Wiki

**Method**: `POST`  
**Endpoint**: `/publish-wiki`

#### Parameters

| Parameter         | Type   | Description                                      | Required |
|--------------------|--------|--------------------------------------------------|----------|
| `output_dir`       | string | Directory containing the generated wiki files    | Yes      |

#### Request Example

```bash
curl -X POST "https://api.example.com/publish-wiki" \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "output_dir": "./wiki-output"
}'
```javascript

#### Response

```json
{
  "status": "success",
  "message": "Wiki published successfully."
}
```javascript

## Error Handling

The API provides standardized error responses for various scenarios:

### Common Error Responses

| Status Code | Error Message                                   | Description                                      |
|-------------|-------------------------------------------------|--------------------------------------------------|
| 400         | "Invalid parameters"                            | One or more parameters are missing or invalid.   |
| 401         | "Unauthorized"                                  | Authentication failed. Check your GitHub token.  |
| 404         | "Repository not found"                          | The specified repository does not exist.         |
| 422         | "Validation errors"                             | Markdown validation failed.                       |
| 500         | "Internal server error"                         | An unexpected error occurred on the server.      |

## Rate Limiting

The API is subject to GitHub's rate limiting. Ensure that your application handles rate limit responses gracefully. The standard rate limit for authenticated requests is 5000 requests per hour.

## SDK/Client Library Information

To facilitate integration, a Python SDK is available for interacting with the Git Wiki Builder API.

### Installation

```bash
pip install git-wiki-builder-sdk
```python

### Usage Example

```python
from git_wiki_builder_sdk import GitWikiBuilder

builder = GitWikiBuilder(github_token='YOUR_GITHUB_TOKEN')

# Generate Wiki

response = builder.generate_wiki(repo_path='/path/to/repo')
print(response)

# Validate Markdown

validation = builder.validate_markdown('./wiki-output/Home.md')
print(validation)

# Publish Wiki

publish_response = builder.publish_wiki('./wiki-output')
print(publish_response)
```bash

## Versioning and Backwards Compatibility

The API follows semantic versioning. Breaking changes will be documented in the release notes, and backward compatibility will be maintained for minor and patch updates.

## Interactive Examples

You can test the API endpoints using the following curl commands:

- **Generate Wiki**:
  ```bash
  curl -X POST "https://api.example.com/generate-wiki" \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "repo_path": "/path/to/repo" }'
```javascript

- **Validate Markdown**:
  ```bash
  curl -X POST "https://api.example.com/validate-markdown" \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "markdown_file": "./wiki-output/Home.md" }'
```javascript

- **Publish Wiki**:
  ```bash
  curl -X POST "https://api.example.com/publish-wiki" \
  -H "Authorization: token YOUR_GITHUB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "output_dir": "./wiki-output" }'
```javascript

## Conclusion

Git Wiki Builder API provides a powerful way to automate the generation and management of GitHub wikis. By leveraging AI and a structured approach, it enhances the documentation process, making it easier for developers to maintain comprehensive project documentation.

For more information, visit the [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder).
