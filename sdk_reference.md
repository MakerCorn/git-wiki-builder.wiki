# Git Wiki Builder API Documentation

## Overview

The **Git Wiki Builder API** provides a powerful interface for generating and managing GitHub wikis for your projects. This API leverages AI to create comprehensive documentation from your existing project files, ensuring that your wiki is always up-to-date and well-structured.

### Architecture

The API is designed to interact with your GitHub repository and utilize AI models to analyze your project structure and generate documentation. The core components include:

- **Content Analyzer**: Scans your project files for relevant information.
- **AI Client**: Interfaces with AI models to generate content.
- **Validator**: Ensures that the generated markdown is valid and well-structured.
- **Publisher**: Commits the generated content to the GitHub wiki.

## Authentication

To use the Git Wiki Builder API, you need to authenticate using a GitHub Personal Access Token. This token must have the following scopes:

- `repo`: Grants access to the repository.
- `wiki`: Allows the creation and modification of wiki pages.

### Environment Variables

| Variable         | Description                          | Required |
|------------------|--------------------------------------|----------|
| `GITHUB_TOKEN`   | GitHub personal access token         | Yes      |
| `GITHUB_REPOSITORY` | Repository in the format `owner/repo` | Yes      |

## API Endpoints

### 1. Generate Wiki Documentation

**Endpoint**: `/generate`

**Method**: `POST`

**Description**: Generates the wiki documentation based on the current state of the repository.

#### Request Parameters

| Parameter         | Type   | Description                                     | Required |
|-------------------|--------|-------------------------------------------------|----------|
| `ai_provider`     | string | The AI provider to use (e.g., `github`, `openai`, `anthropic`) | No       |
| `ai_model`        | string | The specific AI model to use (default: `gpt-4o-mini`) | No       |
| `dry_run`         | boolean| If true, generates the documentation without publishing it | No       |
| `output_dir`      | string | Local directory to save generated files (if `dry_run` is true) | No       |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "message": "Wiki documentation generated successfully.",
  "output_dir": "./wiki-output",
  "files": [
    "Home.md",
    "Getting_Started.md",
    "User_Guide.md"
  ]
}
```javascript

#### Example Request

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "ai_provider": "github",
  "dry_run": true,
  "output_dir": "./wiki-preview"
}'
```text

### 2. Validate Markdown

**Endpoint**: `/validate`

**Method**: `POST`

**Description**: Validates the generated markdown files for formatting issues.

#### Request Parameters

| Parameter         | Type   | Description                                     | Required |
|-------------------|--------|-------------------------------------------------|----------|
| `files`           | array  | List of markdown files to validate              | Yes      |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "valid": true,
  "errors": []
}
```javascript

#### Example Request

```bash
curl -X POST https://api.example.com/validate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "files": ["Home.md", "User_Guide.md"]
}'
```javascript

### 3. Publish Wiki

**Endpoint**: `/publish`

**Method**: `POST`

**Description**: Publishes the generated documentation to the GitHub wiki.

#### Request Parameters

| Parameter         | Type   | Description                                     | Required |
|-------------------|--------|-------------------------------------------------|----------|
| `commit_message`  | string | Commit message for the wiki update              | Yes      |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "message": "Wiki published successfully.",
  "commit_url": "https://github.com/owner/repo/wiki/commit/123456"
}
```javascript

#### Example Request

```bash
curl -X POST https://api.example.com/publish \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "commit_message": "Update wiki documentation"
}'
```javascript

## Error Handling

The API returns standard HTTP status codes to indicate the success or failure of a request. Common status codes include:

- `200 OK`: The request was successful.
- `400 Bad Request`: The request was malformed or missing required parameters.
- `401 Unauthorized`: Authentication failed or token is invalid.
- `403 Forbidden`: The token does not have sufficient permissions.
- `404 Not Found`: The requested resource could not be found.
- `500 Internal Server Error`: An unexpected error occurred on the server.

### Example Error Response

```json
{
  "error": "Invalid request",
  "details": "The 'ai_provider' parameter is required."
}
```python

## Rate Limiting

The API is subject to GitHub's rate limiting policies. Ensure that you manage your requests to avoid hitting the rate limit. For more information on GitHub's rate limits, refer to the [GitHub API documentation](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting).

## SDK/Client Library

To simplify interactions with the Git Wiki Builder API, you can use the following Python SDK:

### Installation

```bash
pip install git-wiki-builder-sdk
```python

### Example Usage

```python
from git_wiki_builder_sdk import GitWikiBuilder

# Initialize the client

client = GitWikiBuilder(github_token='YOUR_GITHUB_TOKEN', repository='owner/repo')

# Generate wiki documentation

response = client.generate(ai_provider='github', dry_run=True)
print(response)

# Validate markdown files

validation_response = client.validate(files=['Home.md', 'User_Guide.md'])
print(validation_response)

# Publish the wiki

publish_response = client.publish(commit_message='Update wiki documentation')
print(publish_response)
```bash

## Interactive Examples

You can test the API endpoints using tools like [Postman](https://www.postman.com/) or [cURL](https://curl.se/). Below are some example cURL commands for quick testing:

### Generate Wiki Documentation

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "ai_provider": "github"
}'
```javascript

### Validate Markdown

```bash
curl -X POST https://api.example.com/validate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "files": ["Home.md"]
}'
```javascript

### Publish Wiki

```bash
curl -X POST https://api.example.com/publish \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "commit_message": "Initial wiki publish"
}'
```javascript

## Versioning and Backwards Compatibility

The Git Wiki Builder API follows semantic versioning. Breaking changes will be documented in the release notes, and backward compatibility will be maintained for minor and patch versions.

## Code Examples

For more detailed code examples and usage scenarios, please refer to the [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder).

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, covering all essential aspects for developers to effectively utilize the API for generating and managing GitHub wikis.
