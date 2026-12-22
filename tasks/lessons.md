# Packaging lessons

- Run the upstream link checker with the plugin root as cwd; its input paths are cwd-relative.
- Copy shared templates as well as references: FME workflows depend on templates/operation-summary.md.

- Follow official navigation links when adding documentation URLs; the Antigravity CLI installer page is /docs/cli/install/.

- Keep PDF-derived instructions, public documentation, and observed runtime results separate. Do not infer installed-plugin replacement behavior from an install command or carry personal-repository URLs into an organization clone.

- A sync pulls every upstream change since the pinned commit, not only the feature you want (FinOps also brought chaos-code-risk-scan, Rego v1 and more). Check `git -C <harness-skills> log <pinned>..origin/main`, re-check the 24000-byte SKILL.md limit, and regenerate SKILLS.md from the pinned commit's AGENTS.md catalog block.

