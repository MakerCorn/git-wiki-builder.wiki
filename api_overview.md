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
- [Code Examples](#code-examples)

## Overview

Git Wiki Builder provides an API for generating and managing GitHub wikis automatically from project documentation. The API leverages AI to create comprehensive documentation based on the project's structure and existing files.

## Architecture

The Git Wiki Builder API is built on a RESTful architecture, allowing developers to interact with the service using standard HTTP methods. The API is designed to be simple and intuitive, making it easy to integrate into existing workflows.

## Authentication

To interact with the Git Wiki Builder API, you must authenticate using a GitHub Personal Access Token (PAT). The token should have the following scopes:
- `repo`: Required for accessing private repositories.
- `wiki`: Required for creating and updating wiki pages.

### Example of Setting Up Authentication

```bash
export GITHUB_TOKEN="your_github_token"
```bash

## API Endpoints

### Generate Wiki

**Endpoint:** `POST /api/generate-wiki`

**Description:** This endpoint triggers the generation of the wiki based on the project's README and documentation files.

#### Request Parameters

| Parameter      | Type   | Required | Description                              |
|----------------|--------|----------|------------------------------------------|
| `repo_path`    | string | Yes      | The path to the repository.              |
| `ai_provider`  | string | No       | The AI provider to use (default: `github`). |
| `ai_model`     | string | No       | The specific AI model to use.            |
| `dry_run`      | bool   | No       | If true, performs a dry run without publishing. |

#### Response

**Success Response:**
```json
{
  "status": "success",
  "message": "Wiki generation started.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

**Error Response:**
```json
{
  "status": "error",
  "message": "Invalid repository path."
}
```javascript

### Get Wiki Status

**Endpoint:** `GET /api/wiki-status`

**Description:** This endpoint retrieves the current status of the wiki generation process.

#### Request Parameters

| Parameter      | Type   | Required | Description                              |
|----------------|--------|----------|------------------------------------------|
| `repo_path`    | string | Yes      | The path to the repository.              |

#### Response

**Success Response:**
```json
{
  "status": "in_progress",
  "message": "Wiki generation is still in progress."
}
```javascript

**Error Response:**
```json
{
  "status": "error",
  "message": "Wiki not found for the specified repository."
}
```javascript

## Request and Response Examples

### Generate Wiki Example

**Request:**
```bash
curl -X POST "https://api.git-wiki-builder.com/api/generate-wiki" \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "owner/repo",
  "ai_provider": "openai",
  "ai_model": "gpt-4",
  "dry_run": false
}'
```javascript

**Response:**
```json
{
  "status": "success",
  "message": "Wiki generation started.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```bash

### Get Wiki Status Example

**Request:**
```bash
curl -X GET "https://api.git-wiki-builder.com/api/wiki-status?repo_path=owner/repo" \
-H "Authorization: token $GITHUB_TOKEN"
```javascript

**Response:**
```json
{
  "status": "in_progress",
  "message": "Wiki generation is still in progress."
}
```javascript

## Error Handling

The API provides standardized error responses. Common error codes include:
- `400 Bad Request`: Invalid parameters provided.
- `401 Unauthorized`: Authentication failed, check your token.
- `404 Not Found`: The specified repository does not exist.
- `500 Internal Server Error`: An unexpected error occurred on the server.

## Rate Limiting

The API is subject to rate limiting to ensure fair usage. The default limit is:
- **Requests per hour:** 500 requests
- **Requests per minute:** 60 requests

If you exceed the limit, you will receive a `429 Too Many Requests` response.

## SDK/Client Library

For easier integration, a Python SDK is available. To install, use:
```bash
pip install git-wiki-builder-sdk
```python

### Example Usage

```python
from git_wiki_builder_sdk import GitWikiBuilder

builder = GitWikiBuilder(token='your_github_token')
response = builder.generate_wiki(repo_path='owner/repo')
print(response)
```python

## Interactive Examples

You can test the API endpoints using tools like Postman or cURL. Below are example cURL commands for each endpoint.

### Generate Wiki

```bash
curl -X POST "https://api.git-wiki-builder.com/api/generate-wiki" \
-H "Authorization: token $GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "owner/repo"
}'
```javascript

### Get Wiki Status

```bash
curl -X GET "https://api.git-wiki-builder.com/api/wiki-status?repo_path=owner/repo" \
-H "Authorization: token $GITHUB_TOKEN"
```bash

## Versioning

The API follows semantic versioning. The current version is **1.0.0**. Breaking changes will be documented in the release notes.

## Code Examples

For more detailed code examples, please refer to the [Git Wiki Builder GitHub Repository](https://github.com/example/git-wiki-builder).

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, covering all essential aspects for developers to effectively utilize the service. For further assistance, please refer to the support resources or the GitHub discussions page.
