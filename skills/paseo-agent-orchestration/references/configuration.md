# Alias Configuration Contract

Read this reference before resolving a repository alias or applying creation
defaults. The installing environment must supply the configuration through a
trusted, read-only mechanism. This public skill does not prescribe a file path
or bundle a host-specific alias map.

## Schema

Use this JSON shape:

```json
{
  "schemaVersion": 1,
  "defaults": {
    "provider": "provider/model",
    "thinking": "high",
    "mode": "auto-review",
    "baseBranch": "main"
  },
  "repositories": {
    "repository-alias": {
      "path": "/absolute/path/to/source/checkout",
      "baseBranch": "main"
    }
  }
}
```

`schemaVersion` must be `1`. `repositories` must be an object keyed by exact,
nonempty aliases. Every selected repository must provide an absolute `path` and
a nonempty `baseBranch`; a repository-level `baseBranch` overrides the default.

`defaults.provider`, `defaults.thinking`, and `defaults.mode` are creation
defaults, not permission grants. Require an explicit owner choice when a needed
value is absent or rejected by the Paseo server. Use `auto-review` only when it
is configured or explicitly requested.

## Delivery and validation

- Permit only an owner- or administrator-approved configuration source.
- Treat paths, aliases, provider choices, and endpoint credentials as local
  deployment data. Do not publish them in prompts, source control, or logs.
- Reject malformed JSON, unsupported schema versions, duplicate or ambiguous
  aliases, relative paths, and missing requested aliases.
- Do not discover repositories from the terminal or register a path merely
  because it exists locally.

The [example configuration](../../../examples/repositories.json) contains
placeholder values only.
