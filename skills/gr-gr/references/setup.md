# Graft setup

This reference installs and configures the Graft CLI that the skill's workflows rely on.
Read it when the user asks to install, set up, or repair Graft for this skill.
Ordinary work assumes this setup is complete and does not read it.

## Graft as an upstream tool

The skill bundles no part of Graft.
Graft is developed upstream as [Trail-code](https://github.com/trailhq/Trail-Code), which publishes two npm packages with the same code map.
`@nanonets/graft` provides the `graft` command, and `@trailhq/trail-code` provides `trail`.
Graft is installed and updated separately from the skill, and the skill supports only the exact releases that [Compatibility](compatibility.md) lists.

Upstream's recommended setup installs `@trailhq/trail-code` and runs `trail init`.
That initialization writes agent instructions, skills, hooks, and MCP configuration into repositories and user settings, which this skill exists to avoid.
The skill therefore uses the `graft` command directly and never initializes a repository.
The required configuration below suppresses the repository writes that normal builds would otherwise make.
The runtime checks in Compatibility handle the side effects it does not prevent.

## Scope of setup

Setup follows these rules:

- **Request**: Set up only on an explicit request to install, set up, or repair Graft.
  A missing runtime or a prerequisite mismatch found during other work is reported, not repaired.
- **Completeness**: An installation request covers the required configuration as well, since the skill relies on it.
  Carry out every step below, or tell the user which steps remain and why.
- **User-level changes**: The steps change user-level state: the global npm packages, the shell profile or Windows user environment, and the global Git ignore file.
  Add only what is missing, and preserve existing content and an existing `core.excludesFile` setting.
- **Excluded operations**: Do not run `graft init` or `trail init`, and do not install the `trail` package as part of this setup.
  Do not update through `graft upgrade`, which also installs the `trail` command.
- **Optional capabilities**: Setup does not configure MCP servers, API providers, or Trail, and it does not activate any optional capability.

## Install a reviewed release

Install the CLI in the environment where the agent runs it; under WSL, that is the Linux environment.

1. Choose a release listed in [Compatibility](compatibility.md), the newest one unless the user names another.
1. Check that Node.js satisfies the release's `engines` requirement, shown by `npm view @nanonets/graft@<version> engines`.
   If Node.js is missing or too old, report it; installing or replacing Node.js is a separate decision for the user.
1. Install the release:

   ```sh
   npm install -g @nanonets/graft@<version>
   ```

   If npm reports a permission error, do not retry with `sudo`; report it, since changing npm's global prefix is a separate decision.
1. Confirm that `graft --version` prints the chosen release.

## Configure the runtime environment

Set the following variables in the environment inherited by the agent and CLI, and by any explicitly enabled MCP server or Trail runtime:

| Variable | Required value | Effect |
| --- | --- | --- |
| `GRAFT_NO_GITIGNORE` | `1` | Suppresses normal build-time `.gitignore` updates |
| `GRAFT_NO_IGNORE` | `1` | Suppresses normal build-time `.ignore` updates |
| `GRAFT_NO_SEED` | `1` | Disables cross-checkout/worktree index seeding |
| `GRAFT_NO_TRAIL_SWITCH` | `1` | Prevents automatic brand migration from Graft to Trail |

Exclude both `/graft/` and `/.trail/cache/` from Git while retaining `.trail/` learnings and shared hooks.
The platform examples append to an existing `core.excludesFile`, or Git's default global ignore file when that setting is absent.

These settings do not prevent directory migration, all existing wiring upkeep, or cloud activity.
Some reviewed releases can still build a missing index on the first query.
The skill retains the corresponding checks in [Compatibility](compatibility.md) and [Retrieval](retrieval.md).

### Linux and WSL

Add these exports to the environment used to launch the agent and CLI, for example `~/.profile` for a login shell, skipping lines already present.
For WSL, configure the Linux environment where Graft runs; Windows user variables alone do not establish these prerequisites.

```bash
export GRAFT_NO_GITIGNORE=1
export GRAFT_NO_IGNORE=1
export GRAFT_NO_SEED=1
export GRAFT_NO_TRAIL_SWITCH=1
```

Then add the ignore entries that are missing:

```bash
gr_gr_ignore=$(git config --global --path --get core.excludesFile)
if [ -z "$gr_gr_ignore" ]; then
    gr_gr_ignore="${XDG_CONFIG_HOME:-$HOME/.config}/git/ignore"
fi
mkdir -p "$(dirname "$gr_gr_ignore")"
for entry in /graft/ /.trail/cache/; do
    grep -qxF "$entry" "$gr_gr_ignore" 2>/dev/null || printf '\n%s\n' "$entry" >> "$gr_gr_ignore"
done
```

### Windows

Run the following in PowerShell to add the missing global ignore entries and set persistent user environment variables:

```powershell
$grGrIgnore = git config --global --path --get core.excludesFile
if (-not $grGrIgnore) {
    $grGrConfig = if ($env:XDG_CONFIG_HOME) { $env:XDG_CONFIG_HOME } else { "$HOME/.config" }
    $grGrIgnore = Join-Path $grGrConfig "git/ignore"
}
New-Item -ItemType Directory -Force (Split-Path -Parent $grGrIgnore) | Out-Null
$grGrExisting = if (Test-Path $grGrIgnore) { @(Get-Content $grGrIgnore) } else { @() }
foreach ($entry in '/graft/', '/.trail/cache/') {
    if ($grGrExisting -notcontains $entry) { Add-Content -Path $grGrIgnore -Value "`n$entry" }
}

[Environment]::SetEnvironmentVariable("GRAFT_NO_GITIGNORE", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_IGNORE", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_SEED", "1", "User")
[Environment]::SetEnvironmentVariable("GRAFT_NO_TRAIL_SWITCH", "1", "User")
```

### Verify the setup

Complete these checks once after setup and after changing the runtime launcher or its environment:

1. Restart the shell, agent launcher, and any explicitly enabled MCP server so they inherit the configured values.
   An agent cannot restart its own process, so it tells the user which processes to restart and leaves the next check to a new session.
1. Confirm that all four variables equal `1` in each runtime's actual environment.
   A shell profile or persistent Windows user value alone does not prove that an already running process inherited it.
1. Confirm that the effective global Git ignore file contains `/graft/` and `/.trail/cache/`.

These prerequisites do not authorize index creation, optional capabilities, API use, or configuration changes during ordinary retrieval.
