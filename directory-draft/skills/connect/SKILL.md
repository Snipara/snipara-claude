---
name: connect
description: Connect Snipara Hosted MCP, check the configured project and diagnose account access. Use when the user asks to connect Snipara or troubleshoot its connection.
disable-model-invocation: true
---

Read this plugin's `../../config.json` to identify account or explicit-project
connection mode. In account mode, native OAuth asks the user to choose a
default Snipara project and lets them tick other accessible projects; no project is preset by the plugin. Ask the native client to connect or authorize Snipara using its
standard OAuth flow. Never request a token or API key in chat or place one in a
manifest. Do not claim authorization until a real tool request succeeds.

Use this plugin's MCP connection named `snipara-plugin`.
Once connected, call `snipara_stats` to observe the default project ID,
then `snipara_help` to report the observed tool availability.
Answer a sourced question only from returned project context. If authentication
or project authorization fails, explain the observed error. Reconnect through native OAuth to change the default project or the allowed list in account mode.
When the user wants another project that is in the list the connection announces, send it as `expected_project` with every call; otherwise ask them to reconnect.
An explicit project-mode review fixture remains bound to its configured URL.
Do not use another global connection or claim project selection without a
successful tool request. Report the connection actually observed in this host;
another host's successful login does not establish this host's access.

This directory variant contains Hosted MCP and context/memory skills. It does
not contain Companion, lifecycle hooks, installers or access to a
local repository. Do not run local commands to install missing capabilities.
