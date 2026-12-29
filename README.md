# Personal Agent Skills

## Available skills

| Skill | Description |
| --- | --- |
| [`/explain`](./skills/explain/README.md) | Explains a topic, passage, or the previous assistant reply in plain language. |
| [`/gmail-inbox-labeling`](./skills/gmail-inbox-labeling/README.md) | Labels Gmail inbox threads by sender rules from your personal config, after your approval. |
| [`/gmail-inbox-archiving`](./skills/gmail-inbox-archiving/README.md) | Archives or trashes labeled Gmail inbox threads by sender rules from your personal config, after your approval. |
| [`/order-emails-to-todoist`](./skills/order-emails-to-todoist/README.md) | Finds new online orders in recent Gmail and creates one Todoist task per order with the expected delivery date, after your approval. |
| [`/gtd-weekly-review`](./skills/gtd-weekly-review/README.md) | Guides a GTD weekly review in Todoist, from inboxes to a plan for the week, and applies changes after your approval. |

## Install a skill

Use the [Skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20 or later). No marketplace registration is required.

```bash
# List skills from GitHub without installing
npx skills add klingac/skills --list

# Install /explain for your user account; choose the target agent when prompted
npx skills add klingac/skills --skill explain -g

# Install for Claude Code explicitly
npx skills add klingac/skills --skill explain -g -a claude-code
```

Omit `-g` to install into the current project instead. For other agent IDs, see the [supported agents list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). Private repositories require Git authentication and access to the repository.

GitHub commands use the version published to GitHub. To try unpublished changes, run `npx skills add . --list` or `npx skills add . --skill explain -g` from the root of your local clone.

For manual installation, copy or link the entire skill folder into your agent's personal skills directory. For example, use `~/.copilot/skills/` for VS Code Copilot or `~/.claude/skills/` for Claude Code. Agent Skills standardizes the file format, but slash commands and optional metadata can behave differently across agents.

## Install from the plugin marketplace

The [`klingac-skills` marketplace](./.claude-plugin/marketplace.json) offers one plugin, [`personal-skills`](./.claude-plugin/plugin.json), which bundles the skills in this repository. Use the Skills CLI above if you only want to install individual skills. The GitHub examples below require the marketplace files to be committed and pushed.

### Claude Code

In a Claude Code session, run:

```text
/plugin marketplace add klingac/skills
/plugin install personal-skills@klingac-skills
```

Use `/personal-skills:explain` to invoke the bundled skill.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add klingac/skills
copilot plugin install personal-skills@klingac-skills
```

To test the marketplace before publishing, run the same commands from the root of your local clone with `.` instead of `klingac/skills`.

### VS Code Copilot

Run **Chat: Open Customizations**, then use **Browse > Configure Marketplaces > Add Marketplace**. Enter `klingac/skills`, select **personal-skills**, and choose **Install**. See [Agent plugins in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-plugins) if these controls aren't available.

## Use as a Cursor plugin

The [Cursor plugin manifest](./.cursor-plugin/plugin.json) bundles the same `skills/` directory. You can load it locally without publishing the repository or registering the Claude/Copilot marketplace.

1. Create `~/.cursor/plugins/local/personal-skills/` and copy the `.cursor-plugin/` and `skills/` directories into it.
2. In Cursor, run **Developer: Reload Window**, then check **Customize > Skills** for `explain`. If the plugin does not appear, check whether local plugin imports are allowed.

For the Cursor CLI, run `cursor-agent --plugin-dir .` from the repository root to load the plugin for that session.

## Repository structure

Store each skill in its own folder under [`skills/`](./skills/):

```text
skills/
`-- explain/
    |-- README.md
    `-- SKILL.md
```

## Add a skill

1. Create a folder with a lowercase, hyphen-separated name, such as `my-skill`.
2. Copy the [template](./templates/SKILL.md) into that folder as `SKILL.md`.
3. Set `name` to match the folder, write a `description` that says when to use the skill, and replace the sample instructions.
4. Add a `README.md` with usage examples and link it from the available skills table above.

If a skill needs supporting files, keep them in its folder under `references/`, `scripts/`, or `assets/` and link to them from `SKILL.md` using relative paths. Add these folders only when needed.

The `personal-skills` plugin discovers skills from `skills/`; no marketplace entry is needed for each new skill.