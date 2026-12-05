# Skill mechanics

The skill-specific branch of [writing-for-agents](SKILL.md): metadata, invocation policy, and composition. The writing principles remain in that skill.

## Invocation

Keep required `name` and `description` fields in `SKILL.md` for every skill. Optional UI metadata and invocation policy belong in `agents/openai.yaml`.

- Normal discovery: write a concise, model-facing description of the actual capability and its trigger conditions. Automatic selection is allowed by default.
- Explicit-only entry: preserve an existing `policy.allow_implicit_invocation: false` setting. Codex can still use an explicit `$skill-name` mention; this policy is not a security or authorization boundary. Do not claim that descriptions disappear from every client or that another agent can never read the file.

Preserve existing invocation policy unless the user requests a change. For a new skill, keep normal automatic selection unless the user asks for explicit-only invocation; ask only if the distinction is genuinely unclear and material.

Use current [official OpenAI skill documentation](https://learn.chatgpt.com/docs/build-skills) for Codex-specific behavior. Do not transplant another host's `disable-model-invocation`, tool names, or routing assumptions as universal mechanics.

## Composition and splitting

Split a skill when a distinct workflow or shared reference needs independent reach, not just to make more files. A composition entry must name its dependencies and provide paths or a host-supported way to load them; a `Skill` tool is not assumed. Check availability and report missing dependencies rather than silently skipping them.

Plain reference files are often enough for shared details. If sibling skills are required, document the complete install set; composing instructions does not install dependencies, launch agents, or expand permission for edits or external actions.
