# Git Wiki Builder API Documentation

## Overview

The Git Wiki Builder API provides an interface for generating and managing GitHub wikis using AI-powered documentation generation. This API allows developers to automate the creation of comprehensive documentation for their projects, ensuring that wikis are always up-to-date and consistent.

### Architecture

The API is built using Python and follows a modular architecture, allowing for easy extension and maintenance. The core components include:

- **Content Analyzer**: Analyzes project files to determine structure and content.
- **AI Client**: Interacts with AI models to generate documentation.
- **Validator**: Ensures that the generated markdown adheres to formatting standards.
- **Publisher**: Handles the publishing of the generated content to the GitHub Wiki.

## Authentication

The API requires authentication via a GitHub Personal Access Token (PAT) with the following scopes:

- `repo`: Required for accessing private repositories.
- `wiki`: Required for writing to the GitHub Wiki.

### Environment Variables

| Variable          | Description                              | Required |
|-------------------|------------------------------------------|----------|
| `GITHUB_TOKEN`    | GitHub personal access token             | Yes      |
| `GITHUB_REPOSITORY` | Repository in the format `owner/repo` | Yes      |
| `OPENAI_API_KEY`  | OpenAI API key (if using OpenAI models) | No       |
| `ANTHROPIC_API_KEY` | Anthropic API key (if using Anthropic models) | No |

## API Endpoints

### 1. Generate Wiki

**Endpoint**: `/generate-wiki`

**Method**: `POST`

#### Request Parameters

| Parameter       | Type   | Description                                           | Required |
|------------------|--------|-------------------------------------------------------|----------|
| `repo_path`      | string | Path to the repository (default: current directory)  | No       |
| `config_file`    | string | Path to a custom configuration file                   | No       |
| `prompt_file`     | string | Path to a custom prompts file                         | No       |
| `output_dir`     | string | Local output directory for generated files            | No       |
| `ai_provider`    | string | AI provider to use (`github`, `openai`, `anthropic`) | No       |
| `ai_model`       | string | Specific model to use                                 | No       |
| `dry_run`        | boolean| If true, generates locally without publishing         | No       |
| `verbose`        | boolean| If true, enables detailed logging                     | No       |
| `skip_validation`| boolean| If true, skips markdown validation                    | No       |

#### Response

**Success Response**: `200 OK`

```json
{
  "message": "Wiki generated successfully",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

**Error Response**: `400 Bad Request`

```json
{
  "error": "Invalid parameters",
  "details": "Missing required parameter: repo_path"
}
```javascript

### 2. Validate Markdown

**Endpoint**: `/validate-markdown`

**Method**: `POST`

#### Request Parameters

| Parameter       | Type   | Description                                           | Required |
|------------------|--------|-------------------------------------------------------|----------|
| `markdown_content` | string | The markdown content to validate                     | Yes      |

#### Response

**Success Response**: `200 OK`

```json
{
  "message": "Markdown is valid",
  "issues": []
}
```javascript

**Error Response**: `422 Unprocessable Entity`

```json
{
  "error": "Markdown validation failed",
  "issues": [
    "Line 3: Missing heading",
    "Line 5: Unclosed code block"
  ]
}
```json

## Error Handling

The API provides standardized error responses for various failure scenarios:

- **400 Bad Request**: Indicates that the request parameters are invalid or missing.
- **401 Unauthorized**: Indicates that authentication failed, typically due to an invalid or missing `GITHUB_TOKEN`.
- **403 Forbidden**: Indicates that the authenticated user does not have permission to access the requested resource.
- **404 Not Found**: Indicates that the requested resource could not be found.
- **500 Internal Server Error**: Indicates an unexpected server error.

## Rate Limiting

The API adheres to GitHub's rate limiting policies. For authenticated requests, the limit is typically 5000 requests per hour. If the limit is exceeded, the API will respond with a `403 Forbidden` status code and a message indicating that the rate limit has been exceeded.

## SDK/Client Library Information

### Python SDK

To interact with the Git Wiki Builder API, you can use the following Python SDK:

```bash
pip install git-wiki-builder
```python

### Example Usage

```python
from git_wiki_builder import GitWikiBuilder

# Initialize the builder

builder = GitWikiBuilder(repo_path='path/to/repo', github_token='your_github_token')

# Generate the wiki

response = builder.generate_wiki()
print(response['message'])
```bash

## Interactive Examples

You can use `curl` commands to interact with the API:

### Generate Wiki Example

```bash
curl -X POST https://api.example.com/generate-wiki \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "path/to/repo",
  "output_dir": "./generated-wiki"
}'
```javascript

### Validate Markdown Example

```bash
curl -X POST https://api.example.com/validate-markdown \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_content": "# Sample Heading\n\nSome content here."
}'
```javascript

## Versioning and Backwards Compatibility

The API follows semantic versioning. Breaking changes will be documented in the release notes, and older versions will be maintained for a period to ensure backwards compatibility.

## Code Examples

For more detailed examples, please refer to the following links:

- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)
- [Example Docker App](https://github.com/example/docker-app/wiki)

---

For further assistance, please refer to the [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki) or contact support at [support@example.com](mailto:support@example.com).
