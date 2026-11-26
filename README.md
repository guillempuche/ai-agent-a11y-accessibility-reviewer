# ai-agent-a11y-accessibility-reviewer

Review React and React Native UI code for accessibility (WCAG 2.1/2.2, WAI-ARIA, VoiceOver, TalkBack), fix Critical and Major issues local to the reviewed code, and report the rest. Use after writing or changing UI components, forms, navigation, or interactive elements.

## Install

```bash
# Add marketplace (uses repo slug)
/plugin marketplace add guillempuche/ai-agent-a11y-accessibility-reviewer

# Install plugin (plugin name is topic-only)
/plugin install a11y-accessibility-reviewer@guillempuche-ai-agent-a11y-accessibility-reviewer
```

In Codex, copy [`codex/agents/a11y-accessibility-reviewer.toml`](codex/agents/a11y-accessibility-reviewer.toml) into `.codex/agents/` (project) or `~/.codex/agents/` (personal); Codex plugins cannot install agents.

## Part of AI Standards

This agent is also available in the [ai-standards](https://github.com/guillempuche/ai-standards) bundle with other skills and agents.

## License

MIT
