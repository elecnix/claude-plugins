# Claude Code plugins from elecnix

Add this marketplace once to install any Claude Code plugin published under github.com/elecnix by name.

## Add the marketplace

From a shell:

```sh
claude plugin marketplace add elecnix/claude-plugins
```

Or inside a Claude Code session:

```
/plugin marketplace add elecnix/claude-plugins
```

Adding the marketplace by its HTTPS URL skips the SSH probe, which matters on a machine with no GitHub SSH key:

```sh
claude plugin marketplace add https://github.com/elecnix/claude-plugins.git
```

## Install a plugin

```sh
claude plugin install gh-monitor@elecnix-plugins
```

## Plugins

| Plugin | Source | Description |
| --- | --- | --- |
| `gh-monitor` | [elecnix/claude-gh-monitor](https://github.com/elecnix/claude-gh-monitor) | Watches GitHub pull requests through the `gh monitor` CLI and sends each event to the session as it happens. |
| `agent-identity` | [elecnix/claude-agent-identity](https://github.com/elecnix/claude-agent-identity) | Assigns each session an agent handle such as cc-swift-koala-42. |
| `skills-lock-autoinstall` | [elecnix/skills-lock-autoinstall](https://github.com/elecnix/skills-lock-autoinstall) | Installs agent skills from a `skills-lock.json` lock file when a session starts. |
| `your-attention` | [elecnix/your-attention](https://github.com/elecnix/your-attention) | Gives a session an inbox where its questions arrive as cards, and sends your answers back to it. |
| `bellwether` | [elecnix/bellwether](https://github.com/elecnix/bellwether) | Starts child coding agents in herdr tabs, and starts a new turn in the parent when a child reports, goes idle, blocks, stalls or exits. |
| `claude-load-aware` | [elecnix/claude-load-aware](https://github.com/elecnix/claude-load-aware) | Adds machine load, memory use, swap use and disk I/O pressure to the current turn when any of them changes band. |

Each entry pins a tag, so a push to a plugin's repository changes nothing until a commit here moves the pin. `bellwether` and `claude-load-aware` are the exceptions: neither has a tag yet, so their entries follow `main` until their next release.

## Install without a GitHub SSH key

Every plugin entry names its repository as an `https://` URL, so Claude Code clones it with `git` over HTTPS. A machine with no SSH key for github.com installs and updates these plugins with no extra setup.

Claude Code documents this form as the [`url` plugin source](https://code.claude.com/docs/en/plugins/marketplace-reference#plugin-sources), whose `url` field takes a full git URL and whose `ref` field pins a branch or tag. The `github` source type instead clones over SSH, and a plugin update never falls back to HTTPS, so a `github` entry fails on that machine with `fatal: Could not read from remote repository`. That failure is why the entries no longer use it.

`claude plugin marketplace add` and `claude plugin marketplace update` still fall back to HTTPS by themselves, printing `SSH not configured, cloning via HTTPS`. Adding the marketplace by its HTTPS URL avoids the probe altogether.

`gh-monitor` is a channel plugin, so Claude Code loads it only when you pass the development channel flag at launch:

```sh
claude --dangerously-load-development-channels plugin:gh-monitor@elecnix-plugins
```

`your-attention` is a channel plugin too:

```sh
claude --dangerously-load-development-channels plugin:your-attention@elecnix-plugins
```

`bellwether` is a channel plugin too:

```sh
claude --dangerously-load-development-channels plugin:bellwether@elecnix-plugins
```
