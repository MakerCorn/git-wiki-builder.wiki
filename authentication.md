# Git Wiki Builder API Documentation

## Overview

Git Wiki Builder is an AI-powered tool that automates the creation of GitHub wikis by analyzing project documentation and code structure. This API documentation provides a comprehensive guide to the endpoints available in the Git Wiki Builder API, including methods, parameters, responses, and examples.

## Architecture

The Git Wiki Builder API is designed to facilitate the generation of wikis through a series of endpoints that interact with the underlying AI models and GitHub repositories. The architecture consists of the following components:

- **AI Client**: Interfaces with AI models to generate content.
- **Content Analyzer**: Scans project files to extract relevant information.
- **Publisher**: Handles the publishing of generated content to the GitHub Wiki.
- **Validator**: Ensures the markdown content adheres to formatting standards.

## Authentication and Authorization

To access the Git Wiki Builder API, you must authenticate using a GitHub token. This token should have the following permissions:

- `repo`: Required for accessing the repository.
- `wiki`: Required for publishing content to the wiki.

### Environment Variables

| Variable          | Description                                    | Required |
|-------------------|------------------------------------------------|----------|
| `GITHUB_TOKEN`    | GitHub personal access token                   | Yes      |
| `GITHUB_REPOSITORY` | Repository name in the format `owner/repo` | Yes      |

## Endpoints

### 1. Generate Wiki

**Endpoint**: `/generate`

**Method**: `POST`

#### Parameters

| Parameter       | Type   | Description                                      | Required |
|------------------|--------|--------------------------------------------------|----------|
| `repo_path`      | string | Path to the repository (default: current directory) | No       |
| `config_file`    | string | Path to a custom configuration file              | No       |
| `prompt_file`    | string | Path to custom prompt templates                  | No       |
| `output_dir`     | string | Local output directory for generated wiki        | No       |
| `ai_provider`     | string | AI provider to use (options: `github`, `openai`, `anthropic`) | No       |
| `ai_model`       | string | Specific AI model to use                         | No       |
| `dry_run`        | boolean| If true, generates locally without publishing    | No       |
| `verbose`        | boolean| Enable detailed logging                          | No       |
| `skip_validation`| boolean| Skip markdown validation                         | No       |

#### Request Example

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo",
  "config_file": ".git-wiki-builder.yml",
  "prompt_file": "custom-prompts.yml",
  "output_dir": "./generated-wiki",
  "ai_provider": "openai",
  "ai_model": "gpt-4",
  "dry_run": false,
  "verbose": true
}'
```

#### Response Example

```json
{
  "status": "success",
  "message": "Wiki generated successfully.",
  "wiki_url": "https://github.com/yourusername/yourrepo/wiki"
}
```

### 2. Validate Markdown

**Endpoint**: `/validate`

**Method**: `POST`

#### Parameters

| Parameter       | Type   | Description                                      | Required |
|------------------|--------|--------------------------------------------------|----------|
| `markdown_file`  | string | Path to the markdown file to validate            | Yes      |

#### Request Example

```bash
curl -X POST https://api.example.com/validate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_file": "path/to/your/file.md"
}'
```

#### Response Example

```json
{
  "status": "success",
  "errors": [],
  "warnings": []
}
```

### 3. Publish Wiki

**Endpoint**: `/publish`

**Method**: `POST`

#### Parameters

| Parameter       | Type   | Description                                      | Required |
|------------------|--------|--------------------------------------------------|----------|
| `wiki_content`   | string | The content to publish to the wiki               | Yes      |
| `page_name`      | string | The name of the wiki page to create/update       | Yes      |

#### Request Example

```bash
curl -X POST https://api.example.com/publish \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "wiki_content": "# Welcome to My Project\n\nThis is the home page.",
  "page_name": "Home"
}'
```

#### Response Example

```json
{
  "status": "success",
  "message": "Wiki page published successfully."
}
```

## Error Handling and Status Codes

The API provides standardized error responses to help diagnose issues. Common status codes include:

| Status Code | Description                                   |
|-------------|-----------------------------------------------|
| 200         | OK - The request was successful.              |
| 400         | Bad Request - The request was invalid.        |
| 401         | Unauthorized - Invalid or missing token.      |
| 403         | Forbidden - Insufficient permissions.         |
| 404         | Not Found - The specified resource was not found. |
| 500         | Internal Server Error - An unexpected error occurred. |

### Error Response Example

```json
{
  "status": "error",
  "message": "Invalid GitHub token."
}
```

## Rate Limiting

The Git Wiki Builder API may enforce rate limits based on the GitHub API limits. Ensure you handle rate limiting in your application by checking the `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers in the response.

## SDK/Client Library Information

To facilitate integration with the Git Wiki Builder API, you can use the following SDKs or libraries:

- **Python**: Use the `git-wiki-builder` package for seamless integration.
- **JavaScript**: Use `git-wiki-builder-js` for Node.js applications.

## Interactive Examples

You can test the API endpoints using tools like [Postman](https://www.postman.com/) or [cURL](https://curl.se/). Below are some example cURL commands:

### Generate Wiki

```bash
curl -X POST https://api.example.com/generate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "repo_path": "/path/to/your/repo"
}'
```

### Validate Markdown

```bash
curl -X POST https://api.example.com/validate \
-H "Authorization: token YOUR_GITHUB_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "markdown_file": "path/to/your/file.md"
}'
```

## Versioning and Backwards Compatibility

The Git Wiki Builder API follows semantic versioning. Ensure you specify the version in your requests. The API maintains backwards compatibility for major versions, but breaking changes may occur in minor or patch versions.

## Code Examples

For detailed code examples, refer to the following links:

- [Python Example](https://github.com/example/python-project/wiki)
- [Node.js Example](https://github.com/example/nodejs-api/wiki)
- [Docker Example](https://github.com/example/docker-app/wiki)

---

This documentation provides a comprehensive overview of the Git Wiki Builder API, including its endpoints, parameters, responses, and examples. For further assistance, please refer to the [GitHub Discussions](https://github.com/example/git-wiki-builder/discussions) or [Report Issues](https://github.com/example/git-wiki-builder/issues).