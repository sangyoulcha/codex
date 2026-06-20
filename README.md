# Git Workspace Bootstrap

This repository tracks source code and configuration for work created in this Codex workspace.

## Directory layout

- `work/`: human-authored source code, scripts, configuration, and notes that should be version controlled
- `outputs/`: generated artifacts, exports, and other run results that should stay out of Git

## Working rules

- Put new programs and project files under `work/`.
- Commit source files and reproducible configuration, not generated outputs.
- Do not commit secrets, tokens, or machine-specific local paths.
- Use small, feature-focused commits as the project grows.

## Git flow

- The repository starts as a local Git repository with the default branch set to `main`.
- Remote hosting such as GitHub can be added later once the project structure is ready.
