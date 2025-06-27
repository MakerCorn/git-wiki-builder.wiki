# Git Wiki Builder API Documentation

## Overview

Git Wiki Builder is an AI-powered tool designed to automate the creation of comprehensive documentation for GitHub projects. This API documentation provides a detailed overview of the available endpoints, their functionalities, and how to interact with them.

### Architecture

The Git Wiki Builder API is structured to facilitate the generation of wiki documentation based on the analysis of project files, including README, documentation directories, and source code. The API leverages AI models to generate high-quality content and ensures that the documentation is always up-to-date with the latest changes in the project.

## API Endpoints

### Base URL

```json
https://api.git-wiki-builder.example.com/v1
```json

### Authentication

The Git Wiki Builder API requires authentication via a **Bearer Token**. You can obtain this token by creating a personal access token in your GitHub account with the necessary permissions.

#### Example of Authentication Header

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```text

## Endpoints

### 1. Generate Wiki Documentation

- **Endpoint**: `/generate`
- **Method**: `POST`
- **Description**: Initiates the generation of wiki documentation based on the provided project files.

#### Request Parameters

| Parameter      | Type   | Required | Description                                 |
|----------------|--------|----------|---------------------------------------------|
| `repo_path`    | string | Yes      | Path to the repository where the wiki will be generated. |
| `ai_provider`  | string | No       | AI provider to use (default: `github`). Options: `openai`, `anthropic`. |
| `model`        | string | No       | Specific AI model to use (default: `gpt-4o-mini`). |
| `config_file`  | string | No       | Path to a custom configuration file. |
| `prompt_file`  | string | No       | Path to a custom prompt template file. |

#### Request Example

```bash
curl -X POST https://api.git-wiki-builder.example.com/v1/generate \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo",
  "ai_provider": "openai",
  "model": "gpt-4",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml"
}'
```javascript

#### Response

- **Status Code**: `200 OK`
- **Response Body**:

```json
{
  "message": "Wiki documentation generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

### 2. Validate Markdown

- **Endpoint**: `/validate`
- **Method**: `POST`
- **Description**: Validates the generated markdown files for formatting issues.

#### Request Parameters

| Parameter      | Type   | Required | Description                                 |
|----------------|--------|----------|---------------------------------------------|
| `markdown_files` | array | Yes      | List of markdown files to validate. |

#### Request Example

```bash
curl -X POST https://api.git-wiki-builder.example.com/v1/validate \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_files": ["Home.md", "Getting_Started.md"]
}'
```javascript

#### Response

- **Status Code**: `200 OK`
- **Response Body**:

```json
{
  "valid": true,
  "issues": []
}
```javascript

### 3. Get Generation Status

- **Endpoint**: `/status`
- **Method**: `GET`
- **Description**: Retrieves the status of the last wiki generation request.

#### Request Parameters

| Parameter      | Type   | Required | Description                                 |
|----------------|--------|----------|---------------------------------------------|
| `repo_path`    | string | Yes      | Path to the repository.                     |

#### Request Example

```bash
curl -X GET https://api.git-wiki-builder.example.com/v1/status?repo_path=/path/to/your/repo \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```javascript

#### Response

- **Status Code**: `200 OK`
- **Response Body**:

```json
{
  "status": "completed",
  "last_generated": "2023-10-01T12:00:00Z"
}
```javascript

## Error Handling

The API returns standard HTTP status codes to indicate the success or failure of a request. Below are common status codes and their meanings:

| Status Code | Description                                      |
|-------------|--------------------------------------------------|
| `200`       | Request was successful.                          |
| `400`       | Bad Request - Invalid parameters.                |
| `401`       | Unauthorized - Invalid or missing authentication.|
| `404`       | Not Found - The requested resource does not exist.|
| `500`       | Internal Server Error - Something went wrong.   |

### Error Response Example

```json
{
  "error": {
    "code": 400,
    "message": "Invalid parameters: repo_path is required."
  }
}
```javascript

## Rate Limiting

The Git Wiki Builder API implements rate limiting to ensure fair usage. The default limit is **100 requests per hour** per access token. If the limit is exceeded, the API will return a `429 Too Many Requests` status code.

### Rate Limit Response Example

```json
{
  "error": {
    "code": 429,
    "message": "Rate limit exceeded. Please try again later."
  }
}
```python

## SDK/Client Library Information

For ease of integration, a Python SDK is available for Git Wiki Builder. You can install it via pip:

```bash
pip install git-wiki-builder-sdk
```python

### Example Usage

```python
from git_wiki_builder_sdk import GitWikiBuilder

client = GitWikiBuilder(token='YOUR_ACCESS_TOKEN')
response = client.generate_wiki(repo_path='/path/to/your/repo')

print(response['message'])
```bash

## Interactive Examples

You can use the following `curl` commands to interact with the API directly from your terminal:

### Generate Wiki Documentation

```bash
curl -X POST https://api.git-wiki-builder.example.com/v1/generate \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo"
}'
```javascript

### Validate Markdown

```bash
curl -X POST https://api.git-wiki-builder.example.com/v1/validate \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_files": ["Home.md"]
}'
```javascript

## Versioning and Backwards Compatibility

The API follows semantic versioning. Breaking changes will be documented in the release notes, and the API will maintain backwards compatibility for minor and patch versions.

## Code Examples

For more detailed code examples and usage scenarios, please refer to the [Git Wiki Builder Examples](https://github.com/example/git-wiki-builder/wiki).

---

This documentation provides a comprehensive overview of the Git Wiki Builder API. For further assistance, please refer to the support resources or contact the development team.
