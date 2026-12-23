# ai-agent-a11y-accessibility-reviewer

Review React and React Native UI code for accessibility (WCAG 2.1/2.2, WAI-ARIA, VoiceOver, TalkBack), fix Critical and Major issues local to the reviewed code, and report the rest. Use after writing or changing UI components, forms, navigation, or interactive elements.

## Install

```bash
/plugin install a11y-accessibility-reviewer --marketplace guillempuche/ai-agent-a11y-accessibility-reviewer
```

In Codex, copy [`codex/agents/a11y-accessibility-reviewer.toml`](codex/agents/a11y-accessibility-reviewer.toml) into `.codex/agents/` (project) or `~/.codex/agents/` (personal); Codex plugins cannot install agents.
In OpenCode, copy [`opencode/agents/a11y-accessibility-reviewer.md`](opencode/agents/a11y-accessibility-reviewer.md) into `.opencode/agents/` (project) or `~/.config/opencode/agents/` (personal); it names no model, so the agent runs on the session's.

## Part of AI Standards

This agent is also available in the [ai-standards](https://github.com/guillempuche/ai-standards) bundle with other skills and agents.

## License

MIT
