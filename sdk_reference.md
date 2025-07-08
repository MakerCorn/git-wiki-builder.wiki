# Git Wiki Builder API Documentation

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [Generate Wiki](#generate-wiki)
  - [Get Wiki Status](#get-wiki-status)
- [Request/Response Examples](#requestresponse-examples)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [SDK/Client Library](#sdkclient-library)
- [Interactive Examples](#interactive-examples)
- [Versioning](#versioning)
- [Links to Code Examples](#links-to-code-examples)

## Overview

The **Git Wiki Builder API** allows developers to automate the generation of GitHub Wikis using AI. The API provides endpoints to generate wiki content based on existing project files and configurations, ensuring that documentation is always up-to-date and well-structured.

## Architecture

The Git Wiki Builder is designed with a modular architecture that includes:
- **Content Analyzer**: Scans the project to identify documentation needs.
- **AI Client**: Interacts with AI models to generate content.
- **Validator**: Ensures that the generated markdown adheres to formatting standards.
- **Publisher**: Commits the generated content to the GitHub Wiki.

## Authentication

To use the Git Wiki Builder API, you need to authenticate using a GitHub Personal Access Token (PAT) with the following scopes:
- `repo` (for repository access)
- `wiki` (for wiki access)

### Example of Setting Up Authentication

```bash
export GITHUB_TOKEN="your_github_token"
```bash

## Endpoints

### Generate Wiki

- **Endpoint**: `/api/generate`
- **Method**: `POST`
- **Description**: Generates the wiki documentation based on the project's README and other relevant files.

#### Parameters

| Parameter       | Type   | Required | Description                                      |
|------------------|--------|----------|--------------------------------------------------|
| `repo_path`      | string | Yes      | Path to the repository.                          |
| `config_file`    | string | No       | Path to a custom configuration file.             |
| `prompt_file`    | string | No       | Path to a custom prompts file.                   |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "message": "Wiki generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

### Get Wiki Status

- **Endpoint**: `/api/status`
- **Method**: `GET`
- **Description**: Retrieves the current status of the wiki generation process.

#### Parameters

| Parameter       | Type   | Required | Description                                      |
|------------------|--------|----------|--------------------------------------------------|
| `repo_path`      | string | Yes      | Path to the repository.                          |

#### Response

- **Status Code**: `200 OK`
- **Body**:
```json
{
  "status": "success",
  "last_generated": "2023-10-01T12:00:00Z",
  "next_run": "2023-10-02T12:00:00Z"
}
```bash

## Request/Response Examples

### Generate Wiki Example

**Request**:
```bash
curl -X POST https://api.example.com/api/generate \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/repo",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml"
}'
```javascript

**Response**:
```json
{
  "message": "Wiki generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

### Get Wiki Status Example

**Request**:
```bash
curl -X GET https://api.example.com/api/status?repo_path=/path/to/repo \
-H "Authorization: token $GITHUB_TOKEN"
```javascript

**Response**:
```json
{
  "status": "success",
  "last_generated": "2023-10-01T12:00:00Z",
  "next_run": "2023-10-02T12:00:00Z"
}
```json

## Error Handling

The API provides standardized error responses to help developers troubleshoot issues.

### Common Error Responses

| Status Code | Error Message                          | Description                                      |
|-------------|----------------------------------------|--------------------------------------------------|
| `400 Bad Request` | "Invalid parameters."               | The request parameters are missing or incorrect. |
| `401 Unauthorized` | "Authentication failed."          | Invalid or missing GitHub token.                 |
| `404 Not Found` | "Repository not found."              | The specified repository does not exist.         |
| `500 Internal Server Error` | "An unexpected error occurred." | An error occurred on the server.                  |

## Rate Limiting

The Git Wiki Builder API is subject to GitHub's rate limits. Ensure that your application handles rate limiting gracefully by checking the response headers for `X-RateLimit-Remaining` and `X-RateLimit-Reset`.

## SDK/Client Library

Currently, there is no official SDK for Git Wiki Builder. However, you can use the provided API endpoints with any HTTP client in your preferred programming language.

## Interactive Examples

You can use the following curl commands to interact with the API:

### Generate Wiki

```bash
curl -X POST https://api.example.com/api/generate \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/repo"
}'
```javascript

### Get Wiki Status

```bash
curl -X GET https://api.example.com/api/status?repo_path=/path/to/repo \
-H "Authorization: token $GITHUB_TOKEN"
```python

## Versioning

The Git Wiki Builder API follows semantic versioning. The current version is `1.0.0`. Breaking changes will be documented in the release notes.

## Links to Code Examples

- [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder)
- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including its architecture, endpoints, authentication, and usage examples. For further assistance, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).
