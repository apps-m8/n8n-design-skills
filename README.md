# n8n Design Skills

A Codex plugin for building, editing, and reviewing n8n workflows. The skill covers native nodes, data mapping, execution history, and readable canvas layouts.

## Install in Codex

```sh
codex plugin marketplace add apps-m8/n8n-design-skills
codex plugin add n8n-design-skills@n8n-design-skills
```

Start a new Codex session and ask it to build or review an n8n workflow. Codex can select the skill automatically, or you can invoke `$n8n-workflows`.

## Use your n8n MCP

Connect your own n8n MCP server in Codex. Include `n8n` in its configured server name, such as `n8n` or `work-n8n`, so the hook can match its tools.

Codex calls the `PreToolUse` hook before matching MCP tool calls. The hook adds a short reminder to use the skill and verify the target instance. It makes no network requests and leaves the tool arguments alone. It runs on tool use, since Codex exposes no MCP connection event. Review and trust the hook in Codex to enable it. The skill is available independently of the hook.

- [Codex plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [Codex hooks and trust](https://learn.chatgpt.com/docs/hooks)
