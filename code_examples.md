# Git Wiki Builder API Documentation

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [API Endpoints](#api-endpoints)
  - [Generate Wiki](#generate-wiki)
  - [Get Wiki Status](#get-wiki-status)
- [Request and Response Examples](#request-and-response-examples)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [SDK/Client Library](#sdkclient-library)
- [Interactive Examples](#interactive-examples)
- [Versioning](#versioning)
- [Links to Code Examples](#links-to-code-examples)

## Overview

The **Git Wiki Builder API** provides a programmatic interface to generate and manage GitHub wikis for your projects. By leveraging AI, it automates the creation of comprehensive documentation based on your project's structure and existing files.

## Architecture

The API is designed around RESTful principles, allowing developers to interact with the Git Wiki Builder through standard HTTP methods. The API endpoints are structured to facilitate easy integration with existing workflows and CI/CD pipelines.

## Authentication

To use the Git Wiki Builder API, you must authenticate using a **GitHub Personal Access Token**. This token should have the following scopes:

- `repo`: To access and modify repository content.
- `wiki`: To create and update wiki pages.

### Example of Setting Up Authentication

```bash
export GITHUB_TOKEN="your_github_token"
```

## API Endpoints

### Generate Wiki

**Endpoint**: `/api/generate-wiki`  
**Method**: `POST`

#### Request Parameters

| Parameter       | Type   | Required | Description                                      |
|------------------|--------|----------|--------------------------------------------------|
| `repo_path`      | string | Yes      | Path to the repository where the wiki will be generated. |
| `config_file`    | string | No       | Path to a custom configuration file (YAML format). |
| `prompt_file`    | string | No       | Path to a custom prompts file (YAML format).    |
| `ai_provider`    | string | No       | AI provider to use (default: `github`).         |
| `ai_model`       | string | No       | Specific AI model to use (default: `gpt-4o-mini`). |

#### Response

| Field          | Type   | Description                             |
|----------------|--------|-----------------------------------------|
| `status`       | string | Status of the wiki generation process. |
| `message`      | string | Additional information about the process. |
| `wiki_url`     | string | URL of the generated wiki.             |

#### Example Request

```bash
curl -X POST https://api.example.com/api/generate-wiki \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/repo",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml"
}'
```

### Get Wiki Status

**Endpoint**: `/api/wiki-status`  
**Method**: `GET`

#### Request Parameters

| Parameter       | Type   | Required | Description                                      |
|------------------|--------|----------|--------------------------------------------------|
| `repo_path`      | string | Yes      | Path to the repository to check the wiki status. |

#### Response

| Field          | Type   | Description                             |
|----------------|--------|-----------------------------------------|
| `status`       | string | Current status of the wiki (e.g., `up-to-date`, `pending`, `error`). |
| `last_updated` | string | Timestamp of the last update.          |
| `error_message`| string | Error message if the status is `error`. |

#### Example Request

```bash
curl -X GET https://api.example.com/api/wiki-status?repo_path=/path/to/repo \
-H "Authorization: token $GITHUB_TOKEN"
```

## Request and Response Examples

### Generate Wiki Example

**Request**

```bash
curl -X POST https://api.example.com/api/generate-wiki \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/my-repo",
  "config_file": ".git-wiki-builder.yml"
}'
```

**Response**

```json
{
  "status": "success",
  "message": "Wiki generation started.",
  "wiki_url": "https://github.com/username/my-repo/wiki"
}
```

### Get Wiki Status Example

**Request**

```bash
curl -X GET https://api.example.com/api/wiki-status?repo_path=/my-repo \
-H "Authorization: token $GITHUB_TOKEN"
```

**Response**

```json
{
  "status": "up-to-date",
  "last_updated": "2023-10-01T12:00:00Z"
}
```

## Error Handling

The API provides standardized error responses to help you troubleshoot issues. Common error responses include:

| Status Code | Error Message                       | Description                             |
|-------------|-------------------------------------|-----------------------------------------|
| 400         | `Bad Request`                       | The request was invalid or malformed.   |
| 401         | `Unauthorized`                      | Authentication failed or token is missing. |
| 404         | `Not Found`                        | The specified repository was not found. |
| 500         | `Internal Server Error`            | An unexpected error occurred on the server. |

## Rate Limiting

The Git Wiki Builder API enforces rate limits to ensure fair usage. The current rate limit is:

- **Requests per hour**: 500 requests
- **Requests per minute**: 60 requests

If you exceed these limits, you will receive a `429 Too Many Requests` response.

## SDK/Client Library

To facilitate integration with the Git Wiki Builder API, a Python SDK is available. You can install it via pip:

```bash
pip install git-wiki-builder-sdk
```

### Example Usage of SDK

```python
from git_wiki_builder_sdk import GitWikiBuilder

builder = GitWikiBuilder(token="your_github_token")
response = builder.generate_wiki(repo_path="/my-repo")
print(response)
```

## Interactive Examples

You can test the API endpoints using tools like Postman or directly in your terminal using `curl`. Below are some interactive examples:

### Generate Wiki

```bash
curl -X POST https://api.example.com/api/generate-wiki \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/my-repo"
}'
```

### Get Wiki Status

```bash
curl -X GET https://api.example.com/api/wiki-status?repo_path=/my-repo \
-H "Authorization: token $GITHUB_TOKEN"
```

## Versioning

The Git Wiki Builder API follows semantic versioning. The current version is **v1.0.0**. Future updates will include new features, improvements, and bug fixes while maintaining backward compatibility.

## Links to Code Examples

For more detailed examples and integration guides, check out the following resources:

- [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder)
- [Git Wiki Builder SDK Documentation](https://github.com/example/git-wiki-builder-sdk)
- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including its endpoints, usage, and error handling. For further assistance, please refer to the support resources or reach out via GitHub Discussions.