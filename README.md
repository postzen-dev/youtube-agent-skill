# The YouTube agent skill

Twelve Claude skills for running a YouTube channel. They write scripts, titles, descriptions and chapters, plan your week, and review your results.

Connect [PostZen](https://www.postzen.dev/?utm_source=github&utm_medium=skill&utm_campaign=youtube-agent-skill) and Claude can also upload and schedule your videos and read your channel's numbers. PostZen is optional. Without it, the other eleven skills still work and you upload in YouTube Studio yourself.

**Nothing gets uploaded until you say yes.**

## Install

Paste this into Claude Code or Codex:

```text
https://github.com/postzen-dev/youtube-agent-skill

Install this skill and the PostZen MCP server at "https://mcp.postzen.dev/mcp?skill=youtube", then confirm /yt-script works.
```

Then, in Claude Code, run `/mcp`, select `postzen` and choose Authenticate. Sign in on the page that opens and pick **Read & Write** so Claude can upload.

<details>
<summary>Other ways to install</summary>

As a Claude Code plugin, which also registers the PostZen MCP server:

```text
/plugin marketplace add postzen-dev/youtube-agent-skill
/plugin install postzen-youtube
```

With the [skills CLI](https://skills.sh), which installs the skills without PostZen:

```bash
npx skills add https://github.com/postzen-dev/youtube-agent-skill
```

By hand:

```bash
git clone https://github.com/postzen-dev/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
claude mcp add --transport http postzen "https://mcp.postzen.dev/mcp?skill=youtube"
```

No Claude Code? Paste any `SKILL.md` at the top of a chat. The writing skills work, but the Python tools and PostZen do not.

</details>

## Set up

1. **Connect your channel** (if using PostZen). Say "connect my YouTube". Open the link Claude gives you, sign in to Google and pick your channel.
2. **Verify your phone number** at [youtube.com/verify](https://www.youtube.com/verify). Without it, YouTube limits uploads to 15 minutes and refuses custom thumbnails.
3. **Fill in your voice file.** Copy [`templates/voice.md`](templates/voice.md) to `~/.youtube-agent/voice.md`, or send Claude three of your videos and say "write my voice.md from these". The writing skills read this file so scripts sound like you.

## The twelve skills

| Command | What it does |
| --- | --- |
| `/yt-script` | Turns an idea into a script. Writes five hooks from [21 formulas](skills/yt-script/hooks.json) and scores them. |
| `/yt-package` | Writes the title and the thumbnail text as a pair and checks them for problems. |
| `/yt-seo` | Writes the description and tags. |
| `/yt-chapters` | Writes chapters from a transcript and checks them against YouTube's rules. |
| `/yt-edit` | Turns a transcript into a cut list with timecodes. You make the cuts. |
| `/yt-shorts` | Finds the Shorts inside a long video and writes a new first line for each. |
| `/yt-plan` | Plans a week of videos that fits the hours you have. |
| `/yt-viral` | Finds videos in your niche that beat their own channel's usual views. |
| `/yt-retention` | Reads your YouTube Studio retention export and shows where viewers left. |
| `/yt-comment` | Sorts your comments and drafts replies. You post them. |
| `/yt-audit` | Reviews the whole channel and recommends one fix. |
| `/yt-publish` | Uploads or schedules a video through PostZen, after you approve it. |

## What PostZen adds

PostZen is a social media API with an MCP server. It uses the official YouTube API, so you do not need your own Google Cloud project. The free plan covers 2 connected accounts and 20 posts a month.

With it connected, Claude can:

- **Upload, schedule, queue or draft** a video up to 2 GB. YouTube treats vertical videos up to about three minutes as Shorts.
- **Set the details:** title, description, tags, category, thumbnail, visibility, the made-for-kids and AI content labels, and whether subscribers are notified.
- **Check the result.** `/yt-publish` reports the watch link and tells you if YouTube refused the thumbnail.
- **Read your numbers:** stats for each video, including ones you uploaded by hand, and your subscriber history.

It cannot:

- Edit a video after it is published. Use YouTube Studio.
- Read or post comments.
- Read retention, watch time, click-through rate or traffic sources.
- Manage playlists, premieres, live streams, captions, end screens or monetization.

A scheduled public video uploads privately up to 15 minutes early, and YouTube makes it public on time. Once that upload starts, make any changes in YouTube Studio.

## The six tools

Six of the skills come with a Python script. Each runs on Python 3 with no dependencies.

```bash
python3 skills/yt-script/hookscore.py --hook "one line"        # score a hook
python3 skills/yt-package/title.py --title "..." --thumb "..." # check a title and thumbnail
python3 skills/yt-edit/deadair.py transcript.srt               # cut list
python3 skills/yt-chapters/chapters.py transcript.srt          # chapters
python3 skills/yt-retention/retention.py retention.csv         # where viewers left
python3 skills/yt-viral/swipe.py collected.json --min 2.0      # videos that beat their channel
```

## Good to know

- **The hook score is a guide.** It catches weak hooks, but it does not predict views.
- **`/yt-viral` reads public listings only.** It never logs in as you.
- **Skills do not make up numbers.** If one needs a figure it does not have, it asks you.

## Credits

This pack is a fork of Jake Schincariol's [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill), licensed under MIT. PostZen added `/yt-publish` and the uploading, scheduling and analytics.

## License

MIT.
