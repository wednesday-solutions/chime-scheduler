# Installing Chime Scheduler (for AI agents)

Chime Scheduler is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

1. Add a remote MCP server named `chime-scheduler` with:
   - URL: `https://schedule.getchime.co/mcp`
   - Transport: Streamable HTTP
   For Cline, add this to `cline_mcp_settings.json`:
   ```json
   {
     "mcpServers": {
       "chime-scheduler": {
         "type": "streamableHttp",
         "url": "https://schedule.getchime.co/mcp"
       }
     }
   }
   ```
2. The server answers unauthenticated requests with 401 and points to its OAuth metadata. Start the OAuth sign-in when prompted; the user signs in in their browser.
3. Check the connection by calling `get_status`. It returns the connected networks, the user's time zone and local time. To add a network (LinkedIn, X, Instagram, TikTok, Facebook Pages, Threads, YouTube, Pinterest, Google Business Profile, Bluesky, Mastodon, WordPress, Ghost, Hashnode, Dev.to, Slack, Discord, Telegram, Nostr or Lemmy), call `connect_channel` and give the user the link it returns.

Troubleshooting:
- If `get_status` says a network login has expired, give the user the reconnect link it returns.
- On LinkedIn, only personal profiles are supported, not company pages. On Pinterest, only business accounts. On Instagram, only professional accounts. On Facebook, only Pages.
- Every network is free except X (5 cents a post, 75 cents with a link, from prepaid credit).
- Help: https://schedule.getchime.co/help
