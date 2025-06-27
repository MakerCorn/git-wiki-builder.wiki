# Git Wiki Builder API Documentation

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Generate Wiki Documentation](#generate-wiki-documentation)
  - [Get Wiki Status](#get-wiki-status)
- [Request/Response Examples](#requestresponse-examples)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [SDK/Client Library](#sdkclient-library)
- [Interactive Examples](#interactive-examples)
- [Versioning](#versioning)
- [Links to Code Examples](#links-to-code-examples)

## Overview

The **Git Wiki Builder API** allows developers to automate the generation of GitHub Wiki documentation for their projects. By leveraging AI, the API analyzes project files and produces structured, high-quality documentation that is easy to maintain and update.

## Architecture

The Git Wiki Builder API is built on a microservices architecture that separates concerns into distinct components:
- **AI Client**: Interacts with AI models to generate content.
- **Content Analyzer**: Scans project files to extract relevant information.
- **Validator**: Ensures generated markdown meets quality standards.
- **Publisher**: Handles the publishing of the generated wiki content to GitHub.

## Authentication

To use the Git Wiki Builder API, you must authenticate using a GitHub token. This token should have the necessary permissions to read repository contents and write to the wiki.

### Required Permissions

- `repo`: Full control of private repositories.
- `wiki`: Write access to the wiki.

## Endpoints

### Generate Wiki Documentation

**POST** `/api/v1/generate`

This endpoint triggers the generation of the wiki documentation based on the current state of the project.

#### Parameters

| Parameter       | Type   | Required | Description                               |
|------------------|--------|----------|-------------------------------------------|
| `repo_path`      | string | Yes      | Path to the repository.                   |
| `ai_provider`    | string | No       | AI provider to use (default: `github`).  |
| `ai_model`       | string | No       | Specific AI model to use.                 |
| `config_file`    | string | No       | Path to a custom configuration file.      |
| `prompt_file`    | string | No       | Path to custom prompt templates.          |

#### Responses

- **200 OK**: Wiki generation started successfully.
- **400 Bad Request**: Invalid parameters provided.
- **401 Unauthorized**: Authentication failed.
- **403 Forbidden**: Insufficient permissions.

### Get Wiki Status

**GET** `/api/v1/status`

This endpoint retrieves the current status of the wiki generation process.

#### Responses

- **200 OK**: Returns the current status of the wiki generation.
- **404 Not Found**: No ongoing generation process found.

## Request/Response Examples

### Generate Wiki Documentation

**Request**
```bash
curl -X POST "https://api.example.com/api/v1/generate" \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo",
  "ai_provider": "openai",
  "ai_model": "gpt-4",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml"
}'
```javascript

**Response**
```json
{
  "message": "Wiki generation started successfully.",
  "job_id": "12345"
}
```javascript

### Get Wiki Status

**Request**
```bash
curl -X GET "https://api.example.com/api/v1/status" \
-H "Authorization: token YOUR_GITHUB_TOKEN"
```javascript

**Response**
```json
{
  "status": "in_progress",
  "job_id": "12345",
  "progress": "75%"
}
```json

## Error Handling

The API provides clear error messages to help diagnose issues. Common error codes include:

| Status Code | Description                               |
|-------------|-------------------------------------------|
| 400         | Bad Request: Invalid parameters provided. |
| 401         | Unauthorized: Authentication failed.      |
| 403         | Forbidden: Insufficient permissions.      |
| 404         | Not Found: Resource not found.            |
| 500         | Internal Server Error: Unexpected error.  |

## Rate Limiting

The Git Wiki Builder API enforces rate limiting to ensure fair usage. The default limit is:
- **Requests per hour**: 500
- **Requests per minute**: 60

If you exceed these limits, you will receive a `429 Too Many Requests` response.

## SDK/Client Library

To simplify interactions with the Git Wiki Builder API, a Python SDK is available. Install it via pip:
```bash
pip install git-wiki-builder-sdk
```python

### Example Usage

```python
from git_wiki_builder_sdk import GitWikiBuilder

client = GitWikiBuilder(token='YOUR_GITHUB_TOKEN')
response = client.generate_wiki(repo_path='/path/to/repo')
print(response)
```python

## Interactive Examples

You can test the API endpoints using tools like Postman or cURL. Here are some example commands to get you started:

### Generate Wiki

```bash
curl -X POST "https://api.example.com/api/v1/generate" \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo"
}'
```javascript

### Check Status

```bash
curl -X GET "https://api.example.com/api/v1/status" \
-H "Authorization: token YOUR_GITHUB_TOKEN"
```python

## Versioning

The Git Wiki Builder API follows semantic versioning. The current version is **1.0.0**. Breaking changes will be documented in the changelog.

## Links to Code Examples

- [GitHub Repository](https://github.com/example/git-wiki-builder)
- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including its endpoints, authentication, error handling, and usage examples. For further assistance, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
