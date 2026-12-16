# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates

- **Wait for pull request events with GitHub CLI (November 2026, preview).** `gh event listen` waits for a pull request to change, such as a submitted review, instead of polling in a loop. This matters for scripts and agent loops, which can pause until the event arrives. Event Streams access is required. [Source: GitHub Changelog](https://github.blog/changelog/2026-11-19-wait-for-pull-request-events-with-github-cli/)
- **Build once, run on any agent: A practical guide to agent skills (November 12, 2026).** Agent skills are versioned `SKILL.md` directories that capture repeatable work for review and reuse. The post notes that skills do not grant access; tools, credentials, and permissions still come from the host environment. [Source: GitHub Blog](https://github.blog/ai-and-ml/github-copilot/build-once-run-on-any-agent-a-practical-guide-to-agent-skills/)
- **Awesome Copilot workflows.** The community collection includes example workflow files you can read and adapt to learn how agentic automation is structured. [Source: Awesome Copilot workflows](https://github.com/github/awesome-copilot/tree/main/workflows)
