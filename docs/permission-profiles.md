# Permission profiles

Codex permission profiles appear alongside the adapter's existing modes. Session setup reads every page of `permissionProfile/list` for the session's `cwd`. Only allowed, user-defined profiles are offered; built-in IDs starting with `:` and disallowed profiles are omitted. `permissionProfile/list` does not read thread config, so the adapter passes the `permissions` table of `CODEX_CONFIG` to the app-server at startup, and the profiles defined there are listed too.

Each profile's mode ID is `permission-profile:<profile-id>`. Its name is the profile ID, and its description comes from Codex, falling back to `Use the <profile-id> Codex permission profile.` when absent.

## Selection over ACP

ACP v1 setup responses include profiles in `modes.availableModes` and the `mode` select config option. Clients can select a profile through `session/set_mode` with `modeId`, or `session/set_config_option` with `configId: "mode"` and `value: "permission-profile:<profile-id>"`.

ACP v2 exposes the same modes through the `mode` config option. Select a profile with `session/set_config_option`, using `configId: "mode"`, `type: "id"`, and `value: "permission-profile:<profile-id>"`. The response includes the updated config options. ACP v2 has no `session/set_mode` method.

When custom profiles exist, the config option groups entries under **Sandbox Modes** and **Permission Profiles**. Otherwise it keeps the existing flat list. Selecting an unavailable mode returns invalid params.

## Initial and restored modes

New, loaded, resumed, and forked sessions select the active custom profile reported by Codex when that profile is available. Built-in or unavailable active profiles keep the adapter's default mode: `agent` (Auto review), or the first of `workspace-write`, `read-only` and the remaining modes when managed requirements remove it.

`INITIAL_AGENT_MODE` overrides the active profile. Set it to an available mode ID, including `permission-profile:<profile-id>`. An unavailable override falls back to the default mode.

## Managed requirements

Session setup and `session/options` also read `configRequirements/read`. Codex rejects every turn whose approval policy, approvals reviewer or sandbox mode the managed requirements (`requirements.toml`, MDM or the ChatGPT workspace) do not allow. So the adapter omits the built-in and custom modes that use a disallowed value of `allowedApprovalPolicies`, `allowedApprovalsReviewers` or `allowedSandboxModes`. For example, `allowed_approvals_reviewers = ["user"]` removes `agent` (Auto review), and sessions start in `workspace-write`. Selecting an omitted mode returns invalid params.

Every mode stays offered when Codex reports no requirements, when the request fails, or when the requirements allow none of the modes. `allowedApprovalsReviewers` belongs to Codex's experimental schema, like the permission fields below.

## Applying permissions

Subsequent prompts send the selected profile ID as `turn/start.permissions`, without a legacy `sandboxPolicy`. `runtimeWorkspaceRoots` includes the session's `cwd` and additional workspace directories.

The permission fields on thread responses and `turn/start` belong to Codex's experimental schema. The adapter declares these extensions separately because `npm run generate-types` generates the stable schema.

## Approval settings

Custom modes take `approval_policy` and `approvals_reviewer` from the effective, cwd-aware `config/read` response. Absent or null values default to `on-request` and `user`. The previous turn's approval overrides do not change these defaults. The existing built-in ACP modes keep their own approval and sandbox settings.

A Codex permission profile has no approval settings of its own: Codex takes them from each turn request. To give profiles different ones, set `CODEX_ACP_PERMISSION_PROFILE_APPROVALS` to a JSON object keyed by profile ID. Each entry takes an optional `approvalPolicy` and `approvalsReviewer`, with the values of `turn/start`:

```json
{
  "asks": {"approvalPolicy": "on-request", "approvalsReviewer": "user"},
  "reviewed": {"approvalPolicy": "on-request", "approvalsReviewer": "auto_review"}
}
```

A field an entry omits, and a profile with no entry, keep the defaults above. Managed requirements are checked against the resulting values. An entry for a profile that is not listed has no effect. An unknown key or value stops the adapter at startup instead of falling back to the defaults.

## Launcher-owned session profiles

With launcher profiles configured, initialize advertises `_meta.codex.sessionPermissionProfiles: true` on ACP v1 and v2. Launcher profiles are those that `CODEX_CONFIG.permissions` defines, or the mode profiles of `CODEX_ACP_PERMISSION_PROFILE_CONFIG`. A trusted client may supply `_meta.codex.permissionProfiles` on session new, load, resume, or fork. The value is a native Codex `permissions` table containing complete definitions for launcher-owned profile IDs; unknown IDs or malformed tables return invalid params. Null or absent metadata keeps the launch configuration.

These definitions are applied through thread config, without changing the process-wide profile catalog or mode mapping. The client must preserve the launcher's protected paths in every supplied definition. Codex retains the definitions for subsequent turns and mode changes. Clients reopening a session supply its definitions again; this also supports workspaces prepared after the adapter process started.

## Skipped MCP servers

With launcher profiles configured, and when the request passes MCP servers, the responses to ACP v1 session new, load and resume carry `_meta.codex.skippedMcpServers`: the requested MCP servers that the adapter left out because a Codex config layer already declares the name, so Codex runs its own definition instead. A client that trusts a server it passed itself can tell from this list which names it does not control. The list is empty when nothing was skipped; an adapter that predates the field omits it.
