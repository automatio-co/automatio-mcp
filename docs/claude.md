# Automatio in Claude

How to connect Automatio to Claude on the web (claude.ai) and in Claude Desktop, and what Claude can do with it.

Using Claude Code? It is set up differently and is offered more tools: see the [README](../README.md#claude-code).

## Connect

1. In Claude, open **Customize > Connectors**, press **+ Add**, then **Add custom connector**.
2. Enter the name `Automatio` and the address `https://automatio.ai/api/v1/mcp`, and choose to sign in.
3. Sign in to your Automatio account, or create one.
4. Tick what Claude may do:
   - **Research and data:** search and read the web, take screenshots, cryptocurrency prices, describe an image or a video.
   - **Build and publish websites.**
5. Pick a daily limit (5,000, 20,000 or 100,000 credits) and press **Allow**.
6. In a chat, press **+**, open **Connectors** and switch Automatio on.

On Claude's Team and Enterprise plans, an owner adds the connector under **Organization settings > Connectors**, and each member presses **Connect**.

## Tools

| Tool | What it does |
|---|---|
| `web_search` | Search the web |
| `web_read_url` | Read a web page's text |
| `web_screenshot` | Take a screenshot of a web page |
| `crypto_get_prices` | Current cryptocurrency prices |
| `crypto_get_market_data` | Cryptocurrency market data |
| `image_analyze` | Describe an image you give it |
| `video_analyze` | Describe a short video you give it |
| `publish_website` | Build a website from a description and publish it, or change one it built |
| `get_website_job` | Check on a website that is being built |
| `list_website_jobs` | List the websites built through this connection |

## What it can and cannot do

- It reads public web pages. It does not sign in to websites, click or type on them.
- It publishes websites at their own address on automatio.site, and changes only the websites it built.
- It does not see your Automatio chats, files or saved keys.
- It has no tool that generates images, video or audio, and none that moves money or cryptocurrency.

## Which AI model writes an answer

Claude writes the answers in your chat. Some tools pass your request to another AI model, which Automatio runs through Vercel AI Gateway:

- `image_analyze` and `video_analyze`: Google's Gemini 3.8 Flash. Images are described by Z.ai's GLM-5.3 Flash in countries where Google does not offer Gemini.
- `publish_website`: Z.ai's GLM-5.3 Flash plans and writes the website.

## Try it

- "Search the web for the latest news about NASA's Artemis program and summarise it in three points."
- "Read https://www.nasa.gov/humans-in-space/artemis/ and tell me what Artemis III will do."
- "Build and publish a one-page website for my bakery with a menu of three items."

## Cost

Calls use your Automatio account's credits, up to the daily limit you picked.

## Disconnect

Remove the connector in Claude, or press **Revoke key** on it in Automatio, under **Integrations > API Keys > Automatio API**.

## Help

support@automatio.ai · [Privacy policy](https://automatio.ai/privacy) · [Terms](https://automatio.ai/terms-of-service)
