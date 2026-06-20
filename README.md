# agent-reach-skill

opencode skill that gives your AI full internet access (web search, Twitter, Reddit, YouTube, GitHub, RSS, and more).

## Install

Add this to your global `~/.config/opencode/opencode.json` (or project `opencode.json`):

```json
{
  "skills": {
    "paths": ["/path/to/agent-reach-skill"]
  }
}
```

Or clone it somewhere and reference the path:

```bash
git clone https://github.com/Elixir-Piloting/agent-reach-skill.git ~/.opencode/skills/agent-reach-skill
```

Make sure Agent Reach itself is installed first:

```bash
pip install https://github.com/Panniantong/agent-reach/archive/main.zip
agent-reach install --env=auto
```
