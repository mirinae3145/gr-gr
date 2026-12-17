# Graft setup

This reference covers installation, configuration, and verification of the Graft CLI for this skill.
Read it on an explicit request to install, update, set up, repair, or verify Graft.
Ordinary work assumes this setup is complete and does not read it.

## Graft as an upstream tool

The skill bundles no part of Graft.
Graft is developed upstream as [Trail-code](https://github.com/trailhq/Trail-Code), which publishes two npm packages with the same code map.
`@nanonets/graft` provides the `graft` command, and `@trailhq/trail-code` provides `trail`.
Graft is installed and updated separately from the skill, and the skill supports only the exact releases that [Compatibility](compatibility.md) lists.

Upstream's recommended setup installs `@trailhq/trail-code` and runs `trail init`.
That initialization writes agent instructions, skills, hooks, and MCP configuration into repositories and user settings, which this skill exists to avoid.
The skill uses the `graft` command directly without running either tool's initialization command.
The required configuration suppresses normal build-time updates to `.gitignore` and `.ignore`.
The runtime checks in Compatibility handle the side effects it does not prevent.

## Scope of setup

Every runtime that uses Graft needs a working setup.
Limit checks and changes to the environments the user requested.
Treat WSL and native Windows separately.
For each target, follow the row that matches the request.

| Request | Action |
| --- | --- |
| Confirm or verify, including after a restart | Follow only [Verify the setup](#verify-the-setup) and report gaps without installing, repairing, or restarting anything. |
| Install or set up | Ensure a listed CLI is available, complete the required configuration, and verify the setup. |
| Repair | Verify first, fix only confirmed problems within scope, and recheck the affected settings. |
| Update | Install and verify the requested listed release or the newest listed release, and report unrelated configuration gaps. |
| Other work | Report an evident mismatch once and continue with ordinary source search. |

For changes, observe these limits:

- **User settings**: Change only the user's own installation, launch environment, and global Git ignore file as needed.
  Before correcting a differing variable, tell the user its current value.
  Preserve other content and the existing `core.excludesFile` setting.
- **Restart**: If you change the launch environment, use ordinary source search until the affected processes restart and pass verification.
  The version check is still part of setup.
- **Excluded operations**: Never run `graft init` or `trail init`.
  Do not install Trail or use `graft upgrade`, which also installs the `trail` command.
  Leave MCP servers, API providers, and optional capabilities unchanged.
- **Completion**: Report what changed, what was verified, and any steps still pending and why.

## Install a reviewed release

If the target runtime has a CLI, check `graft --version` against [Compatibility](compatibility.md).
If a listed version works, skip installation unless the user requests a different version or an update.
Change an installed version only on an explicit install or update request.
If a repair requires a version change, report it and leave that step pending.

When installation is needed and in scope, follow these steps:

1. Choose the newest listed release unless the user names another listed release.
   If the user names an unlisted release, stop the installation and report that it is unreviewed.
1. Check that `node` and `npm` belong to the target runtime and that `npm prefix -g` points to a user-managed installation.
   If either tool is missing or the prefix is shared or uncertain, stop the installation and report the blocker.
   Leave the prefix and system packages unchanged.
1. Check that Node.js satisfies the release's `engines` requirement, shown by `npm view @nanonets/graft@<version> engines`.
   If Node.js is incompatible, stop the installation and leave replacement to the user.
1. Install the release:

   ```sh
   npm install -g @nanonets/graft@<version>
   ```

   Report permission errors without retrying with `sudo`.
1. Confirm that `graft --version` prints the chosen release.
   If another `graft` earlier on `PATH`, such as one from a different install method, shadows the new one, report it instead of removing it.

## Configure the runtime environment

Set the following variables in the environment inherited by the agent and CLI, and by any explicitly enabled MCP server or Trail runtime:

| Variable | Required value | Effect |
| --- | --- | --- |
| `GRAFT_NO_GITIGNORE` | `1` | Suppresses normal build-time `.gitignore` updates |
| `GRAFT_NO_IGNORE` | `1` | Suppresses normal build-time `.ignore` updates |
| `GRAFT_NO_SEED` | `1` | Disables cross-checkout/worktree index seeding |
| `GRAFT_NO_TRAIL_SWITCH` | `1` | Prevents automatic brand migration from Graft to Trail |

Exclude both `/graft/` and `/.trail/cache/` from Git while retaining `.trail/` learnings and shared hooks.
Follow [Global Git ignore](#global-git-ignore) for either platform.

These settings do not prevent directory migration, all existing wiring upkeep, or cloud activity.
Some reviewed releases can still build a missing index on the first query.
The skill retains the corresponding checks in [Compatibility](compatibility.md) and [Retrieval](retrieval.md).

### Linux and WSL

Add these exports to the environment used to launch the agent and CLI.
An example is `~/.profile` for a login shell; otherwise use the file that the agent's shell actually reads.
Skip lines already present, and replace an export of the same variable with another value instead of adding a second one.
For WSL, configure the Linux environment where Graft runs; Windows user variables alone do not establish these prerequisites.

```bash
export GRAFT_NO_GITIGNORE=1
export GRAFT_NO_IGNORE=1
export GRAFT_NO_SEED=1
export GRAFT_NO_TRAIL_SWITCH=1
```

### Windows

In PowerShell, check each persistent value with `[Environment]::GetEnvironmentVariable($name, "User")`.
Run only the lines needed to add missing values or correct differences already reported to the user.

```powershell
[Environment]::SetEnvironmentVariable("GRAFT_NO_GITIGNORE", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_IGNORE", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_SEED", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_TRAIL_SWITCH", "1", "User")
```

### Global Git ignore

Before writing, identify the user's ignore file and check the [effective rules](#check-the-effective-rules).
If both cache paths are already ignored and shared files remain visible, leave the file alone.

1. Run `git config --global --includes --path --get core.excludesFile` in the target runtime.
   On success, use the returned path.
   Only exit status 1 with no output or diagnostic means the setting is absent.
   Report other failures and stop this step.
1. When absent, use `$XDG_CONFIG_HOME/git/ignore` or, if that variable is unset or empty, `$HOME/.config/git/ignore`.
   On Windows use `$env:XDG_CONFIG_HOME` for the first base.
1. Check that the absolute path, including any symlink targets, identifies the user's global ignore file outside project checkouts.
   If the path is relative, empty, shared, or ambiguous, report it and skip the write.
   If conditional includes or other overrides make the effective file uncertain, report the discrepancy and skip the write.
1. Inspect existing rules before adding entries.
   If an exception re-includes a cache or a broader rule hides shared files, report the conflict and skip the write.
   Otherwise assign the checked path to `gr_gr_ignore` in Bash or `$grGrIgnore` in PowerShell and use the corresponding example.

In Bash, accept both LF and CRLF when looking for existing entries:

```bash
(
    set -e
    [[ ${gr_gr_ignore-} == /* ]] || exit 1
    mkdir -p -- "$(dirname -- "$gr_gr_ignore")"
    for entry in /graft/ /.trail/cache/; do
        if [[ -e $gr_gr_ignore ]]; then
            grep -Fx -e "$entry" -e "$entry"$'\r' -- "$gr_gr_ignore" >/dev/null && continue
            [[ $? == 1 ]] || exit 1
        fi
        printf '\n%s\n' "$entry" >> "$gr_gr_ignore"
    done
)
```

In PowerShell, use literal paths and case-sensitive comparisons:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    if (!$grGrIgnore -or $grGrIgnore -notmatch '^(?:[A-Za-z]:[\\/]|\\\\[^\\]+\\[^\\]+\\)') { throw 'Expected an absolute path' }
    [IO.Directory]::CreateDirectory([IO.Path]::GetDirectoryName($grGrIgnore)) | Out-Null
    $existing = if (Test-Path -LiteralPath $grGrIgnore) { Get-Content -LiteralPath $grGrIgnore }
    foreach ($entry in '/graft/', '/.trail/cache/') {
        if ($existing -cnotcontains $entry) { Add-Content -LiteralPath $grGrIgnore -Value "`n$entry" }
    }
}
```

### Check the effective rules

Use a disposable empty Git repository outside project checkouts in the target runtime.
Create it with `git init -q <temporary-directory>` and discard it after the check.
Do not change any project files or Git settings.
Run `git -C <temporary-directory> check-ignore -q --no-index -- <path>` separately for each probe.

| Probe path | Expected exit status |
| --- | --- |
| `graft/probe` | 0 (ignored) |
| `.trail/cache/probe` | 0 (ignored) |
| `.trail/learnings/probe` | 1 (visible) |
| `.trail/hook.cjs` | 1 (visible) |

For unexpected results, replace `-q` with `-v` to identify any matching rule.
Inspect parent directories and later negations as well.
Report conflicts, command failures, and any unmet expectations after setup as incomplete verification.

### Verify the setup

Verification is read-only for the installation, settings, and project.
Run it on request, after setup, and after a change to the launcher or its environment.
Check each requested runtime independently.

1. Confirm that `graft --version` resolves to a [listed release](compatibility.md) in the target runtime.
   Check the requested version when specified.
1. [Check the effective rules](#check-the-effective-rules) for that runtime.
1. If a launch environment change is pending, tell the user which shell, agent launcher, or explicitly enabled MCP server needs restarting.
   Defer the final check until the user performs it or requests verification in the restarted runtime.
1. Confirm that all four [required variables](#configure-the-runtime-environment) equal `1` in the actual runtime.
   Use `env | grep '^GRAFT_NO_'` or `Get-ChildItem Env:GRAFT_NO_*` there.
   For an MCP server, check the environment its launcher passes to it.
   A shell profile or persistent Windows user value alone cannot establish inheritance.

Report missing or unverified prerequisites and use ordinary source search while any remain.
Once verification succeeds, the current runtime can use the default workflow without another restart.
Verification does not authorize index creation, optional capabilities, API use, or configuration changes.
