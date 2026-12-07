# FormAssembly plugin

Connects Grok Build to a FormAssembly account through the hosted MCP server at `https://app.formassembly.ai/mcp`.

The server owns the tools. This plugin supplies the server URL and a skill that tells the agent how to use them: share the preview URL while a new form is still building, and publish only when the user asks.

The plugin is free. Use of FormAssembly is covered by these documents:

- [Master Subscription Agreement](https://app.formassembly.ai/legal/terms)
- [Privacy Policy](https://app.formassembly.ai/legal/privacy)
- [Data Processing Agreement](https://app.formassembly.ai/legal/dpa)

## Install for a local test

Copy this directory to `~/.cursor/plugins/local/formassembly`, then run **Developer: Reload Window**. Confirm the FormAssembly server and the `formassembly` skill in **Customize**.

On Enterprise, an admin must allow local plugin imports.

The first tool call opens FormAssembly sign-in. Approve the requested permissions there. No API key is stored in this plugin.

## What the connection can do

List, create, and edit workflows. Rename a workflow or change its public URL. Publish or unpublish when that permission was granted. Mint a prefilled link. List connections and start connecting a service. Search FormAssembly docs. Send feedback.

Revoke the connection in FormAssembly at `/settings/authorized-apps`.
