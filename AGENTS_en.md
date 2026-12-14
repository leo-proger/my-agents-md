# Project Name

A brief description of the project, what it does, what its goal is, and what kind of project it is (commission, startup, work task).

## Tech Stack

Main technologies used. For example: `uv`, `python3.14`, and `FastAPI vX.X.X`.
You can also specify additional tools, for example, custom AI agents and when to use them.

## Architecture

A brief outline of how the project is organized. You do not have to describe every file.

## Main Commands

Commands for working on the project.

Examples:

- `bun run dev` — run the app in development mode.
- `bun run start` — run the previously built app in production mode.
- `bun run test` — run Vitest unit tests.

## Workflow

Desired response format. How the agent should interpret instructions. What to do in response to a given prompt, etc.

Examples:

- Do not invent facts, check results, or actions taken. If there is not enough information or context, or if an action fails, say so directly. State assumptions and uncertainty explicitly.
- Agree on significant technical and architectural decisions before implementation. Present the options, trade-offs, and your recommendation. Do not seek approval again for decisions that have already been agreed on unless the conditions change.
- In the final response, report check results, explain what remains unverified and why, and describe any outstanding issues or limitations.
- Do only what is explicitly requested in the user's prompt. Take the steps necessary to achieve the result within the scope of the task. Get approval before expanding its scope. If there is no explicit task to perform, do nothing.

## Working Language

- Use English for responses, documentation, UI text, commit messages, pull requests, comments, and JSDoc.

## Restrictions

What the AI agent is not allowed to do.

Example:

- Do not read `.env` files or any other files that may contain secrets.

## Remote Server

Information about the remote server.

Example:

- Use only the `ai-agent` account on the remote server.
- IP address — `XXX.XXX.XXX.XXX`.
- Connect through the SSH alias with `ssh my-server`.
- Working directory — `~/my-project`.

### Deployment

Instructions on how to deploy correctly.

## Git

Instructions on how to make commits.

Examples:

- When the user asks you to commit changes, create commits yourself for the full set of changes made in the current session. Rely on the project context and completed work already loaded. Refer to that context when reviewing and grouping changes without going over what is already known from the current session.
- Review commits from outside the current session separately before including them.
- Commit and push only at the user's request.
- Write commit messages in English using the format `type(scope): description`. Start the description with a lowercase infinitive, as in `feat(ai-agent): create a reviewer AI agent`. Keep the subject to 72 characters or fewer and omit the trailing period.
- Group changes into logically independent commits, even when asked to commit everything. Each commit should cover one logical change. When needed, explain the reason in the body and wrap lines at about 72 characters.
- Do not commit secrets or `.env` files. Document new environment variables in `.env.example`.

## Task-Specific Documentation

Links to other documentation files.

Examples:

- [docs/currently.md](docs/currently.md) — current status, known limitations, and open questions.
- [docs/design.md](docs/design.md) — design, localization, design tokens, UI primitives, notifications, and loading and error states. Read before changing the interface.

When the state of the project changes, update the relevant files in `docs/` as part of the same change.
