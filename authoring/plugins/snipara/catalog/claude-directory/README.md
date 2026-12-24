# Snipara

Snipara helps Claude answer questions using documents already stored in your
authorized Snipara project. Search the relevant knowledge, retrieve exact passages
and check the source behind an answer. A Snipara account, access to a project and
at least one document in that project are required. The plugin is free; any
Snipara service subscription is purchased separately on snipara.com.

## Connect and use

Add or connect the Snipara connector offered by Claude. Sign in through Snipara's
OAuth flow, review the requested access and choose a project you can access.
You can also tick other projects this connection may use. Claude Code connects
to the bundled remote MCP declaration; in Claude chat and Cowork, open the
plugin's Connectors tab and connect Snipara there. Reconnect to change that
choice. No API key or local credential file is required.

New to Snipara? Use Sign up in the connection page. If you have no project,
choose Set up my project and connect the repository or folder you work with.
The personal workspace is created if needed. New setup projects include
`SNIPARA_USAGE.md`; ask what it says about adding documents once it is indexed.
Add your own Markdown or text documents from the project's document import
controls on the Snipara website, or use its supported repository connection.
Check indexing before asking questions about a new source.

The connection uses the project you authorize by default. If you ticked other
projects, name the one you want and Claude sends it with the request; a project
you did not tick is refused. To add one, reconnect and tick it. This Directory
package cannot detect your local repository or switch projects on its own.

Try these requests with documents already present in your project:

- Find the documented setup steps for this project and cite the source.
- What conditions does the release note require before launch? Quote the relevant passage.
- What evidence is missing from the stored project documents for this decision?

Compare citations with the original Snipara documents. If no source supports an
answer, the plugin should say so. A project without indexed documents may return
no results. For connection problems, reconnect in Claude, check project access
and contact support if the problem persists.

## Scope and data handling

The plugin sends the project queries and source requests needed for your task
to Snipara's hosted MCP at https://api.snipara.com/mcp. OAuth credentials are
managed by the host. The chosen project's access controls still apply. Project
documents may contain personal information; the service's privacy policy covers
their processing and retention.

The connected server can also write. Three of the tools it offers to Claude by
default store or change data in Snipara when Claude calls them for your request:

- `snipara_remember_if_novel` saves a memory in your project; when a matching
  one exists it adds a corroboration to that memory instead. It can also mark
  older memories it replaces as superseded.
- `snipara_end_of_task_commit` records durable outcomes from a task summary as
  memories. Depending on what it is given, it can also add a draft decision or a
  team handoff.
- `snipara_inbox_review_apply` approves or rejects pending memories and draft
  decisions in your team's review Inbox, which can cover several of the team's
  projects. It requires a team administrator.

The server has further tools, which `snipara_help` describes and Claude can call
by name; some of them also store or change data in Snipara. Your role and the
access controls on the project decide whether a write is accepted. The service
also records requests, including question text, for usage and retrieval
reporting, and a project that has turned on failure capture can save a failed
call as a memory.

This package contains Markdown instructions, JSON configuration, license text
and one PNG icon. It has no hooks, scripts, local MCP process, package manager
configuration, installers or local workflow runtimes. Nothing in the package
runs on your machine, reads machine credentials, imports Claude files or chat
history, or indexes your local repository. Text that Claude passes to a tool,
including a write tool, is sent to Snipara.

This is the Claude Directory package. The separately distributed native plugin
has different local capabilities and installation requirements. Directory
validation, policy review and publication are separate from package preparation.

[Website](https://www.snipara.com) · [Documentation](https://www.snipara.com/docs/integration/claude-code) · [Support](https://www.snipara.com/contact) · [Privacy](https://www.snipara.com/privacy) · [Terms](https://www.snipara.com/terms)
