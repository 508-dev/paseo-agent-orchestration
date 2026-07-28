---
name: paseo-agent-orchestration
description: Coordinate trusted coding agents through a configured Paseo MCP server. Use when creating, resuming, inspecting, or safely prompting worktree-backed Paseo workspaces with stable repository and workspace aliases.
---

# Paseo Agent Orchestration

Use this skill only with an authorized, configured Paseo Streamable HTTP MCP
server. Treat transport setup, authentication, and client-specific tool IDs as
integration concerns: invoke only the native Paseo tools exposed by the active
client. Do not substitute shell commands, private package imports, or a
separate bridge when an operation is unavailable.

Use the following logical operations as provided by that MCP server:

- create and list workspaces;
- create agents and send agent prompts;
- get agent status, list agents, and get agent activity; and
- list or inspect providers and models only to answer an explicit
  provider/model question or diagnose a creation error.

Do not cancel, archive, kill, relabel, or approve permissions through this
skill. Do not select `full-access` unless the owner explicitly requests it and
the server confirms that the mode is valid.

## Resolve configuration

Before creating or resolving work, obtain a trusted, read-only repository alias
configuration supplied by the deployment or directly by the owner. Read
[references/configuration.md](references/configuration.md) for its required
shape and validation rules.

Treat repository aliases as exact keys. Never fuzzy-match, dynamically
register, or silently substitute a repository path. If the configuration is
missing, malformed, or lacks an alias, ask the owner for an exact path or an
updated configuration; do not guess.

Use lowercase dash-delimited workspace aliases matching
`[a-z0-9]+(?:-[a-z0-9]+)*`. Map each workspace alias to native Paseo records
as follows:

- set both workspace `title` and `worktreeSlug` to the workspace alias;
- apply the same `workspace` label to every agent in that workspace; and
- apply `repository` and `role` labels to every created agent.

Use `primary` for the first agent. This label convention makes aliases
recoverable from Paseo itself and preserves native IDs as the recovery path.

## Start a workspace

1. Require an exact repository alias, a valid new workspace alias, and the
   full task. List workspaces first. If the title or worktree slug already
   matches the alias, do not create a duplicate; resolve the existing agent.
2. Create a worktree-backed workspace using the configured repository path and
   base branch. Set the title and worktree slug to the workspace alias and use
   a branch name equivalent to `paseo/<workspace-alias>`.
3. Save the returned native `workspaceId`. Create exactly one primary agent in
   that workspace using configured provider, thinking, and mode defaults. Pass
   the full task as its initial prompt, run it in the background, and label it
   with `origin: paseo-agent-orchestration`, the exact workspace alias, the
   exact repository alias, and `role: primary`.
4. Report the alias, workspace ID, agent ID, worktree path, and current status.

Follow the actual MCP tool schema for field names and valid settings. If agent
creation fails after workspace creation, report the native workspace ID. On a
later retry, find that exact workspace and create its missing primary agent;
never create a second worktree merely to recover.

## Resolve and continue an agent

For a workspace alias, list workspaces and require exactly one title or
worktree-slug match. Then list agents and resolve one in this order:

1. one agent with an exact `workspace` label and `role: primary`;
2. one agent with an exact `workspace` label; or
3. an exact agent ID explicitly supplied by the owner and confirmed to belong
   to the selected workspace.

If multiple candidates remain, show their IDs, titles, roles, and statuses and
ask the owner which one to use. Do not select the most recent agent by
guesswork. View an unlabeled legacy workspace if needed, but require an
explicit workspace and agent ID before mutating it; do not auto-adopt it.

Immediately before every follow-up prompt, fetch the target agent status. Do
not send while it is running or initializing, while it has pending permissions,
or while it has an unrecognized attention condition. Report the state instead.
A finished or error attention marker may receive an explicit owner follow-up
only when the agent is otherwise idle or error.

If clear, send the owner's full prompt in the background. This preflight is
best-effort: concurrent MCP callers can still win a race. If a send reports a
conflict, busy state, or error, do not retry automatically. Fetch status and
report what happened.

## Inspect results and create siblings

- For status, fetch agent status and include pending permissions and attention.
- For completed results or "what happened?", fetch agent activity after status;
  do not create a new turn merely to obtain a result.
- Create a sibling only when the owner explicitly asks. Reuse the exact
  workspace ID, assign `role: sibling` or the requested role, and do not
  replace the primary agent.
- Preserve native workspace and agent IDs in every response.
