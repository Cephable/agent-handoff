# Cephable hand-off

Lets your coding agent hand work to the Cephable agent on your own computer. Cephable does the work on a local model and sends back only the answer, so private files stay on the computer and your agent spends tokens on a result, not on the material.

Full guide: https://developers.cephable.com/docs/agent-handoff

## Before you install

1. In the Cephable desktop app, open **Extensions > Agent hand-off** and turn it on.
2. Add a connection for your agent and choose what it may ask for.
3. Copy the key. Cephable shows it once.

Install `cephable-handoff` for an agent that runs on the same computer as Cephable. Install `cephable-handoff-cloud` for an agent that runs in the cloud; its connection must be a cloud connection. Install one, not both.

## Claude Code

```
/plugin marketplace add Cephable/agent-handoff
/plugin install cephable-handoff@cephable
```

Claude Code asks for the key when the plugin is enabled and keeps it in your system's secure storage.

## Codex

```
codex plugin marketplace add Cephable/agent-handoff
codex plugin add cephable-handoff@cephable
```

Codex asks for the key when you connect the plugin's server. If your Codex version does not ask, use **Add to a project** in Cephable's setup dialog instead: it adds the connection to the project's `.codex/config.toml`, which reads the key from the `CEPHABLE_HANDOFF_KEY` environment variable.

## GitHub Copilot CLI

```
copilot plugin marketplace add Cephable/agent-handoff
copilot plugin install cephable-handoff@cephable
```

The plugin reads the key from the `CEPHABLE_HANDOFF_KEY` environment variable, so set it before you start `copilot`.

In VS Code, add `Cephable/agent-handoff` under **Chat: Plugins > Marketplaces** and install the plugin from there.

For GitHub's cloud agent, copy `skills/cephable-handoff` into the repository's `.github/skills` folder, and paste the MCP configuration Cephable shows for a cloud connection into the repository's Copilot settings.

## Cursor

Open **Customize > Plugins**, choose **From GitHub Repository**, and enter `Cephable/agent-handoff`. Cursor asks for the key under the plugin's settings.

## Only the skill

The skill on its own, for any agent that reads Agent Skills:

```
gh skill install Cephable/agent-handoff cephable-handoff
npx skills add Cephable/agent-handoff
```

The skill does not add the connection. Use **Add to a project** in Cephable's setup dialog, which writes the connection and the skill into a project folder.

## What is in here

| Path | For |
| --- | --- |
| `skills/cephable-handoff/SKILL.md` | The skill on its own |
| `.claude-plugin/marketplace.json`, `plugins/claude-code` | Claude Code |
| `.agents/plugins/marketplace.json`, `plugins/codex` | Codex |
| `.github/plugin/marketplace.json`, `plugins/copilot` | GitHub Copilot |
| `.cursor-plugin/marketplace.json`, `plugins/cursor` | Cursor |

No file here holds a key.

This folder is generated from the Cephable desktop app's source. Changes made here by hand are overwritten by the next release.
