# Chime Scheduler: free social media scheduler for ChatGPT, Cursor and any AI app

**Stop paying for a social media scheduler.** For 5 channels, Buffer costs $30 a month, Postiz $29 and Sprout Social $99. Chime Scheduler is $0, with no channel limit, no trial and no card.*

Write a post in ChatGPT, Claude, Cursor or any AI app that supports MCP, and say "Tuesday at 9am". It goes out on time, with your computer off. You see the exact time in your time zone first, so you catch a mistake before anything goes live.

Post to 20 networks: LinkedIn, X, Instagram (professional accounts), TikTok, Facebook Pages, Threads, YouTube, Pinterest (business accounts), Google Business Profile, Bluesky, Mastodon, WordPress, Ghost, Hashnode, Dev.to, Slack, Discord, Telegram, Nostr and Lemmy.

Use it as your LinkedIn scheduler, social media planner, social media manager and content calendar. A free Buffer and Hootsuite alternative for founders, agencies and creators.

*X posts cost 5¢, or 75¢ with a link, from prepaid credit that never expires, because X charges apps for every post. List prices for 1 user, billed monthly, checked 11 Dec 2026.

Website: https://schedule.getchime.co/?utm_source=github_repo&utm_medium=directory&utm_campaign=scheduler_listings

Server URL: `https://schedule.getchime.co/mcp` (Streamable HTTP, OAuth). No install, no API key.

## Chime Scheduler vs other social media schedulers

What 1 user and 5 channels cost each month, billed monthly.

| | Chime Scheduler | Buffer | Postiz | Later | Sprout Social |
|---|---|---|---|---|---|
| Price, 5 channels a month | **$0** | $30 | $29 | $25 | $99 |
| Free plan | Every feature | 3 channels | Trial only | Trial only | Trial only |
| Networks | 20 | 12 | 30 | 8 | 9 |
| Schedule from ChatGPT or Claude | Yes | Yes | Yes | No | ChatGPT only, mostly read-only |
| Posting to X | 5¢ a post | Included | Included | Not supported | Included |

List prices from each vendor's pricing page, checked 11 Dec 2026; other rows checked 20 Nov 2026. Full comparisons: https://schedule.getchime.co/compare

## Every network, every format

| Network | What you can post |
|---|---|
| LinkedIn | Text posts up to 3,000 characters, images with alt text, video, link previews; delete a live post (you are asked first) |
| X (Twitter) | Posts and threads, up to 4 images, a GIF or a video, polls, who can reply; several accounts |
| Instagram | Photos, carousels, Reels and Stories; professional accounts only |
| TikTok | Videos, and photo posts of up to 35 pictures; comments, duets and stitches on or off |
| Facebook Pages | Posts with photos or a video, Reels, Stories and a first comment |
| Threads | Posts and threads, photos and videos, polls, topics, who can reply |
| YouTube | Videos and Shorts, title, public, unlisted or private, publish time |
| Pinterest | Image, carousel and video Pins with a title, link and alt text, on the board and section you pick; business accounts only |
| Google Business Profile | Updates, events and offers with buttons; every verified location is its own channel |
| Bluesky | Posts and threads, images with alt text, video, link cards, reply and quote controls |
| Mastodon | Posts and threads, content warnings, polls, visibility, edit a live post |
| WordPress | Blog posts with title, excerpt, images, categories and tags, publish at a set time or as a draft |
| Ghost | Posts with tags and a feature image, on your blog, as a newsletter, or both |
| Hashnode | Articles with cover image and tags (Pro blogs) |
| Dev.to | Markdown articles with tags and a series, canonical links for cross-posts |
| Slack and Discord | Messages to channels at a set time, images, Discord polls |
| Telegram | Messages, albums of photos and videos, polls, silent posts |
| Nostr and Lemmy | Nostr notes and threads; Lemmy text, link and image posts to any community |

