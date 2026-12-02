# Chime Scheduler for Hermes Agent

![Chime Scheduler](assets/catalog.png)

Free social media scheduler for Hermes. Write a post with the agent, say when it should go out in
your own words ("Tuesday at 9am", "tomorrow morning"), and Chime Scheduler publishes it to LinkedIn,
X, YouTube, Bluesky, Mastodon, Google Business Profile, WordPress, Hashnode, Dev.to, Telegram, Slack,
Discord, Nostr or Lemmy at that time. The exact time in your time zone is echoed back so you can
catch a mistake before anything goes live.

Free forever on every network except X (5 cents a post, because X charges apps per post). No API
key, no channel limit. The first time you post to a network, the agent gives you a link to sign in.

This package connects Hermes to Chime Scheduler's hosted MCP server at
`https://schedule.getchime.co/mcp` (Streamable HTTP, OAuth) and adds one skill,
`chime-scheduler:chime-scheduler`, that tells the agent how to schedule safely.

## Install

```bash
hermes plugins install chime-scheduler
hermes plugins enable chime-scheduler
```

## Sign in (once)

Agent Plugins v1 packages cannot ask Hermes for OAuth, so the sign-in uses a normal Hermes server
entry with the same name. Add this to your profile's `config.yaml` (replace any existing
`chime-scheduler` entry as a whole):

```yaml
mcp_servers:
  chime-scheduler:
    url: "https://schedule.getchime.co/mcp"
    auth: oauth
    trust: untrusted
```

Then run:

```bash
hermes mcp login chime-scheduler
```

Your browser opens Chime Scheduler's sign-in page, which shows that Hermes Agent is asking for
access. Sign in and approve. Hermes stores and refreshes the sign-in itself;
this package never sees it. Check it with `hermes mcp test chime-scheduler`, then start a new
session.

A `config.yaml` entry with the same name replaces the package's own server entry, including its
`trust: untrusted` setting, so keep `trust: untrusted` in the entry above. With it, Hermes asks you
before every tool that can change something (see the table below) and refuses those tools in
unattended runs such as cron. If you already added the server under another name (for example
`chime`), you do not need this package's server; remove one of the two so the tools are not
listed twice.

On a machine with no browser, run `hermes mcp login chime-scheduler` in a terminal, open the printed
link on any device, and follow Hermes's prompts. An unattended run never waits for a browser.

## Try saying

- "Schedule this for Tuesday at 9am on LinkedIn and X"
- "Plan my posts for next week: one a day at 8:30"
- "Turn this into a thread on X and Bluesky"
- "Upload a video and post it to YouTube as a Short on Friday"
- "What do I have scheduled this week?"
- "Move my Monday post to Wednesday afternoon"
- "Delete the LinkedIn post I published most recently." (the agent asks you first)

## Tools

| Tool | Read or write | What it does |
|---|---|---|
| `get_status` | Read | Connected networks and accounts, login expiry, your time zone and local time, scheduled posts, drafts and anything that needs attention |
| `connect_channel` | Write | Gives you the sign-in link for a network you want to connect |
| `schedule_post` | Write | Schedules a post on one or more networks for a time on your clock, or saves a draft |
| `post_now` | Write | Publishes right away and returns the live link, or posts a held post now |
| `list_posts` | Read | Lists posts with status, network, local time and the start of the text |
| `edit_post` | Write | Changes a post that has not gone out, or a live post where the network allows edits |
| `cancel_post` | Write | Cancels a scheduled or held post or deletes a draft; deletes a live post only after you confirm |
| `get_upload_link` | Write | A private upload link for images and video |
| `list_uploads` | Read | Lists recent uploads so you can confirm them |
| `set_time_zone` | Write | Sets the time zone your times are read in |

With `trust: untrusted`, Hermes asks you before every write tool.

Networks: LinkedIn (personal profiles), X, YouTube, Bluesky, Mastodon, Google Business Profile,
WordPress, Hashnode, Dev.to, Telegram, Slack, Discord, Nostr and Lemmy. Every network is free
except X (5 cents a post, 75 cents with a link).

## Disclosure

- **Hosted-only connector.** This package is configuration and Markdown only: `plugin.json`,
  `mcp.json`, one skill and this README. It contains no code that runs on your machine, starts no
  local process, reads no files outside its own folder, and sends no telemetry of its own.
- **Network.** Every tool call goes to Chime Scheduler at `https://schedule.getchime.co`, run by
  Wednesday Solutions, Inc. The post text, times and files you upload are sent
  there so they can be published.
- **Sign-in.** You sign in in your browser through Chime Scheduler's OAuth server
  (`https://schedule.getchime.co`), and connect each network once with its own sign-in. Hermes
  stores the resulting token under its own MCP token store. Chime Scheduler keeps your network
  sign-ins on its side; the agent never sees them.
- **What it posts.** Posts go only to your own profiles and channels, and only when you ask:
  scheduled for the time you chose, or straight away with `post_now`. Chime Scheduler never reads
  your feeds, messages or connections. A post that can't go out on time is held, never posted late
  without you choosing to.
- **Emails.** Chime Scheduler emails you only about your own posts (a post that didn't go out, a
  held video, a network login about to expire or expired).
- **Analytics.** Chime Scheduler uses product analytics and never records the text of your posts
  or your chat. See the privacy policy for details.
- **Your data.** To have your data deleted, email [support@getchime.co](mailto:support@getchime.co)
  (the privacy policy says how). Removing the server from Hermes does not cancel
  scheduled posts; ask the agent to cancel them first.
- **Not pinned.** The tool set is served by the remote server at run time and is not covered by
  the commit this package is pinned to in the Hermes catalog.

- Privacy: https://schedule.getchime.co/privacy
- Terms: https://schedule.getchime.co/terms
- Help: https://schedule.getchime.co/help

## Troubleshooting

| Symptom | Fix |
|---|---|
| No Chime Scheduler tools in a session | Run `hermes plugins list` and `hermes mcp list`, check the sign-in step above, then start a new session. |
| `hermes mcp test chime-scheduler` says the server is not configured | Add the `config.yaml` entry from "Sign in (once)". |
| Sign-in stopped working | Run `hermes mcp login chime-scheduler` again. |
| The agent says a network login expired | Open the reconnect link it gives you (from `get_status`). |

## Support

- Website: https://schedule.getchime.co/?utm_source=hermes&utm_medium=directory&utm_campaign=scheduler_listings
- Email: [support@getchime.co](mailto:support@getchime.co)
- Issues: https://github.com/wednesday-solutions/chime-scheduler/issues

Chime Scheduler is not affiliated with LinkedIn, X or any other network.
