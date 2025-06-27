# Git Wiki Builder API Documentation

## Overview

The **Git Wiki Builder** API allows developers to automate the generation of GitHub Wiki documentation for their projects. By leveraging AI technology, it transforms existing documentation files and code structure into a comprehensive and organized wiki. This documentation provides a detailed overview of the API's architecture, endpoints, authentication, and usage examples.

## Table of Contents

- [API Overview](#api-overview)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Generate Wiki](#generate-wiki)
  - [Preview Wiki](#preview-wiki)
- [Request/Response Examples](#requestresponse-examples)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [SDK/Client Library](#sdkclient-library)
- [Interactive Examples](#interactive-examples)
- [Versioning](#versioning)
- [Links to Code Examples](#links-to-code-examples)

## API Overview

The Git Wiki Builder API provides endpoints to generate and manage wiki documentation based on project files. The API is designed to be easy to use, requiring minimal configuration while providing powerful features for documentation generation.

## Architecture

The architecture of Git Wiki Builder consists of several components:

- **AI Client**: Interfaces with AI models to generate content.
- **Content Analyzer**: Scans project files to extract relevant information.
- **Validator**: Ensures that the generated markdown complies with standards.
- **Publisher**: Commits the generated content to the GitHub Wiki.

## Authentication

To use the Git Wiki Builder API, you need to authenticate using a GitHub Personal Access Token. This token must have the following scopes:

- `repo`: Required for accessing the repository.
- `wiki`: Required for writing to the wiki.

### Example of Setting Environment Variables

```bash
export GITHUB_TOKEN="your_github_token"
export GITHUB_REPOSITORY="owner/repo-name"
```

## Endpoints

### Generate Wiki

**POST** `/generate`

This endpoint triggers the generation of the wiki documentation based on the project's files.

#### Parameters

| Parameter       | Type   | Required | Description                                          |
|------------------|--------|----------|------------------------------------------------------|
| `GITHUB_TOKEN`   | String | Yes      | GitHub personal access token.                        |
| `GITHUB_REPOSITORY` | String | Yes      | The repository in the format `owner/repo`.          |
| `AI_PROVIDER`    | String | No       | The AI provider to use (default: `github`).         |
| `AI_MODEL`       | String | No       | The specific AI model to use (default: `gpt-4o-mini`). |

#### Responses

- **200 OK**: Wiki generated successfully.
- **400 Bad Request**: Invalid parameters provided.
- **401 Unauthorized**: Authentication failed.
- **403 Forbidden**: Insufficient permissions.
- **500 Internal Server Error**: An error occurred on the server.

### Preview Wiki

**GET** `/preview`

This endpoint allows you to preview the generated wiki documentation without publishing it to the GitHub Wiki.

#### Parameters

| Parameter       | Type   | Required | Description                                          |
|------------------|--------|----------|------------------------------------------------------|
| `GITHUB_TOKEN`   | String | Yes      | GitHub personal access token.                        |
| `GITHUB_REPOSITORY` | String | Yes      | The repository in the format `owner/repo`.          |
| `OUTPUT_DIR`     | String | No       | The directory to save the preview output.           |

#### Responses

- **200 OK**: Preview generated successfully.
- **400 Bad Request**: Invalid parameters provided.
- **401 Unauthorized**: Authentication failed.
- **403 Forbidden**: Insufficient permissions.
- **500 Internal Server Error**: An error occurred on the server.

## Request/Response Examples

### Generate Wiki Example

**Request:**

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo",
  "AI_PROVIDER": "github",
  "AI_MODEL": "gpt-4o-mini"
}'
```

**Response:**

```json
{
  "status": "success",
  "message": "Wiki generated successfully."
}
```

### Preview Wiki Example

**Request:**

```bash
curl -X GET https://api.example.com/preview \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo",
  "OUTPUT_DIR": "./wiki-preview"
}'
```

**Response:**

```json
{
  "status": "success",
  "message": "Preview generated successfully.",
  "preview_url": "./wiki-preview"
}
```

## Error Handling

The API provides standard HTTP status codes for error handling. Below are some common error responses:

| Status Code | Error Message                       | Description                        |
|-------------|-------------------------------------|------------------------------------|
| 400         | "Invalid parameters provided."      | The request was malformed.         |
| 401         | "Authentication failed."            | Invalid or missing token.          |
| 403         | "Insufficient permissions."          | The token does not have required scopes. |
| 500         | "An error occurred on the server."  | Internal server error.             |

## Rate Limiting

The Git Wiki Builder API does not impose strict rate limits, but it is recommended to avoid sending too many requests in a short period to prevent throttling by GitHub's API.

## SDK/Client Library

To facilitate integration, a Python SDK is available. Install it via pip:

```bash
pip install git-wiki-builder
```

### Example Usage

```python
from git_wiki_builder import GitWikiBuilder

builder = GitWikiBuilder(github_token="your_github_token", repository="owner/repo")
response = builder.generate_wiki()
print(response)
```

## Interactive Examples

You can test the API using tools like Postman or directly via curl commands as shown in the examples above.

## Versioning

The Git Wiki Builder API follows [Semantic Versioning](https://semver.org/). The current version is **1.0.0**. Future updates will be versioned accordingly to reflect breaking changes, new features, or bug fixes.

## Links to Code Examples

- [GitHub Repository](https://github.com/example/git-wiki-builder)
- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)

---

For further assistance, please refer to the [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki) or contact support at [support@example.com](mailto:support@example.com).