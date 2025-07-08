# Git Wiki Builder API Documentation

## Overview

The **Git Wiki Builder** API provides a powerful interface for generating and managing GitHub wikis automatically. This API leverages AI to analyze project files and generate comprehensive documentation, ensuring that your wiki is always up-to-date and well-structured.

### Architecture

The API is designed to work seamlessly with GitHub repositories, integrating with GitHub Actions for automated documentation generation. It analyzes project files, including README, documentation, and source code, to create a structured wiki.

## Authentication

To use the Git Wiki Builder API, you must authenticate using a GitHub token. This token should have the necessary permissions to read repository contents and write to the wiki.

### Required Permissions

- `repo`: Required for accessing private repositories.
- `wiki`: Required for writing to the wiki.

## API Endpoints

### 1. Generate Wiki Documentation

**Endpoint:** `/generate`

**Method:** `POST`

**Description:** This endpoint triggers the generation of the wiki documentation based on the current state of the repository.

#### Request Parameters

| Parameter         | Type   | Description                                           | Required |
|-------------------|--------|-------------------------------------------------------|----------|
| `GITHUB_TOKEN`    | string | GitHub personal access token                          | Yes      |
| `GITHUB_REPOSITORY` | string | The repository in the format `owner/repo`           | Yes      |
| `AI_PROVIDER`     | string | AI provider to use (default: `github`)               | No       |
| `AI_MODEL`        | string | Specific AI model to use (default: `gpt-4o-mini`)    | No       |
| `DRY_RUN`         | boolean| If true, generates the wiki without publishing       | No       |

#### Response

**Success (200 OK)**

```json
{
  "status": "success",
  "message": "Wiki documentation generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```javascript

**Error (400 Bad Request)**

```json
{
  "status": "error",
  "message": "Invalid parameters provided."
}
```javascript

### 2. Validate Markdown

**Endpoint:** `/validate`

**Method:** `POST`

**Description:** Validates the markdown files generated for the wiki.

#### Request Parameters

| Parameter         | Type   | Description                                           | Required |
|-------------------|--------|-------------------------------------------------------|----------|
| `GITHUB_TOKEN`    | string | GitHub personal access token                          | Yes      |
| `GITHUB_REPOSITORY` | string | The repository in the format `owner/repo`           | Yes      |
| `FILES`           | array  | List of markdown files to validate                    | Yes      |

#### Response

**Success (200 OK)**

```json
{
  "status": "success",
  "message": "Markdown validation completed.",
  "errors": []
}
```javascript

**Error (422 Unprocessable Entity)**

```json
{
  "status": "error",
  "message": "Validation errors found.",
  "errors": [
    {
      "file": "Home.md",
      "issues": ["Missing header", "Invalid syntax"]
    }
  ]
}
```text

## Error Handling

### Common Status Codes

- **200 OK**: The request was successful.
- **400 Bad Request**: The request was malformed or invalid.
- **401 Unauthorized**: Authentication failed or token is missing.
- **403 Forbidden**: Access denied to the requested resource.
- **404 Not Found**: The requested endpoint does not exist.
- **422 Unprocessable Entity**: Validation errors occurred.

## Rate Limiting

The API is subject to GitHub's rate limiting policies. Ensure you handle rate limit errors in your application. The current rate limit for authenticated requests is 5000 requests per hour.

## SDK/Client Library Information

### Python SDK

To interact with the Git Wiki Builder API, you can use the following Python SDK:

```bash
pip install git-wiki-builder-sdk
```python

#### Example Usage

```python
from git_wiki_builder_sdk import GitWikiBuilder

# Initialize the client

client = GitWikiBuilder(github_token='your_github_token')

# Generate wiki documentation

response = client.generate_wiki(github_repository='owner/repo')
print(response)
```bash

## Interactive Examples

### cURL Commands

#### Generate Wiki Documentation

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token your_github_token" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo",
  "AI_PROVIDER": "github",
  "AI_MODEL": "gpt-4o-mini",
  "DRY_RUN": false
}'
```javascript

#### Validate Markdown

```bash
curl -X POST https://api.example.com/validate \
-H "Authorization: token your_github_token" \
-H "Content-Type: application/json" \
-d '{
  "GITHUB_REPOSITORY": "owner/repo",
  "FILES": ["Home.md", "GettingStarted.md"]
}'
```javascript

## Versioning and Backwards Compatibility

The Git Wiki Builder API follows semantic versioning. Breaking changes will be documented in the release notes. Always ensure that your application is compatible with the latest version of the API.

## Code Examples

For more detailed examples, please refer to the following links:

- [Example Python Project](https://github.com/example/python-project/wiki)
- [Example Node.js API](https://github.com/example/nodejs-api/wiki)
- [Example Docker App](https://github.com/example/docker-app/wiki)

---

For further assistance, please refer to the [Git Wiki Builder Documentation](https://github.com/example/git-wiki-builder/wiki) or reach out via [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions).
