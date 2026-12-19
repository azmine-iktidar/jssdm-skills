# JSSDM skills

Two agent skills for writing to the *Joint Services Staff Duties Manual 2022* (JSSDM):

| Skill | Covers |
|---|---|
| `jssdm-basics` | Section 2 rules (incl. Bangla documents), Section 3 correspondence, Section 5 briefs, PowerPoint deck layout rules, Section 8 graphs |
| `jssdm-abbreviations-symbols` | Section 16 abbreviations, Section 17 military map symbols (with an SVG drawing script) |

## Install

**Claude Code (plugin):**

```
/plugin marketplace add azmine-iktidar/jssdm-skills
/plugin install jssdm@jssdm-skills
```

**Claude Code, Codex or any agent that reads a skills folder (manual):**

```bash
git clone https://github.com/azmine-iktidar/jssdm-skills
cp -R jssdm-skills/skills/* ~/.claude/skills/    # or ~/.agents/skills/, ~/.codex/skills/
```

Restart the agent, then call `/jssdm-basics` or `/jssdm-abbreviations-symbols`, or ask it to write something "as per JSSDM".

The symbols script needs Python 3.

Install both skills together: `jssdm-basics` refers to its companion by relative path.

## Licence

MIT (see `LICENSE`) for the code and skill text. The JSSDM 2022 extracts in `reference/` and the page images are from a RESTRICTED manual and are not covered by it.
