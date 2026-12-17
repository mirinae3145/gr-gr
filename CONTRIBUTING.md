# Contributing

Read the [README](README.md) for the project's purpose and [SKILL.md](skills/gr-gr/SKILL.md) for the current workflow.

## Keep the strategy justified

`gr-gr` is motivated by using the code map without generating repository-local agent instructions, skills, or hooks.
It keeps agent guidance in a separately managed skill and uses upstream retrieval and structural refresh directly.
Generated graph caches are distinct from agent configuration; avoiding the latter does not mean avoiding all local generated files.
These motivations are reasons to reassess the strategy, not permanent requirements to remain different from upstream.

When reviewing an upstream release or changing the workflow, distinguish two questions:

- Does the current strategy still work with the upstream implementation?
- Does it still offer enough benefit over upstream's recommended workflow to justify its extra procedures and compatibility guidance?

Passing compatibility checks answers the first question, not the second.
Compare the relevant upstream approach with the problem this skill is intended to solve.
Where the answer depends on behavior, use source inspection and practical examples.
Distinguish upstream's recommended setup from its available capabilities: check whether direct commands or a user-level integration already meet the need without repository-local agent files.

Explain which differences remain useful and which can be simplified or removed.
If the strategic comparison is incomplete, state that limit rather than treating compatibility as evidence of continued advantage.

## Environment assumptions

The skill's [Setup](skills/gr-gr/references/setup.md) reference defines the required installation and configuration for both active and optional workflows.
Keep verification read-only and limit changes to the requested operation and runtimes.
Ordinary work assumes the setup without rechecking it.

Keep the skill's environment assumptions consistent with that setup, without duplicating its installation or verification procedure elsewhere.
When the releases listed in Compatibility change, check that the installation step still selects a listed release.
Retain runtime checks for effects the required settings do not prevent.

## Active and optional workflows

The default workflow is Graft CLI structural retrieval and authorized normal local builds.
Each checkout uses its own index; do not substitute a main checkout's graph.
Native deep enrichment, MCP, and Trail use are preserved in the [optional bundle](skills/gr-gr/references/optional/README.md), but require an explicit request before their guidance is loaded.

These capabilities and cross-checkout index seeding are disabled by default.
The maintainer currently considers the potential side effects to outweigh the benefits they have personally experienced.
This is entirely the maintainer's subjective judgment, not an empirical finding that these features are ineffective or harmful in general.
The decision is provisional: the maintainer may reactivate them later, individually or together.
Preserve the retained procedures and rationale so that reassessment does not require reconstructing the strategy.

Keep dormant procedures out of the default reading path; retain only the side-effect boundaries that still apply to the active Graft executable.
Reviewing or enabling one optional capability must not silently enable another.
An explicit request to use an optional capability does not change the default policy or enable cross-checkout seeding.
Those require a separate decision to change the policy.

## License of contributions

By contributing, you agree to dedicate your contribution to the public domain under [CC0 1.0 Universal](LICENSE.txt).
