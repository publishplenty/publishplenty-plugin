# PublishPlenty for Claude and Grok

Connects Claude (Claude.ai, Claude Desktop, Claude Code, Cowork) and Grok Build to
[PublishPlenty](https://publishplenty.com) through its remote MCP server.

Write, design, schedule and publish social posts and blog articles by chat: posts in your brand voice, graphics in your brand colors, a content calendar, and publishing to LinkedIn, Facebook, Instagram, X, TikTok and your blog when you approve.

## What the tools can do

The tools read and change your PublishPlenty account. They can save, edit and
delete posts and blog drafts, design and render post graphics, publish posts
and blog articles to your connected LinkedIn, Facebook, Instagram, X, TikTok
and blog accounts, schedule and reschedule them, update your brand voice and
brand kit, update your company settings, leave a company and transfer company
ownership to another member. Claude asks for your approval before anything is
published or scheduled.

## Install

**Claude Code**

```
/plugin marketplace add Parallel-AI-Labs/publishplenty-plugin
/plugin install publishplenty@publishplenty-plugin
```

**Gemini CLI**

```
gemini extensions install https://github.com/Parallel-AI-Labs/publishplenty-plugin
```

**Claude.ai / Desktop / Grok (grok.com):** add a custom connector with this URL:

```
https://app.publishplenty.com/api/v0/mcp/tools
```

You sign in with your PublishPlenty account the first time a tool is used.

## Network endpoints and credentials

- MCP server: `https://app.publishplenty.com/api/v0/mcp/tools` (streamable HTTP).
- Sign-in: OAuth 2.0 with PKCE against `https://app.publishplenty.com`. The plugin stores no
  credentials and asks for no API keys.

## Contents

- `.mcp.json`: the remote MCP server.
- `skills/publishplenty/SKILL.md`: how to use the tools safely.

## Support

- Website: https://publishplenty.com
- Privacy: https://publishplenty.com/privacy
- Terms: https://publishplenty.com/terms

## License

MIT
