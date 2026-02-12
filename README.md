# 🤖 Agent Configuration Repository (Antigravity & Claude Code)

This repository serves as the central configuration hub for your AI agents. It is structured to be modular and compatible with both **Antigravity** (Google/Deepmind) and **Claude Code** (Anthropic).

## 📂 Repository Structure

### 🧠 Rules (`/rules`)
Permanent guidelines that shape the agent's behavior, reasoning, and coding style.
- **`rules_library.md`**: Core rules including "Brain Mode" (Chain of Thought), Loop Prevention, and Security protocols.

### ⚡ Workflows (`/workflows`)
Automated sequences of actions triggered by slash commands (e.g., `/pr-ready`, `/hotfix`).
- **`workflows_library.md`**: Definitions for release preparation, hotfix management, and UI verification.

### 🛠️ Skills (`/skills`)
Specialized capabilities that extend the agent's toolset. Structured following the [Anthropic Agent Skills](https://github.com/anthropics/skills) standard.

#### Available Skills:
- **`adversarial-reviewer`**: An internal auditing persona that finds flaws in code before submission.
- **`mermaid-diagram-master`**: Automatically generates architectural diagrams from code.
- **`seo-optimizer`**: Ensures frontend code meets SEO and accessibility standards.

## 🚀 Usage

### For Antigravity
1. Copy contents of `rules/` to your local `.agent/rules/`.
2. Copy contents of `workflows/` to your local `.agent/workflows/`.

### For Claude Code
1. Skills are located in `skills/`.
2. To install a skill, copy its folder (e.g., `skills/adversarial-reviewer`) to your local `.claude/skills/` directory.

## 🤝 Contributing
Feel free to add new skills or refine existing workflows.
