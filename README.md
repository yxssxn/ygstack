# ygstack

Three skills we use every day when we delegate work to AI agents.

Most of our unsuccessful agent runs were caused by the brief. When a path in the brief was wrong, the agent selected another path without verification and continued. When a check failed and nobody corrected it, it would often weaken the check so that it would succeed. We wrote these skills to prevent that.

They work in any system that loads skills from a folder.

We mostly run them in [Hermes Agent](https://github.com/NousResearch/hermes-agent) with [Claude](https://github.com/anthropics) models.

## Skills

**[ambitious-prompting](skills/ambitious-prompting/SKILL.md)**\
States the intended outcome of the task in the brief and the methods an expert would use for the task.

**[unattended-agent-briefs](skills/unattended-agent-briefs/SKILL.md)**\
Briefs for agents that run without human supervision. Each brief includes numbered facts, a stop rule and a report you can check.

**[catch-up](skills/catch-up/SKILL.md)**\
Reports what happened while you were away and what remains for you to do.\
Say: "catch up", "catch me up" or "where are we".

## Install

Each skill is a folder with a `SKILL.md` in the [Agent Skills](https://agentskills.io) format.

### Any agent

The [skills CLI](https://github.com/vercel-labs/skills) installs into Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Hermes Agent and others. It prompts you to select skills and agents. Add `-g` to install for every project.

```sh
npx skills add yxssxn/ygstack
```

### Hermes Agent

Clone the repo and configure Hermes to use its `skills` folder in `config.yaml` (the main one or your profile's):

```yaml
skills:
  external_dirs:
    - /path/to/ygstack/skills
```

### Claude Code

```sh
git clone https://github.com/yxssxn/ygstack.git
mkdir -p ~/.claude/skills
cp -R ygstack/skills/* ~/.claude/skills/
```

### Everything else

Copy the folders in `skills/` into `~/.agents/skills/`. Codex, Cursor, Gemini CLI, OpenCode and GitHub Copilot all read skills from that folder, and the skills CLI installs there for them.

Symlink instead of copying if you want `git pull` to update them.

## Customise them

These are templates, so fork them and change whatever does not match your workflow.

Keep personal settings, like which models you use or your own rules, in your agent's own instructions (`CLAUDE.md`, `AGENTS.md` or your Hermes profile). Then a `git pull` won't overwrite them.

## Credits

Each `SKILL.md` lists its sources.

- `catch-up` adapts `ketchup` from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([@poteto](https://x.com/poteto)) and `catch-up` from [tstack](https://github.com/t3dotgg/tstack) by Theo Browne ([@theo](https://x.com/theo)).
- `ambitious-prompting` is based on [an article](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) by Felix Rieseberg ([@felixrieseberg](https://x.com/felixrieseberg)), which we found through Sar Haribhakti ([@sarthakgh](https://x.com/sarthakgh)).
- `ambitious-prompting` is also based on [a post](https://x.com/karpathy/status/2105819303471976479) by Andrej Karpathy ([@karpathy](https://x.com/karpathy)) and on pstack `reframe`.
- `unattended-agent-briefs` uses the decision log from pstack `show-me-your-work`.

pstack and tstack are MIT licensed. Their copyright notices are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Related skills

[one-three-one-rule](https://github.com/NousResearch/hermes-agent/tree/main/optional-skills/communication/one-three-one-rule) by Willard Moore, an optional Hermes Agent skill for decision briefs.

## Licence

MIT. See [LICENSE](LICENSE).
