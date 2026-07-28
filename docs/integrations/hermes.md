# Hermes integration

Use this adapter after configuring Hermes with an authorized Paseo Streamable
HTTP MCP server. Keep the endpoint URL, daemon password, and alias data in the
Hermes deployment configuration rather than this repository.

## MCP server

Name the configured server `paseo`. Hermes exposes its native MCP operations
under the `mcp-paseo` toolset, with tool IDs such as:

- `mcp_paseo_create_workspace` and `mcp_paseo_list_workspaces`;
- `mcp_paseo_create_agent` and `mcp_paseo_send_agent_prompt`;
- `mcp_paseo_get_agent_status`, `mcp_paseo_list_agents`, and
  `mcp_paseo_get_agent_activity`; and
- provider/model inspection tools only when an explicit provider or model
  question requires them.

Grant the `mcp-paseo` toolset and the skill-reading capability to the agent
that should use this skill. Do not grant shell access or broad daemon
credentials merely to resolve aliases.

## Private alias overlay

Deploy the public `paseo-agent-orchestration` skill unchanged, then render a
host-managed alias map to:

```text
references/aliases.md
```

Before a Hermes agent creates or resolves work, the local deployment overlay
may load that document with:

```text
skill_view("paseo-agent-orchestration", "references/aliases.md")
```

The rendered document should contain only the exact repository aliases, paths,
and defaults authorized for that host. Keep it untracked; the repository's
`.gitignore` intentionally excludes it.

## Why this stays separate

Hermes determines the MCP tool names and provides `skill_view`; other clients
may expose the same Paseo operations differently. Keeping those details in an
adapter leaves the core skill usable by any client that supports Agent Skills
and a configured Paseo MCP server.
