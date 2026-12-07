---
name: diagram-design
description: Use when creating concise document or slide diagrams, infographic types, or redrawing supported Mermaid, draw.io, Excalidraw, and PlantUML sources. Read diagram-choice first to select between this skill and Archify.
license: MIT
---

# Diagram Design — ai-config adapter

This is the fork's installed entry point. It replaces the upstream entry for ai-config installations; the upstream implementation stays unchanged in `skills/diagram-design/`.

## Before authoring

1. Read the `diagram-choice` skill. Honor an explicitly chosen tool and preserve the tool/source of an existing artifact. Use this skill for concise document/slide figures and supported redraw imports; use Archify for detailed structure, path exploration and configuration alternatives.
2. Read [ai-config integration](references/ai-config-integration.md). Its rules override the upstream first-use gate, shared-style writes, default typography/decorations and automatic issue reporting.
3. Resolve this entry directory through its actual filesystem link before constructing paths. The upstream skill directory is `../skills/diagram-design/` relative to this directory, within the same repository. Read the [upstream skill](../skills/diagram-design/SKILL.md), then only its selected type and branch references.
4. Run upstream scripts with their actual absolute paths under that upstream directory. Relative references in the upstream entry resolve from the upstream directory, not this adapter or the user's project.

## Delivering a diagram

- Preserve required relationships, conditions and fields. Split overview/detail figures when the selected type's budget requires it; never silently drop facts to fit a node limit.
- Use the project style and `modern-web-ui` rules described in the integration reference. The upstream default skin is reference material, not an automatic style choice.
- Run upstream `scripts/self_check.py` and `scripts/verify_geometry.py`, inspect the rendered result, and run requested exports. Disclose any unavailable runtime or unperformed check.
- Do not register plugins, MCP servers, GitHub Actions, automatic updates, profiles or external reports merely because the upstream docs describe them.

For provenance, upstream baseline and updates, read [FORK.md](../FORK.md).
