<p align="center"><img src="logo.png" width="112" alt="Chime Scheduler"></p>

# Chime: LinkedIn & X Scheduler | Social Media Scheduler

**The free social media scheduler that lives in Claude.** Write a post with Claude, say when it
should go out in your own words ("Tuesday at 9am", "tomorrow morning"), and Chime publishes it on
LinkedIn, X, YouTube and 10 more networks. The exact time in your time zone is echoed back, so you
catch a mistake before anything goes live.

**Free forever** on every network except X, with no channel limit and no monthly post cap.
X posts cost 5¢ each (75¢ with a link) because X charges for its API. No monthly plan.

## Chime vs other social media schedulers

What you pay each month for 1 user and 5 channels, billed monthly.

| | Chime | Buffer | Hootsuite | Sprout Social | Later | Metricool | Typefully |
|---|---|---|---|---|---|---|---|
| Monthly price, 5 channels | **Free** | $30 | $149 | $99 | $25 | $25 | $20 |
| Schedule from Claude | **Yes** | Yes | Yes | No | No | Yes | Yes |
| Calendar of your posts | **Free** | Yes | Yes | Yes | Yes | Yes | Yes |
| Per-post stats | **Free** | Yes | Yes | Yes | Yes | Yes | Yes |
| Slack, Discord, Telegram | **Yes** | No | No | No | No | No | No |
| WordPress, Dev.to | **Yes** | No | No | No | No | No | No |
| Mastodon, Nostr, Lemmy | **Yes** | Mastodon | No | No | No | No | Mastodon |

List prices from each vendor's pricing page, checked 20 Nov 2026. Hootsuite and Sprout Social have
no free plan.

## Every network, every format

**LinkedIn**
- Text posts up to 3,000 characters, with the formatting LinkedIn allows
- Up to 20 images in one post, with alt text
- Video (MP4 up to 50 MB) and link previews
- Delete a post that is already live (Claude asks you first)

**X (Twitter)**
- Posts up to 280 characters, counted the way X counts them
- Long posts go out as a thread, each part replying to the last
- Up to 4 images, a GIF, or one video up to 140 seconds
- Polls with 2 to 4 options, open from 5 minutes to 7 days
- Choose who can reply: everyone, people you follow, or people you mention
- Connect more than one X account (X's rules keep the same post off two accounts)

**YouTube**
- Upload a video; upright or square video under 3 minutes becomes a Short
- A title of up to 100 characters and the time it goes public
- Public, unlisted or private, audience and the altered-content label
- Views, likes and comments on each video

**Google Business Profile**
- Updates up to 1,500 characters with a photo
- Events with a title, start and end time
- Offers with a coupon code, terms and a redeem link
- Buttons: Book, Order online, Buy, Learn more, Sign up or Call now
- Every verified location is its own channel; edit a live post

**Bluesky**
- Posts up to 300 characters; long posts become a thread
- Up to 4 images with alt text, or a video
- Link cards with title, description and image
- Limit replies or turn quotes off
- Likes, reposts, quotes and replies on each post

**Mastodon**
- Your server's character limit; long posts become a thread
- Content warnings and sensitive media
- Polls, and public, quiet public or followers-only posts
- Edit a live post; favourites, boosts and replies on each post

**WordPress**
- Title, body and excerpt; Markdown from the chat becomes formatting
- Up to 10 images, the first becomes the featured image
- Up to 10 categories and 20 tags
- Publish at a set time or land it as a draft; edit a live post or move it to the Trash

**Dev.to**
- Markdown articles with title, description, up to 4 tags and a series
- Cross-post with a canonical link so the original keeps its ranking
- Edit a live article; views, reactions and comments on each article

**Slack and Discord**
- Post to channels at a set time, with up to 10 images; Markdown becomes Slack formatting
- Add details as the first reply in a thread
- Discord polls, silent posts, and @everyone only when you ask
- Edit a live message

**Telegram**
- Messages up to 4,096 characters, albums of up to 10 photos and videos
- Polls with 2 to 10 options, silent posts, and several messages in a row
- Edit the text or caption of a live post

**Nostr and Lemmy**
- Nostr notes up to 10,000 characters, images, threads, signed by your own signer app
- Lemmy text, link and image posts to any community on any server
- Delete when you ask (Claude checks with you first)

## One account, every network

Connect as many networks as you like, and several accounts on each: two LinkedIn profiles, a few
X handles, every Google Business location, any Slack or Discord channel. Schedule one post to all
of them in a single message, and Claude asks where it should go when it isn't clear.

## Your posts: a free web app

Everything you schedule in Claude is also on **Your posts** at schedule.getchime.co:

- **Calendar:** see your week or your month at a glance
- **Lists:** scheduled, drafts, posted, and anything that needs attention
- **Filter by channel** to see one network at a time
- **Preview** each post the way the network will show it, threads included
- **Reschedule, retry or cancel** from the web, on desktop or phone (edit the text by asking Claude)
- **Stats** on each published post: views, likes, comments and more, where the network shares them
- **Upload page** for images and video: drop files in from your computer or phone, then tell Claude to use them

## Works the way you talk

- "Schedule this for Tuesday at 9am on LinkedIn and X"
- "Plan my posts for next week: one a day at 8:30"
- "Turn this into a thread on X and Bluesky"
- "Upload a video and post it to YouTube as a Short on Friday"
- "What do I have scheduled this week?"
- "Move my Monday post to Wednesday afternoon"
- "How many views did Sunday's video get?"

## Who it is for

Founders, consultants, creators, personal branding coaches and social media agencies who already
write with Claude and want posts to go out without copying them into another tool. Post to your
profiles, channels, communities and business locations, and connect several accounts on the same
network: Claude asks which one each post goes to.

## How it works

This plugin connects Claude to Chime Scheduler's hosted MCP server at
`https://schedule.getchime.co/mcp` and adds a skill that teaches Claude how to schedule well. The
first time you post to a network, Claude gives you a link to sign in to it. Posts only ever go to
your own profiles and channels.

## Your data

Chime only sees what you ask Claude to post. The post text, its time and any files you upload go to
Chime Scheduler's server, which publishes them to the networks you chose at that time. Chime keeps
your sign-ins to those networks so it can post for you, and never reads your chats or your Claude
memory. Remove a network at any time from your Account page, or ask for all your data to be deleted.
Details are in the privacy policy below.

## If something goes wrong

- **Claude can't find Chime's tools:** make sure Chime Scheduler is connected in Claude's
  connector settings, then start a new chat.
- **A post is held:** a network login expired or the network refused the post. Ask Claude "what
  needs attention?" and it gives you the reason and a reconnect link. Held posts never go out on their own.
- **Wrong time:** every reply repeats the exact local time. Say "move it to 10am" to fix it, or
  "set my time zone to London".
- **Still stuck:** email support@getchime.co, or open the help page linked under Support below

## Support

- Website: https://schedule.getchime.co
- Support: https://schedule.getchime.co/help
- Privacy: https://schedule.getchime.co/privacy
- Terms: https://schedule.getchime.co/terms
- Email: support@getchime.co

Made by [Wednesday Solutions](https://www.wednesday.is).
