# Git Wiki Builder API Documentation

## Overview

The **Git Wiki Builder** API provides a powerful interface for generating and managing GitHub Wikis using AI-driven content creation. This documentation outlines the architecture, endpoints, authentication methods, error handling, and usage examples for developers looking to integrate or utilize the Git Wiki Builder in their projects.

## Architecture

The Git Wiki Builder is designed to analyze project structures, extract relevant information, and generate comprehensive documentation. The architecture consists of several key components:

- **Content Analyzer**: Scans project files (README, docs, source code) to gather information.
- **AI Client**: Interacts with AI models to generate content based on the analyzed data.
- **Validator**: Ensures that the generated markdown is valid and adheres to formatting standards.
- **Publisher**: Commits the generated content to the GitHub Wiki repository.

## API Endpoints

### 1. Generate Wiki Documentation

- **Endpoint**: `/generate`
- **Method**: `POST`
- **Description**: Initiates the generation of wiki documentation based on the current project structure.

#### Request Parameters

| Parameter         | Type   | Required | Description                                      |
|-------------------|--------|----------|--------------------------------------------------|
| `GITHUB_TOKEN`    | string | Yes      | GitHub personal access token for authentication. |
| `GITHUB_REPOSITORY` | string | Yes      | Repository name in the format `owner/repo`.     |
| `AI_PROVIDER`     | string | No       | AI provider to use (options: `github`, `openai`, `anthropic`). Default is `github`. |
| `AI_MODEL`        | string | No       | Specific AI model to use (e.g., `gpt-4`).       |
| `DRY_RUN`         | boolean| No       | If true, generates documentation without publishing. Default is `false`. |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "message": "Wiki documentation generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

### 2. Validate Markdown

- **Endpoint**: `/validate`
- **Method**: `POST`
- **Description**: Validates markdown content for proper formatting.

#### Request Parameters

| Parameter         | Type   | Required | Description                                      |
|-------------------|--------|----------|--------------------------------------------------|
| `markdown_content`| string | Yes      | The markdown content to validate.                |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "valid": true,
  "errors": []
}
```javascript

### 3. Get Configuration

- **Endpoint**: `/config`
- **Method**: `GET`
- **Description**: Retrieves the current configuration settings for the Git Wiki Builder.

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "ai_provider": "github",
  "ai_model": "gpt-4o-mini",
  "output_directory": "./wiki-output"
}
```json

## Authentication and Authorization

To interact with the Git Wiki Builder API, you must provide a valid GitHub personal access token. This token must have the following permissions:

- `repo`: Access to repository data.
- `wiki`: Permission to create and update wiki pages.

### Example of Setting Up Authentication

```bash
export GITHUB_TOKEN="your_github_token"
export GITHUB_REPOSITORY="owner/repo-name"
```bash

## Request/Response Examples

### Example: Generate Wiki Documentation

#### Request

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo-name",
  "AI_PROVIDER": "openai",
  "AI_MODEL": "gpt-4",
  "DRY_RUN": false
}'
```javascript

#### Response

```json
{
  "message": "Wiki documentation generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

### Example: Validate Markdown

#### Request

```bash
curl -X POST https://api.example.com/validate \
-H "Content-Type: application/json" \
-d '{
  "markdown_content": "# Sample Title\n\nThis is a sample markdown content."
}'
```javascript

#### Response

```json
{
  "valid": true,
  "errors": []
}
```javascript

## Error Handling and Status Codes

The API provides standardized error responses for various scenarios:

| Status Code | Error Message                          | Description                                   |
|-------------|----------------------------------------|-----------------------------------------------|
| `400`       | `Bad Request`                          | Invalid input parameters.                      |
| `401`       | `Unauthorized`                         | Missing or invalid authentication token.      |
| `404`       | `Not Found`                            | The requested resource was not found.        |
| `500`       | `Internal Server Error`               | An unexpected error occurred on the server.  |

## Rate Limiting

The Git Wiki Builder API is subject to GitHub's rate limiting policies. Ensure that your application handles rate limit responses gracefully. The typical rate limit for authenticated requests is 5000 requests per hour.

## SDK/Client Library Information

To facilitate integration with the Git Wiki Builder API, consider using the following SDKs or libraries:

- **Python**:
  ```bash
  pip install git-wiki-builder
```python

- **JavaScript**:
  ```bash
  npm install git-wiki-builder
```javascript

## Interactive Examples

You can test the API endpoints using tools like Postman or cURL. Below are some example commands:

### cURL Command to Generate Wiki

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo-name"
}'
```javascript

### cURL Command to Validate Markdown

```bash
curl -X POST https://api.example.com/validate \
-H "Content-Type: application/json" \
-d '{
  "markdown_content": "# Example Markdown"
}'
```javascript

## Versioning and Backwards Compatibility

The Git Wiki Builder API follows semantic versioning. Each version is backward compatible, ensuring that existing integrations will not break with new updates. Always refer to the changelog for any breaking changes.

## Code Examples

For further examples and detailed usage, please refer to the following repositories:

- [Example Python Project](https://github.com/example/python-project)
- [Example Node.js API](https://github.com/example/nodejs-api)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including its endpoints, authentication methods, error handling, and usage examples. For further assistance, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
