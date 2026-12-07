# Fork maintenance

This public fork is `superego18/diagram-design`, based on `cathrynlavery/diagram-design` at commit `1bb5245b95b6c61cc66e616e13005cb8ded7ad36` (2026-12-07 UTC). The upstream MIT license remains in `LICENSE`.

## Layout and installed entry

- `skills/diagram-design/` is the unmodified upstream skill, including all type references, scripts, templates and examples.
- `diagram-design/` is the ai-config adapter. ai-config links this directory into Claude and both Codex homes. Its same-name entry takes precedence over the upstream `skills/diagram-design/` entry for this installation.
- The adapter reads upstream files using repository-relative paths after resolving the installed link. Keep this repository intact; copying only the adapter directory is not supported.
- The full upstream development repository is retained. Plugin manifests and MCP code are available for upstream maintenance, but ai-config does not register them.

## Branches and updates

- Keep local integration on `dev_chanju`. The ai-config gitlink, not a floating branch, selects the installed commit.
- Develop updates on a separate branch/checkout; keep the installed submodule checkout stable.
- Fetch upstream explicitly, choose a full `upstream/main` SHA, merge it into a review branch, and check both upstream behavior and adapter links before updating `dev_chanju` and ai-config's gitlink. Do not automatically pull a marketplace or the latest branch into an installation.
- Keep fork behavior in the adapter and fork documentation. Avoid editing upstream scripts or templates for local workflow policy.
- Preserve upstream license and source history. This is a public repository: keep private project material, credentials and installation/session records outside it.

## Validation scope

For upstream code changes, follow the upstream maintainer gates in `AGENTS.md`, `CONTRIBUTING.md` and `.maintainer-policy.json`. For the adapter, verify link resolution against the complete checkout, basic diagram checks/export, ai-config source inventory and installer discovery. Record executed, failed and unavailable gates distinctly in the change report.
