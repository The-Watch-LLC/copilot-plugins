# The Watch Copilot plugins

Plugin marketplace (`the-watch`) for GitHub Copilot. It contains only **first-party, vendor-official**
MCP servers. It holds configuration only: no secrets, keys or account identifiers.

| Plugin | Servers | Auth | Default |
|---|---|---|---|
| `cloud-docs` | Microsoft Learn (`https://learn.microsoft.com/api/mcp`), AWS Knowledge (`https://knowledge-mcp.global.api.aws`) | none | **Enabled** by enterprise managed settings and repo `.github/copilot/settings.json` |
| `cloud-ops` | Azure MCP (`@azure/mcp`, `--read-only`), AWS MCP Server (`mcp-proxy-for-aws-cli`, `--read-only`), Google Cloud `@google-cloud/gcloud-mcp`, NuGet MCP (`NuGet.Mcp.Server`) | your local `az` / `aws` / `gcloud` sign-in | Opt-in |
| `apple-xcode` | Xcode MCP bridge (`xcrun mcpbridge`) | local Xcode consent | Opt-in, macOS only |

## Use

```shell
copilot plugin marketplace add The-Watch-LLC/copilot-plugins
copilot plugin install cloud-ops@the-watch     # optional, live cloud (read-only)
copilot plugin install apple-xcode@the-watch   # optional, macOS + Xcode
```

`cloud-docs@the-watch` is enabled automatically for organization members through
`The-Watch-LLC/.github-private/copilot/managed-settings.json` and through each repository's
`.github/copilot/settings.json`.

### Prerequisites for `cloud-ops`

- Node.js (for `npx`), [uv](https://docs.astral.sh/uv/) (for `uvx`), .NET 10 SDK (for `dnx`).
- Signed in with `az login`, `aws sso login` (or another AWS profile), and `gcloud auth login` /
  `gcloud auth application-default login`. Servers only see what your own identity can see; prefer a
  read-only profile.

### Prerequisites for `apple-xcode`

Xcode open, with **Xcode > Settings > Intelligence > Allow External Agents to Use Xcode Tools** set to
*Always* or *While Xcode is Open*. See
[Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode).

## Format

Plugins follow [Agent Plugins 1.0](https://agent-plugins.org/): `plugin.json` and `mcp.json` at each
plugin root. Copilot cloud agent custom agents with credentials (Azure, AWS, Google Cloud) live in the
private governance repository `The-Watch-LLC/.github-private`.

## Changing this marketplace

Only first-party servers published by the vendor (Microsoft, AWS, Google, Apple, GitHub) are accepted.
Bump the plugin `version` in both `plugin.json` and `.github/plugin/marketplace.json` for every change.
