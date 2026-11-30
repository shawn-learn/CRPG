# Rulebook

All rules for the game, one folder per category. Each folder has a README that says what belongs there, a checklist of topics other TTRPGs cover, and stub files to fill.

| Folder | Section | What it covers |
|---|---|---|
| [00-overview](00-overview/README.md) | Overview | The pitch, the design pillars, and the vocabulary for the whole game. Read this first. |
| [01-core-rules](01-core-rules/README.md) | Core rules and dice | The one resolution mechanic everything else builds on: what you roll, what you roll against, and what the result means. |
| [02-character-creation](02-character-creation/README.md) | Character creation | Step-by-step building of a new character, from concept to first session. |
| [03-trainings-and-skills](03-trainings-and-skills/README.md) | Trainings and skills | Every training a character can put points into. This replaces both ability scores and skills. |
| [04-progression](04-progression/README.md) | Progression and leveling | How characters grow between sessions. |
| [05-feature-web](05-feature-web/README.md) | Feature web | The tree of features unlocked through trainings, including hybrid features. |
| [06-combat](06-combat/README.md) | Combat | The structure of a fight: turns, attacks, damage and positioning. |
| [07-actions-and-conditions](07-actions-and-conditions/README.md) | Actions and conditions | A reference list of every action a character can take and every condition that can affect them. |
| [08-health-and-healing](08-health-and-healing/README.md) | Health and healing | Hit points, wounds and every way a character recovers them. |
| [09-magic-and-spells](09-magic-and-spells/README.md) | Magic and spells | How magic is fueled, cast and limited, plus the spell lists. |
| [10-equipment-and-economy](10-equipment-and-economy/README.md) | Equipment and economy | Weapons, armor, gear, money and what things cost. |
| [11-crafting](11-crafting/README.md) | Crafting | Making, repairing and improving items. |
| [12-social](12-social/README.md) | Social interaction | Talking, persuading, deceiving and building relationships. |
| [13-exploration](13-exploration/README.md) | Exploration | Dungeons, wilderness sites and discovery outside of combat. |
| [14-travel](14-travel/README.md) | Travel | Overland and sea journeys between places. |
| [15-rest](15-rest/README.md) | Rest | Short and long breaks: what they restore and what they cost. |
| [16-downtime](16-downtime/README.md) | Downtime | What characters do between adventures. |
| [17-factions-and-reputation](17-factions-and-reputation/README.md) | Factions and reputation | Organizations in the world and how the party stands with them. |
| [18-monsters-and-bosses](18-monsters-and-bosses/README.md) | Monsters and bosses | Building creatures, monster roles and boss rules. |
| [19-encounters](19-encounters/README.md) | Encounters and budget | Building and balancing encounters of any kind. |
| [20-gm-tools](20-gm-tools/README.md) | GM tools | Advice and tools for running the game. |
| [21-world-and-lore](21-world-and-lore/README.md) | World and lore | The setting: places, history, peoples and gods. |
| [22-crpg](22-crpg/README.md) | CRPG adaptation | How the tabletop rules turn into the computer game. |
| [99-appendices](99-appendices/README.md) | Appendices | Reference tables, the design log and open questions. |

## Writing crunchy rules

These rules are meant to be detailed enough for software to check and explain them to new players. Every rule file follows [rule format](00-overview/rule-format.md):

- YAML front matter with a unique `id` (section number + file name), `status`, `version`, `depends_on`, `used_by` and `tags`.
- Fixed sections: Summary, Inputs, Procedure, Outputs and effects, Interactions and stacking, Edge cases, Worked examples, Software notes, Open questions.
- Templates (`*-template.md`) define the fields every training, feature, spell, item, condition, action and monster must have, so they can become data later (see [22-crpg/data-schemas.md](22-crpg/data-schemas.md)).

## Conventions

- Folders are numbered in reading order. Leave gaps or add letters (e.g. `06a-...`) to insert new ones.
- File names are lowercase-with-dashes.
- A stub starts with `> Status: empty.` Change it to `> Status: draft` or `> Status: stable` as you go.
- Record decisions in [99-appendices/design-log.md](99-appendices/design-log.md).