Free on every network except X. Connect several accounts on most networks and send one post to all of them in a single message.

## What you can do

- Schedule, post now, save drafts, reschedule, edit or cancel, all from the chat
- One post to several networks and several accounts at once
- Threads on X, Bluesky, Mastodon and Nostr; polls on X, Mastodon, Telegram and Discord
- Images, video and YouTube Shorts, through a free upload page
- Google Business Profile updates, events and offers
- A free web app, Your posts, with a content calendar, post previews and per-post stats (views, likes, comments, where the network shares them)

## Built for B2B teams, agencies and personal brands

- **Founders and consultants** keep a steady LinkedIn presence and grow a personal brand without another tool to learn.
- **Social media agencies** connect several accounts per network and schedule client posts from one chat.
- **B2B content marketing teams** turn one idea into a LinkedIn post, an X thread, a Dev.to or Hashnode article and a Slack announcement in a single request.
- **Creators** plan a content calendar a week at a time and see per-post stats in one place.

## Try saying

- "Schedule this for Tuesday at 9am on LinkedIn and X"
- "Plan my posts for next week: one a day at 8:30"
- "Turn this into a thread on X and Bluesky"
- "Post this video to TikTok and Instagram on Friday at 6pm"
- "Pin this photo to my Recipes board on Friday"
- "Upload a video and post it to YouTube as a Short on Friday"
- "What do I have scheduled this week?"
- "Move my Monday post to Wednesday afternoon"
- "How many views did Sunday's video get?"

## Connect

Chime Scheduler is a hosted remote MCP server. The first time you post to a network, your AI gives you a link to sign in to it. Posts only go to your own profiles and channels.

### ChatGPT
Open [Chime Scheduler in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad9732099fc8191bdcc2e78f639a707) and add it.

