# BuildSweeper MCP skill

An agent skill that teaches Claude Code, Codex and other agents to clean developer build artifacts and caches on your Mac through [BuildSweeper](https://buildsweeper.com).

With it, an agent can:

- scan a project folder or your global developer caches (Xcode DerivedData, simulators, npm, Gradle, CocoaPods, Homebrew and more)
- show you what it found and how much space it takes
- preview a cleanup, wait for your approval and then clean only what you approved
- check the result afterwards

The skill is a set of instructions. BuildSweeper does the scanning and deleting, with its own safety checks.

## Requirements

- macOS with [BuildSweeper](https://buildsweeper.com) 2.0 or later installed and running
- The MCP server turned on in BuildSweeper: Settings > MCP Server
- An agent that supports MCP over Streamable HTTP and agent skills, running on the same Mac

Scanning and previewing always work. Cleaning needs an active BuildSweeper trial or license.

## Install the skill

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add CoffeeBreakIdeas/buildsweeper-skill
```

Or by hand, by cloning into your agent's skill folder.

Claude Code:

```sh
git clone https://github.com/CoffeeBreakIdeas/buildsweeper-skill ~/.claude/skills/buildsweeper-mcp
```

Codex:

```sh
git clone https://github.com/CoffeeBreakIdeas/buildsweeper-skill ~/.agents/skills/buildsweeper-mcp
```

## Connect the agent to BuildSweeper

The skill does not connect anything by itself. Connect your agent once:

1. In BuildSweeper, open Settings > MCP Server, turn on the server and wait for the status Listening.
2. Put the token in a shell variable. Run the command, click Copy token in BuildSweeper, paste and press Return:

   ```sh
   read -r -s BUILDSWEEPER_MCP_TOKEN; export BUILDSWEEPER_MCP_TOKEN; printf '\n'
   ```

3. Register the server, using the endpoint BuildSweeper shows. The default is `http://127.0.0.1:48321/mcp`.

   Claude Code:

   ```sh
   claude mcp add --transport http --scope user buildsweeper http://127.0.0.1:48321/mcp \
     --header "Authorization: Bearer ${BUILDSWEEPER_MCP_TOKEN}"
   ```

   Codex, in `~/.codex/config.toml` (start `codex` from the same terminal):

   ```toml
   [mcp_servers.buildsweeper]
   url = "http://127.0.0.1:48321/mcp"
   bearer_token_env_var = "BUILDSWEEPER_MCP_TOKEN"
   ```

The token is a password for the local connection, not a license. Never paste it into a chat or commit it.

## Use it

Ask in plain words:

- "Scan this project with BuildSweeper and show me what can be cleaned."
- "How much space do my Xcode caches take?"
- "Clean the npm cache. Show me a preview first."

Before anything is removed, the agent shows a preview and asks for your approval. BuildSweeper then shows a card on your Mac with a countdown and a Cancel button, so you can still stop it.

## What is shared

The agent receives paths, project names, sizes, dates and warnings. It never receives file contents. Your agent may send this to its AI provider.

## Files

- [SKILL.md](SKILL.md): the workflow the agent follows
- [references/setup.md](references/setup.md): connection and access problems
- [references/recovery.md](references/recovery.md): errors, retries and partial results
- [agents/openai.yaml](agents/openai.yaml): display data for Codex

## Version

1.0.0, for the BuildSweeper MCP tool contract 1.0.0. See the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE)
