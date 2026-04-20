# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Face Shaper is an AI-powered face shape analysis and hairstyle recommendation web application. It uses Anthropic's Claude Vision API to analyze uploaded face photos, determine gender and face shape, then provide personalized hairstyle recommendations based on professional styling criteria.

**Tech Stack**: FastAPI (Python 3.12+), HTMX, Tailwind CSS, Jinja2 templates, Anthropic Claude Vision API

## Development Setup

This project uses **uv** (modern Python package manager) instead of pip/venv.

1. **Install dependencies**:
   ```bash
   uv sync
   ```

2. **Set up environment variables**:
   Create `.env` file with:
   ```
   ANTHROPIC_API_KEY=your_api_key_here
   ```

3. **Run development server**:
   ```bash
   uv run uvicorn app.main:app --reload
   ```
   Access at http://127.0.0.1:8000

## Development Commands

```bash
# Install dependencies (including dev dependencies)
uv sync

# Install only production dependencies
uv sync --no-dev

# Run development server with auto-reload
uv run uvicorn app.main:app --reload

# Run on specific host/port
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000

# Lint code with ruff
uv run ruff check .

# Format code with black
uv run black .

# Run tests (when available)
uv run pytest

# Add a new dependency
uv add package-name

# Add a dev dependency
uv add --dev package-name
```

## Docker

```bash
# Build image
docker build -t face-shaper .

# Run container (must provide ANTHROPIC_API_KEY)
docker run -p 8000:8000 -e ANTHROPIC_API_KEY=your_key_here face-shaper
```

## Architecture

### Application Flow

1. User uploads image via `/` (index.html)
2. Image POSTed to `/analyze` endpoint (app/main.py:34)
3. ClaudeVisionService encodes image to base64 and calls Claude Vision API (app/services/claude_service.py:105)
4. Claude analyzes face using structured prompt with gender-specific criteria
5. HTMX partial response (partials/results.html) displays results without page reload

### Key Architectural Patterns

**Service Layer Pattern**: Business logic isolated in `app/services/claude_service.py`. The ClaudeVisionService handles all Claude API interactions and prompt engineering.

**Configuration Management**: Uses Pydantic Settings (app/config.py) with @lru_cache for singleton configuration loaded from environment variables.

**HTMX-Driven Frontend**: Minimal JavaScript. Form submissions return HTML partials that HTMX swaps into the page. This keeps the frontend simple while providing dynamic UX.

**Template Globals**: Settings object is injected into Jinja2 template context globally (app/main.py:21) for access across all templates.

### Face Shape Analysis Logic

The application handles **gender-specific face shape analysis**:
- **Men**: 7 face shapes (Oval, Square, Heart, Round, Triangle, Oblong/Rectangle, Diamond)
- **Women**: 9 face shapes (Round, Oval, Inverted Triangle, Diamond, Triangle, Rectangle, Square, Heart, Oblong)

Criteria sourced from professional styling guides (Goodman's Barber Lounge for men, Headcurve for women). The entire prompt with detailed characteristics is embedded in ClaudeVisionService.face_shapes_prompt (app/services/claude_service.py:8).

### Error Handling

- File validation: type checking and 10MB size limit (app/main.py:37-45)
- API errors: ClaudeVisionService returns structured error responses with face_shape="error" (app/services/claude_service.py:160)
- JSON parsing fallback: If Claude doesn't return valid JSON, falls back to "unknown" response (app/services/claude_service.py:144)

## File Organization

```
app/
├── main.py              - FastAPI app, routes, template setup
├── config.py            - Pydantic Settings configuration
├── services/
│   └── claude_service.py - Claude Vision API integration
├── static/              - CSS/JS assets (served by FastAPI)
└── templates/
    ├── base.html        - Base template with Tailwind CDN
    ├── index.html       - Upload page
    └── partials/
        └── results.html - HTMX partial for analysis results
```

## Code Style

Configured in `pyproject.toml`:
- **Formatter**: Black (88 char line length)
- **Linter**: Ruff with pycodestyle, pyflakes, isort, flake8-bugbear rules
- **Type Checking**: Pyright (venv at .venv)
- **Target**: Python 3.12+

## Important Notes

- ClaudeVisionService.analyze_image() is defined as async but calls synchronous Anthropic client (app/services/claude_service.py:118). Consider using async client if performance becomes an issue.
- Claude model hardcoded to "claude-3-sonnet-20240229" (app/services/claude_service.py:119). To upgrade models, change this string.
- Image MIME type assumed as "image/jpeg" for all uploads (app/services/claude_service.py:132). This works but could be more precise.
- No database - application is stateless. All analysis results are returned directly to the client.
- No authentication/authorization - API key is server-side only. Consider rate limiting for production.
