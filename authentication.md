# Git Wiki Builder API Documentation

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Generate Wiki Documentation](#generate-wiki-documentation)
  - [Get Wiki Status](#get-wiki-status)
- [Request and Response Examples](#request-and-response-examples)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [SDK/Client Library](#sdkclient-library)
- [Interactive Examples](#interactive-examples)
- [Versioning](#versioning)
- [Code Examples](#code-examples)

## Overview

The **Git Wiki Builder API** allows developers to automate the generation of GitHub wikis for their projects. By leveraging AI, the API analyzes project files and generates comprehensive documentation that is structured and easy to navigate.

## Architecture

The API is designed to be simple and efficient, allowing integration with existing workflows. It consists of several components:

- **Content Analyzer**: Scans project files to extract relevant information.
- **AI Client**: Interfaces with AI models to generate content.
- **Validator**: Ensures the generated markdown is valid and well-structured.
- **Publisher**: Commits the generated content to the GitHub Wiki.

## Authentication

To use the Git Wiki Builder API, you must authenticate using a GitHub Personal Access Token (PAT) with the following scopes:

- `repo`: Required for accessing the repository.
- `wiki`: Required for writing to the wiki.

### Example of Setting Up Authentication

```bash
export GITHUB_TOKEN="your_github_token"
```

## Endpoints

### Generate Wiki Documentation

**POST** `/api/generate`

This endpoint triggers the wiki generation process based on the current state of the repository.

#### Parameters

| Parameter      | Type   | Description                                  |
|----------------|--------|----------------------------------------------|
| `repo_path`    | string | Path to the repository (default: current directory) |
| `config_file`  | string | Path to a custom configuration file (optional) |
| `prompt_file`  | string | Path to custom prompt templates (optional)   |
| `output_dir`   | string | Directory to save generated files (optional) |
| `dry_run`      | bool   | If true, performs a dry run without publishing (default: false) |
| `verbose`      | bool   | Enable detailed logging (default: false)     |

#### Responses

- **200 OK**: Wiki generation initiated successfully.
- **400 Bad Request**: Invalid parameters provided.
- **401 Unauthorized**: Authentication failed.
- **500 Internal Server Error**: An error occurred on the server.

### Get Wiki Status

**GET** `/api/status`

This endpoint retrieves the current status of the wiki generation process.

#### Responses

- **200 OK**: Returns the current status of the wiki generation.
- **404 Not Found**: No ongoing generation process found.
- **500 Internal Server Error**: An error occurred on the server.

## Request and Response Examples

### Generate Wiki Documentation Example

**Request:**

```bash
curl -X POST "https://api.example.com/api/generate" \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/repo",
  "config_file": ".git-wiki-builder.yml",
  "dry_run": false
}'
```

**Response:**

```json
{
  "status": "success",
  "message": "Wiki generation initiated."
}
```

### Get Wiki Status Example

**Request:**

```bash
curl -X GET "https://api.example.com/api/status" \
-H "Authorization: token $GITHUB_TOKEN"
```

**Response:**

```json
{
  "status": "in_progress",
  "details": "Generating wiki documentation..."
}
```

## Error Handling

The API returns standard HTTP status codes to indicate the success or failure of requests. 

### Common Error Codes

| Status Code | Description                          |
|-------------|--------------------------------------|
| 400         | Bad Request - Invalid parameters     |
| 401         | Unauthorized - Authentication failed |
| 404         | Not Found - Resource not found      |
| 500         | Internal Server Error                |

### Error Response Example

```json
{
  "status": "error",
  "message": "Invalid parameters provided."
}
```

## Rate Limiting

The API enforces rate limits to ensure fair usage. The current limit is:

- **100 requests per hour** per user.

Exceeding this limit will result in a `429 Too Many Requests` response.

## SDK/Client Library

To simplify the integration process, a Python SDK is available. Install it via pip:

```bash
pip install git-wiki-builder-sdk
```

### Basic Usage Example

```python
from git_wiki_builder_sdk import GitWikiBuilder

builder = GitWikiBuilder(token="your_github_token")
response = builder.generate_wiki(repo_path="/path/to/repo")
print(response)
```

## Interactive Examples

You can test the API endpoints using tools like Postman or directly via curl commands provided in the examples above.

## Versioning

The API follows semantic versioning. The current version is **1.0.0**. Breaking changes will be documented in the changelog.

## Code Examples

For more detailed code examples and usage, refer to the [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder).

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including endpoints, authentication, and usage examples. For further assistance, please refer to the support resources provided in the main documentation.