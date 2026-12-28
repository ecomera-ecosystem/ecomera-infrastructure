# AI-assisted development

`AGENTS.md` is the shared repository guide for Codex and other coding agents. Focused Skills live at `.agents/skills/<skill-name>/SKILL.md`; their YAML `name` and `description` help Codex match workflows to tasks. Contributors may invoke a Skill explicitly when supported by their Codex interface.

Create Skills only for recurring Compose/Vault/observability work, keep them self-contained, and avoid duplicating repository-wide rules. Validate frontmatter with the Agent Skills validator when available. Keep guidance aligned with actual Compose, Vault, SQL, and documentation files; distinguish declared containers from running infrastructure.

Give Codex the desired local behavior and constraints. Review configuration, secret handling, persistent data effects, and actual validation output. Do not ask it to start or reset services unless that is part of the task. Commit, push, merge, and deploy only with explicit authorization.
