# Founden MCP Server & Agent Skills Installation Guide (For AI Coding Agents)

This file tells Cline, Roo Code, Claude Code, Cursor, Windsurf, Codex, and Gemini CLI how to connect Founden with zero API key.

For a local website project, the standalone file is [skills/build-website/SKILL.md](skills/build-website/SKILL.md). Put it at `.claude/skills/build-website/SKILL.md` in the project to run `/build-website` in Claude Code. The plugin below provides `/founden:build-website`. A standalone project needs no MCP connection.

## Option 1: Keyless Remote MCP Server (Recommended, No API Key)

Add the following Streamable HTTP MCP server configuration to the user's MCP settings file:

```json
{
  "mcpServers": {
    "founden": {
      "type": "http",
      "url": "https://founden.ai/v1/founden/mcp"
    }
  }
}
```

Or in Claude Code CLI:

```bash
claude mcp add --transport http founden https://founden.ai/v1/founden/mcp
```

No environment variables or API keys are required. Once added, verify the `sketch_company` tool is available.

## Option 2: Install Agent Skills Pack

- **Claude Code:**
  ```bash
  /plugin marketplace add founden-bot/founden-claude-plugin
  /plugin install founden@founden
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/founden-bot/founden-claude-plugin
  ```
- **Cursor, Codex, Windsurf, OpenCode (via skills.sh):**
  ```bash
  npx skills add founden-bot/founden-claude-plugin
  ```

## Option 3: Founden Desktop for Mac (Homebrew)

```bash
brew tap founden-bot/tap && brew install --cask founden
```
