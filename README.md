# 🤖 Agent Configuration Repository (Antigravity & Claude Code)

This repository serves as the central configuration hub for your AI agents. It follows the [Anthropic Agent Skills](https://github.com/anthropics/skills) standard for modularity and specialized capabilities.

## 📂 Repository Structure

### 🧠 Rules (`/rules`)
Permanent guidelines that shape the agent's behavior and reasoning.
- **`rules_library.md`**: Includes "Brain Mode", Loop Prevention, and Security protocols.

### ⚡ Workflows (`/workflows`)
Automated sequences of actions via slash commands.
- **`workflows_library.md`**: Includes `/pr-ready`, `/hotfix`, and `/verify-ui`.

### 🛠️ Skills (`/skills`)
Modular packages following the official hierarchy (SKILL.md, references, assets).

#### Available Skills:
- **`adversarial-reviewer`**: Security & Performance auditor.
- **`mermaid-diagram-master`**: Architecture visualization.
- **`seo-optimizer`**: Web SEO & Accessibility standard verification.

## 🚀 Installation & Usage

### For Antigravity
- Rules: Copy `rules/*.md` to `.agent/rules/`.
- Workflows: Copy `workflows/*.md` to `.agent/workflows/`.

### For Claude Code
- Skills: Copy any skill folder (e.g., `skills/adversarial-reviewer`) to your local `.claude/skills/` directory.

---
*Generated using Skill Creator Best Practices*
