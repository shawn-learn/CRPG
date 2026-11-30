---
id: 00.rule-format
title: Rule format
status: draft
version: 1
depends_on: []
used_by: []
tags: [meta]
---

# Rule format

Every rule file uses the same layout so a player, a GM and the rules software can all read it the same way. Delete a section only if it truly does not apply; write "None" instead where possible.

## Front matter fields

| Field | Meaning |
|---|---|
| `id` | Unique, stable id: section number + file name, e.g. `06.initiative`. Never reuse an id. |
| `title` | Human name. |
| `status` | `empty`, `draft`, `playtest` or `stable`. |
| `version` | Bump when the rule changes meaning. |
| `depends_on` | Ids of rules this one needs (e.g. `01.core-roll`). |
| `used_by` | Ids of rules that rely on this one. |
| `tags` | Keywords from [keywords and tags](keywords-and-tags.md). |

## Sections

- **Summary**: one or two sentences a new player can read in the rules assistant tooltip.
- **Inputs**: every value the rule reads (trainings, ranks, DC, conditions, positions).
- **Procedure**: numbered steps, in order. One action per step.
- **Outputs and effects**: everything that changes as a result (HP, conditions, positions, resources).
- **Interactions and stacking**: how this rule combines with others, and which wins.
- **Edge cases**: odd situations and the ruling for each.
- **Worked examples**: at least one full example with real numbers.
- **Software notes**: what the program must track, validate, or show; anything left to GM judgment.
- **Open questions**: undecided points. Move answers to the design log.

## Keywords: MUST, MAY, NEVER

Write **MUST** for required steps, **MAY** for options, **NEVER** for forbidden ones, so the software can turn them into checks.

## Cross-references

Link other rules by relative path and mention their id, e.g. [Core roll](../01-core-rules/core-roll.md) (`01.core-roll`).
