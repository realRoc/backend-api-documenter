# Backend API Documenter

Automatically generate comprehensive backend API documentation in AGENTS.md format from FastAPI route files.

## Overview

This skill helps AI coding agents (Claude Code, Cursor, Windsurf, etc.) automatically generate complete backend API documentation by reading FastAPI route files and schema definitions, then creating detailed specifications following the AGENTS.md documentation standard.

## Features

- 📖 Scans FastAPI route files and Pydantic schemas
- 📝 Generates complete API endpoint documentation
- 🎯 Includes request/response models with field descriptions
- 🔐 Documents authentication and authorization requirements
- 🌐 Supports bilingual documentation (Chinese labels + English terms)
- ✅ Includes standard appendices (response format, i18n, auth, error handling)

## Installation

```bash
npx skills add realRoc/backend-api-documenter
```

## Usage

Once installed, you can ask your AI coding agent:

- "Document the backend API endpoints"
- "Generate API documentation for backend/app/api/v1/"
- "Create AGENTS.md with complete API specs"
- "Update API documentation after code changes"

## Documentation Structure

The skill generates comprehensive documentation including:

- **Module Overview**: API modules and base paths
- **Endpoint Details**: HTTP methods, paths, headers, request/response schemas
- **Business Rules**: Validation rules, authorization, workflow logic
- **Error Responses**: Complete error handling documentation
- **Standard Appendices**: Response format, i18n, authentication, best practices

## Requirements

- FastAPI-based backend
- Pydantic models for schemas
- Standard project structure (`backend/app/api/`, `backend/app/schemas/`)

## Example Output

See [references/doc_template.md](references/doc_template.md) for a complete documentation template example.

## Contributing

Contributions welcome! Please open an issue or PR.

## License

MIT