### Claude (Claude.ai, Claude Desktop)
Open [Chime Scheduler in the Claude directory](https://claude.ai/directory/chime-scheduler) and add it.

Or add it by hand: Settings → Connectors → **Add custom connector**. Name it Chime Scheduler, paste
`https://schedule.getchime.co/mcp`, click **Add**, then **Connect**.

### Claude Code
```bash
claude mcp add --transport http chime-scheduler https://schedule.getchime.co/mcp
```
Then run `/mcp` to sign in.

### Hermes Agent
Install from the [Hermes marketplace](https://hermes-agent.nousresearch.com/marketplace/chime-scheduler), or add this to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  chime:
    url: "https://schedule.getchime.co/mcp"
    auth: oauth
```

Then run `hermes mcp login chime`.

### Cursor
Add to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "chime-scheduler": { "url": "https://schedule.getchime.co/mcp" }
  }
}
```

### VS Code and GitHub Copilot
Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "chime-scheduler": { "type": "http", "url": "https://schedule.getchime.co/mcp" }
  }
}
```

### Kiro
[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=chime-scheduler&config=%7B%22url%22%3A%22https%3A%2F%2Fschedule.getchime.co%2Fmcp%22%7D)

Or add to `~/.kiro/settings/mcp.json`:
```json
{
  "mcpServers": {
    "chime-scheduler": { "url": "https://schedule.getchime.co/mcp" }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/wednesday-solutions/chime-scheduler
```

### Cline
Ask Cline to set up the server from this repo; it follows [llms-install.md](llms-install.md).

### Any other MCP app
Use the server URL `https://schedule.getchime.co/mcp` with the Streamable HTTP transport. The app discovers the OAuth settings from the server and opens the sign-in. Chime Scheduler also works in Grok, Mistral Le Chat, OpenAI Codex, Zed, goose, Meta Muse and Off Grid AI.

## Tools

| Tool | Read or write | What it does |
|---|---|---|
| `get_status` | Read | Connected networks and accounts, login expiry, your time zone and local time, scheduled posts, drafts and anything that needs attention |
| `connect_channel` | Write | Gives you the sign-in link for a network you want to connect |
| `schedule_post` | Write | Schedules a post on one or more networks for a time on your clock, or saves a draft |
| `post_now` | Write | Publishes right away and returns the live link, or posts a held post now |
| `list_posts` | Read | Lists posts with status, network, local time and the start of the text |
| `edit_post` | Write | Changes the text, time or media of a post that has not gone out, or a live post where the network allows edits |
| `cancel_post` | Write | Cancels a scheduled or held post or deletes a draft; deletes a live post only after you confirm |
| `get_upload_link` | Write | A private upload link for images and video |
| `list_uploads` | Read | Lists recent uploads so you can confirm them |
| `set_time_zone` | Write | Sets the time zone your times are read in |

## Frequently asked questions

**What is the best free social media scheduler?**
Chime Scheduler. It posts to 20 networks from ChatGPT, Claude and any AI that supports MCP, with no channel limit and no trial clock. Only X costs money, because X charges apps for every post.

**Is Chime Scheduler really free?**
Yes. Every network except X is free forever, with no channel limit and no monthly post cap.

**Why does X cost money?**
X charges apps for every post, so X posts cost 5¢, or 75¢ with a link, from prepaid credit that never expires. Failed posts are refunded.

**Is there a free social media scheduler for ChatGPT and Claude?**
Yes. Chime Scheduler works in both, and in any other AI app that supports MCP.

**Which networks does it post to?**
LinkedIn, X, Instagram, TikTok, Facebook Pages, Threads, YouTube, Pinterest, Google Business Profile, Bluesky, Mastodon, WordPress, Ghost, Hashnode, Dev.to, Slack, Discord, Telegram, Nostr and Lemmy. Pinterest works with business accounts, and Instagram with professional accounts.

**Is there a free TikTok scheduler for ChatGPT and Claude?**
Yes. Chime AI Scheduler schedules TikTok videos and photo posts from ChatGPT, Claude or any AI app that supports MCP, at no charge.

**Do I need a paid ChatGPT or Claude plan?**
No. It works on any plan that can use the ChatGPT Plugins or Claude Connectors directory.

**Will it ever charge for posting?**
No. Posting stays free. Paid extras such as stats history may come later.

**Is it a Buffer or Hootsuite alternative?**
Yes. It does the scheduling those tools do, from your AI chat, for $0 instead of $25 to $99 a month for 5 channels.

**Is it good for agencies and B2B teams?**
Yes. Connect several accounts per network, schedule client posts from one chat, and see every post on a shared calendar with per-post stats.

**What does it see?**
Only the posts you ask it to publish. It never reads your chats, feeds or messages.

## Privacy

Chime Scheduler only sees what you ask your AI to post. The post text, its time and any files you upload go to Chime Scheduler's server, which publishes them to the networks you chose at that time. It keeps your sign-ins to those networks so it can post for you, and never reads your chats, feeds or messages. If a post can't go out (for example an expired login), it is held and never posted late without you choosing to. Remove a network at any time, or ask for all your data to be deleted.

## Why it is free

Most software is priced for venture returns, not for you: prices rise every year, features get split across tiers, and you pay per seat and per channel. Chime Scheduler is built by [Wednesday](https://www.wednesday.is), a product studio that does not raise money to pour into ads. We make good software, price it fairly, and grow by word of mouth.

## Links

- Website: https://schedule.getchime.co/?utm_source=github_repo&utm_medium=directory&utm_campaign=scheduler_listings
- Pricing: https://schedule.getchime.co/pricing
- Compare: https://schedule.getchime.co/compare
- Help: https://schedule.getchime.co/help
- Privacy: https://schedule.getchime.co/privacy
- Terms: https://schedule.getchime.co/terms
- Support: support@getchime.co

This repository holds documentation and client packages. The server is hosted by Wednesday Solutions; there is nothing to build or run. Chime Scheduler is not affiliated with LinkedIn, X or any other network.
