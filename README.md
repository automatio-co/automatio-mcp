<p align="center"><img src="assets/logo.png" width="96" alt="Automatio logo"></p>

# Automatio MCP server

[Automatio](https://automatio.ai/mcp)'s MCP server gives an AI app web research, Reddit, X and YouTube data, a cloud browser, and a website builder that publishes what it builds.

It is a hosted (remote) server, so there is nothing to install or run:

```
https://automatio.ai/api/v1/mcp
```

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 in your browser. No API key to paste.
- **Official MCP Registry name:** `ai.automatio/tools`

When you connect, you tick what the app may do and pick a daily spending limit. Calls use your Automatio account's credits.

This repository holds the setup files and this guide. The server itself runs at automatio.ai and its code is not here.

## Set it up

### Claude Code

```bash
claude mcp add --transport http automatio https://automatio.ai/api/v1/mcp
```

Then run `/mcp` in a session and sign in. Or install it as a plugin:

```
/plugin marketplace add automatio-co/automatio-mcp
/plugin install automatio@automatio-co
```

### Claude (web and desktop)

Customize > Connectors > **+ Add** > **Add custom connector**, and enter the address above. Steps and the tools Claude gets: [Automatio in Claude](docs/claude.md).

### Gemini CLI

```bash
gemini extensions install https://github.com/automatio-co/automatio-mcp
```

Then run `/mcp auth automatio` to sign in.

### Cursor

Add this to `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project, then restart Cursor:

```json
{
  "mcpServers": {
    "automatio": { "url": "https://automatio.ai/api/v1/mcp" }
  }
}
```

### VS Code (GitHub Copilot)

Run **MCP: Add Server** from the Command Palette, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "automatio": { "type": "http", "url": "https://automatio.ai/api/v1/mcp" }
  }
}
```

### Cline

In a terminal:

```bash
cline mcp add automatio https://automatio.ai/api/v1/mcp --transport http --yes
```

In the editor extension: **MCP Servers** > **Remote Servers**, name `automatio`, the address above, transport **Streamable HTTP**, then **Add Server**. Or add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "automatio": { "type": "streamableHttp", "url": "https://automatio.ai/api/v1/mcp" }
  }
}
```

Then authorize the server in Cline to sign in.

### Codex

Add this to `~/.codex/config.toml`, then run `codex mcp login automatio`:

```toml
[mcp_servers.automatio]
url = "https://automatio.ai/api/v1/mcp"
```

### Agent Foundation (a13n)

In the Service Console, open **Connections → New connection**, choose **Custom Remote MCP**, enter `https://automatio.ai/api/v1/mcp` with **OAuth** authentication, and sign in in your browser.

For Harness UI, save this configuration as `mcp/automatio.yaml`:

```yaml
schema_version: "2"
kind: mcp_server
id: mcp-automatio
name: Automatio
transport:
  url: https://automatio.ai/api/v1/mcp
  oauth:
    registration: dcr
```

See the [Agent Foundation Automatio listing](https://a13n.dev/integrations/#automatio) for Console, `service.toml`, and Harness UI snippets.

### Any other app

Any app that can add a remote MCP server over Streamable HTTP can use the address above. More guides: [automatio.ai/mcp](https://automatio.ai/mcp).

## Tools

What you get depends on what you tick when you connect. Claude (web and desktop) and ChatGPT are offered fewer tools than the apps below, and Claude is not offered the cloud browser.

| Tools | What they do |
|---|---|
| `web_search`, `web_read_url`, `web_screenshot` | Search the web, read a page's text, take a screenshot of a page |
| `reddit_*` | Search Reddit; read posts with comments, subreddits and profiles |
| `youtube_*` | Search YouTube; read a video's details, comments and transcript |
| `twitter_*` | Search X; read posts, replies and profiles |
| `crypto_get_prices`, `crypto_get_market_data` | Cryptocurrency prices and market data |
| `image_analyze`, `video_analyze` | Describe an image or a video you give it |
| `apify_*` | Find and run a ready-made tool for a website |
| `publish_website`, `get_website_job`, `list_website_jobs` | Build a website from a description, publish it, and change it later |
| `browse_web`, `get_browse_job` | Do a task in a cloud browser, signed out and never in your own browser |
| `run_task`, `get_task`, `list_tasks` | Give your Automatio agent a task (only if you tick it) |

## Things to ask

- "Search the web for this week's news about small modular reactors and read the three best pages."
- "Find Reddit threads where people compare standing desks, and list what they complain about."
- "Read the transcript of this YouTube video and give me its main points."
- "Build a one-page website for a neighbourhood book club that meets on Thursdays, and publish it."

## AI models behind some answers

Some tools are answered by another AI model, which Automatio runs through Vercel AI Gateway:

- Images and videos are described by Google's Gemini 3.8 Flash. Images are described by Z.ai's GLM-5.3 Flash in countries where Google does not offer Gemini.
- Websites are planned and written, and cloud browser tasks are done, by Z.ai's GLM-5.3 Flash.

## Links

- [Documentation](https://automatio.ai/api-docs)
- [Privacy policy](https://automatio.ai/privacy) and [terms](https://automatio.ai/terms-of-service)
- Support: support@automatio.ai

The files in this repository are under the [MIT License](LICENSE).
