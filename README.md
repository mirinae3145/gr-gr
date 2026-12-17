# Grasp Graft

`gr-gr` is a coding-agent skill for understanding code through the Graft CLI.
It selects targeted code searches and structural queries while keeping agent guidance outside the target repository.
Use it for implementation understanding, symbol or call relationships, and behavior changes; ordinary file search is sufficient for work needing no implementation understanding.

## Default workflow

The active workflow works as follows:

- **Retrieval**: It uses `graft ask`, `grep`, `skeleton`, `callers`, and `map`, with query-time structural refresh of the target checkout's own index.
- **Isolation**: Cross-checkout/worktree seeding is disabled with `GRAFT_NO_SEED=1`; another checkout's graph is not copied or used as a substitute.
- **Index creation**: A normal local `graft build` can create a missing index when the request or governing instructions authorize it.
- **No initialization**: Neither `graft init` nor `trail init` is part of this workflow.
- **Summaries**: Existing summaries remain usable as generated context, but the skill does not write or regenerate semantic content by default.

Complete the [setup](#setup) before using the skill.
Start with [SKILL.md](skills/gr-gr/SKILL.md), then load [Compatibility](skills/gr-gr/references/compatibility.md) and [Retrieval](skills/gr-gr/references/retrieval.md) when using Graft.

An unavailable, unlisted, or incompatible runtime falls back to ordinary source search without automatic upgrades.
Modern Graft shares implementation with Trail, so the compatibility guidance retains side-effect checks even though Trail use is inactive.

## Optional capabilities

Native `build --deep`, MCP, and Trail use are inactive by default.
Their procedures, setup example, and detailed compatibility evidence are preserved together in [Optional capabilities](skills/gr-gr/references/optional/README.md).
Their activation has these limits:

- **Explicit request**: Only an explicit request to use or review a named capability opens that guidance; installed tools, credentials, and existing summaries do not activate it.
- **Separate scope**: Reviewing a capability does not authorize execution, and requesting one does not activate the others.

These rules change the skill's behavior, not installed programs or connected MCP server configuration.

## Development background

The skill's motivation is to avoid repository-local agent-file generation.
Upstream supports direct builds and queries without initialization; this skill supplies external guidance and explicit boundaries for index creation and runtime side effects.
See [Contributing](CONTRIBUTING.md) for how changes assess both upstream compatibility and the value of this separate strategy.

## Setup

Graft is a separate upstream tool, and the skill bundles no part of it.
Before using the skill, install a reviewed release of the `graft` CLI and set the required environment variables and global Git ignore entries.
Each runtime needs its own working setup, including WSL and native Windows when both are used.
For this installation procedure, use Node.js and npm with a global prefix managed by the current user.

[Setup](skills/gr-gr/references/setup.md) gives the steps for Linux, WSL, and Windows.
Ask an agent with the skill installed to set up or repair the intended runtime, or to verify it without making changes.
A person can follow the same steps, deciding the points that it leaves to the user.
Use the `@nanonets/graft` package directly; upstream's recommended `trail init` writes agent files into repositories and user settings, which this skill avoids.

## AI assistance

This skill was developed with assistance from OpenAI Codex.

## License

This project is dedicated to the public domain under [CC0 1.0 Universal](LICENSE.txt).
