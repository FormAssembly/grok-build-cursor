---
name: formassembly
description: >-
  Build, edit, publish, and look up FormAssembly workflows through the
  FormAssembly MCP server. Use when the user mentions FormAssembly, a workflow,
  a form, a prefilled link, publishing, or connecting Salesforce, Google,
  Microsoft, Dynamics, Stripe, or PayPal to a FormAssembly workflow.
---

# FormAssembly

The FormAssembly MCP server is the source of the tools. Call those tools. Do not invent workflow ids, field ids, provider ids, or URLs.

Sign-in uses FormAssembly's own page. The user approves scopes there. If a tool returns an authentication-required response, or the user asks to connect or sign in, call `mcp_signin_url` and give them the URL as a link.

## Create and change workflows

`create_workflow` needs `title` and `instructions`. `modify_workflow` needs a workflow UUID from `list_workflows` and `instructions`.

Both save a draft. They publish only when the instructions you pass ask them to, and only when this connection may publish.

`create_workflow` returns as soon as the workflow row exists. The form is still building. Read `status` on the result.

- Tell the user the form is being built.
- Share the preview (`test`) URL so they can watch it fill in. That takes one to three minutes.
- Do not say the form is ready, done, or built.
- Do not list its fields or steps. You do not have them yet.
- Do not present the live URL as working. It works only after publish.

`modify_workflow` can take one to three minutes. If the call times out, ask the user to check the draft in FormAssembly before you call it again.

A background build can fail after the tool returns. If the preview still shows the building placeholder, call `modify_workflow` to finish it.

## Publish

Call `publish_workflow` only when the user asks to publish. Then share the live URL that tool returns.

Call `unpublish_workflow` only when the user asks to take a workflow offline.

If either tool is missing, this connection cannot publish. Tell the user they can publish or unpublish in FormAssembly, or disconnect and reconnect FormAssembly and approve the publish permission.

## Names and URLs

A workflow has two names.

- The internal name is what the account sees in the list and the builder. Change it with `set_workflow_name`. It takes effect immediately.
- The public name is what respondents see. Change it through `modify_workflow`. It goes live on publish.

If the user says "rename" and does not say which name, ask before you call a tool.

`set_workflow_slug` changes the public URL immediately, including on a live workflow. The old URL stops working. There is no redirect. Shared links, embeds, and emailed resume links break. If the workflow is live, say that and wait for an explicit yes before you call it.

## Other tools

- `list_workflows` pages results. Request the next page when `totalPages` is greater than `page`. Use an id from this list for later calls.
- `create_prefilled_link` makes a recipient-specific link. Treat the URL as sensitive. Do not reuse it for another recipient. A `test` link opens only for the signed-in user who requested it. Do not send a test link to a respondent. Choice fields take option ids, not labels.
- `list_connections` shows connected services. A row with `invalid_at` set must be reconnected before a workflow can use it.
- `connect_service` returns an authorization URL. The user must open it. Then poll `list_connections` until that provider appears. You cannot approve the provider for them.
- `list_identity_providers` is read-only. Use a returned record id for `identity.providerId`. Use a listed claim name only. If the list is empty, an admin adds providers in FormAssembly settings.
- `search_docs` answers product questions. If an article audience is `admin`, say those steps are for an account admin.
- `submit_feedback` sends feedback to FormAssembly. If it is missing, tell the user they can send feedback from FormAssembly, or reconnect and approve that permission.

Respondents fill a form in the browser. This connection cannot fill or submit a form inside the chat.
