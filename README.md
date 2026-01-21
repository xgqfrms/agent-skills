# agent-skills

> AI Agent Skills

https://github.com/xgqfrms/agent-skills


## Folder Structure

```md
# inside the `/skills` folder
agent-skill/
├── SKILL.md          # Required: `instructions` + `metadata`
├── scripts/          # Optional: `executable code`
├── references/       # Optional: `documentation`
└── assets/           # Optional: `templates`, `resources`
```


## file format

> YAML + Markdown

```md
---
name: 
description: 
---

## markdown task (instructions + metadata)


```



## vscode-copilot-agent-skills


```md
---
name: VSCode Copilot Agent Skills
description: VSCode Copilot for Coding
---

# Task

## step 1

## step 2

## step 3

<!-- ... comments -->

```

## claude-agent-skills


```md
---
name: your-skill-name
description: Brief description of what this Skill does and when to use it
---


# Your Skill Name

## Instructions
[Clear, step-by-step guidance for Claude to follow]

## Examples
[Concrete examples of using this Skill]

```


![image](https://img2024.cnblogs.com/blog/740516/202601/740516-20260121164106526-141881416.png)


https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview



## gemini-cli-agent-skills

```sh
.gemini/
└── skills/
    └── agent-skill-name/
        └── SKILL.md

```

https://geminicli.com/docs/cli/skills/


## codex-agent-skills


> openai


```sh
.codex/
└── skills/
    └── agent-skill-name/
        └── SKILL.md

```


https://developers.openai.com/codex/skills


## cursor-agent-skills


```sh
.cursor/
└── skills/
    └── agent-skill-name/
        └── SKILL.md

```

```md
.cursor/
└── skills/
    └── deploy-app/
        ├── SKILL.md
        ├── scripts/
        │   ├── deploy.sh
        │   └── validate.py
        ├── references/
        │   └── REFERENCE.md
        └── assets/
            └── config-template.json
```

https://cursor.com/docs/context/skills



## opencode-agent-skills

```sh
.opencode/
└── skills/
    └── agent-skill-name/
        └── SKILL.md

```

https://opencode.ai/docs/skills/

https://github.com/anomalyco/opencode




## refs

https://agentskills.io/


