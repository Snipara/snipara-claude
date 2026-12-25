# Directory draft for OpenAI — 2026-12-25

- The directory draft (the package prepared for OpenAI's plugin directory) now declares its OAuth endpoints and resource in `mcp.json`: `authorizationUrl`, `tokenUrl`, `registrationUrl` and `resource`. OpenAI's portal requires the endpoints even though the server publishes them in its discovery metadata, and Snipara's authorization and token routes require the resource.
- Listing text: the capability reads "Save project memory" (it said "on request"), and the description says the assistant uses the write tools when you ask for it or when the task calls for a durable record, and is instructed never to store credentials.
- The draft README says what the connected server can write.
- `directory-draft` is refreshed from the current export; before this it still carried older manifests and skills.
- Claude Directory package 2.2.6 is unchanged. The native plugin stays 2.3.0; its profile version is now `2.3.0-profile.55926e56b0f0`, with no change to how it connects or runs.

# Claude Directory 2.2.6 — 2026-12-24

- The package no longer says it is retrieval-only. Anthropic's Claude Directory policy check refused 2.2.5 because the text said so while the connected Snipara server has tools that write.
- The README now says what the server can write. Three tools offered by default store or change data in Snipara when Claude calls them for your request: `snipara_remember_if_novel` saves a memory, `snipara_end_of_task_commit` records an end-of-task summary, and `snipara_inbox_review_apply` applies review decisions in the team Inbox. Further tools described by `snipara_help` can also write, and question text is kept in retrieval records.
- The skill calls a write tool only when you explicitly ask, says beforehand what will be stored or changed, and never writes as a side effect. It never builds user profiles or captures session memories automatically, and it refuses to store credentials, API keys, tokens, passwords or other secrets, even when asked.
- Claude Directory package 2.2.6, with release notes in `listing.json`. The native plugin stays 2.3.0; its profile version is now `2.3.0-profile.29277d8d9e62`. Its changes are wording only: `VERIFICATION.md` names the pins (Companion 9.3.0 and `create-snipara@3.1.4`), the Companion skill states the rule for a default-project mismatch in account mode more precisely, and listing text mentions the writes. Connections work as before and no action is required.

# Claude Directory 2.2.5 — 2026-12-24

- Texts now describe connections that cover several projects. In the OAuth consent the user chooses a default project and may tick other projects the same connection can use; the assistant names the target project with each request (`expected_project`), and a project that was not ticked is refused until the user reconnects and ticks it. A connection made on a project URL stays on that one project.
- Claude Directory package 2.2.5, with release notes in `listing.json`. The native plugin stays 2.3.0; its profile version is now `2.3.0-profile.e8bac7e331cd`.
- `VERIFICATION.md`: the Orchestrator removal note now gives the pins found in the code (Companion 9.3.0; the removed installer was `snipara-orchestrator==2.0.0`).
- `directory-draft` and `MIGRATION.md` updated to the same wording.

# 2.3.0 — 2026-11-27

- Retire the **Orchestrator** module. `catalog/orchestrator/`, `skills/orchestrator/`, the Python venv runtime adapter and the pinned `snipara-orchestrator==2.0.0` installer are removed. The CLI no longer accepts `install orchestrator`, the `orchestrator <args>` verb, or `configure --orchestrator on|off`.
- `validateConfig` now reads an older profile carrying `"orchestrator"` in `modules` and drops the switch (backward compatible); only `snipara` and `companion` remain.
- Plugin description, keywords, `shortDescription`, marketplace description, directory-draft, review fixtures, VERIFICATION, DISTRIBUTION, README and MIGRATION updated accordingly. Review case N2 no longer names Orchestrator.
- `connection: "source"` and the account-free local-work setup from the earlier 2.3 line remain unchanged.

# 2.0.0 — 2026-10-12

## 2.1.1

- Pin Orchestrator 1.12.1, preserving native plugin runtime routing without forwarding credentials.
- Reject the previous patch runtime and preserve both marketplace identities.

## 2.1.0

- Pin Companion 3.9.0 and Orchestrator 1.12.0.
- Add hook-free desktop exports and generic regression-test distribution.
- Preserve explicit project setup and local-engine credential isolation.

- Shared native plugin for Claude Code and Codex, with Snipara, Companion and Orchestrator enabled by default and independent off switches.
- Account OAuth asks users to choose an accessible project; plugin MCP is named snipara-plugin to coexist with global connections.
- Companion 3.7.0 and Orchestrator 1.9.0 are pinned, separately installed local engines. Enabling the plugin does not start workers or controllers.
- Existing Claude marketplace name snipara-plugins is preserved; its source now points to plugins/snipara. See MIGRATION.md.
- Hook-free directory draft, synthetic review fixtures and review instructions are included. Official directory submissions and approvals are pending.
- Native sourced-answer checks, local checkpoint/observe-mode checks, 23 package tests and isolated client installation checks are recorded. Refresh, reviewer access and recording remain pending.

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-02-02

### Added
- 4 new MCP tools matching Snipara SDK Phase 12 (orchestration) and Phase 13 (REPL context bridge):
  - `rlm_load_document` (PRO+) - Load raw document content by file path
  - `rlm_load_project` (TEAM+) - Load structured map of all project documents with token budgeting
  - `rlm_orchestrate` (TEAM+) - Multi-round context exploration (scan → search → raw load) in one call
  - `rlm_repl_context` (PRO+) - Package project context for REPL consumption with Python helpers
- 4 new user-invoked commands:
  - `/snipara:load-document` - Load raw document content
  - `/snipara:load-project` - Load project structure
  - `/snipara:orchestrate` - Multi-round orchestration
  - `/snipara:repl-context` - Build REPL context package
- 1 new model-invoked skill:
  - `orchestrate` - Auto-selects multi-round context exploration for complex queries

### Changed
- Plugin version bumped to 1.1.0
- Total commands: 16 → 20
- Total skills: 5 → 6
- Updated README with new tools reference table, architecture diagram, and examples
- Updated COMMANDS.md with new command mappings and usage examples

### Notes
- Synced with Snipara SDK commit ebf8b60 (Feb 1, 2026)
- Synced with Snipara VS Code extension v1.4.0

## [1.0.0] - 2026-01-29

### Added
- Initial release of Snipara + RLM Runtime Claude Code plugin
- 5 model-invoked skills:
  - `query-docs` - Auto-query Snipara documentation
  - `recall-context` - Auto-recall previous context and decisions
  - `plan-task` - Auto-generate execution plans
  - `execute-code` - Auto-execute code with RLM Runtime
  - `chunk-implement` - Chunk-by-chunk implementation workflow
- 14 user-invoked commands:
  - Workflow commands: `/snipara:lite`, `/snipara:full`
  - Documentation: `/snipara:search`, `/snipara:team`
  - Memory: `/snipara:remember`, `/snipara:recall`
  - Planning: `/snipara:plan`, `/snipara:decompose`
  - Team: `/snipara:shared`, `/snipara:inject`
  - RLM Runtime: `/snipara:run`, `/snipara:docker`, `/snipara:visualize`, `/snipara:logs`
- Integration with Snipara MCP server (39 tools)
- Integration with RLM Runtime for safe code execution
- SessionStart hook for auto-recall
- Comprehensive README with installation and usage instructions
- MIT License

### Notes
- Requires Claude Code v1.0.33 or later
- Snipara account required for context optimization features
- Docker required for RLM Runtime isolation features
- PostToolUse hooks work in CLI only (not VSCode extension)

## [Unreleased]

### Planned for v1.2
- Additional skills for testing, debugging, refactoring
- Integration with Snipara dashboard for usage stats
- Interactive config command `/snipara:config`
- Project templates support

### Planned for v2.0
- LSP integration for inline documentation hints
- MCP server bundled with plugin
- Visual context browser in IDE
- Enhanced team collaboration features
