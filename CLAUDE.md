# CLAUDE.md

## Project Overview

**autoflowgpt-link** is a minimal static redirect page that forwards visitors to the [AutoFlowGPT](https://chatgpt.com/g/g-6927b289fb94819188a4443d526a6ce7-autoflowgpt) Custom GPT on ChatGPT.

The entire application consists of a single `index.html` file using an HTTP `meta refresh` tag for instant client-side redirection.

## Repository Structure

```
autoflowgpt-link/
└── index.html          # Static redirect page (sole application file)
```

## Architecture

- **Type**: Static HTML page (no build step, no dependencies, no server-side logic)
- **Mechanism**: Uses `<meta http-equiv="refresh" content="0; url=...">` for zero-delay redirect
- **Fallback**: Displays "Redirecting to AutoFlowGPT..." text for users on slow connections or with meta-refresh disabled

## Development

### Prerequisites

None. This is a plain HTML file with no dependencies, package manager, or build system.

### Local Testing

Open `index.html` directly in a browser, or serve it with any static file server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

### No Build, Lint, or Test Commands

There are no build steps, linters, formatters, test suites, or CI/CD pipelines configured for this project.

## Conventions

- The repository targets simplicity. Avoid adding unnecessary tooling or complexity.
- The redirect URL points to a specific ChatGPT Custom GPT and should only be changed intentionally.
- Keep `index.html` as lightweight as possible (no JavaScript, no external stylesheets).

## Branch Strategy

- `main` — production branch
- Feature branches are used for changes and merged via pull request.
