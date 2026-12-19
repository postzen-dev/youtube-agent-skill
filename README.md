# The YouTube agent skill

Twelve Claude skills for running a YouTube channel. Connect [PostZen](https://www.postzen.dev/?utm_source=github&utm_medium=skill&utm_campaign=youtube-agent-skill) to upload and schedule videos and Shorts with the title, description, tags, thumbnail and visibility set, and to read your channel's numbers through the official YouTube API.

The skills cover scripts, packaging, editing, search, chapters, Shorts, planning, research and audits. The script writer uses 21 hook formulas and scores your options before you record. The packaging skill lints the title and thumbnail as one pairing. The retention reader takes your YouTube Studio export and finds the second viewers left and what you were saying. The research skill ranks videos in your niche by how far each one beat its own channel.

**Nothing gets uploaded until you say yes.** `/yt-publish` shows you the exact title, channel, visibility and time first.

## Install

Install the skills with the [skills CLI](https://skills.sh):

```bash
npx skills add https://github.com/postzen-dev/youtube-agent-skill
```

The CLI installs the twelve skills. Connect the PostZen MCP server with the Claude Code or plugin steps below to upload.

Paste this into Claude or Codex:

```text
https://github.com/postzen-dev/youtube-agent-skill

Install this skill and the PostZen MCP server at "https://mcp.postzen.dev/mcp?skill=youtube", then confirm /yt-script works.
```

Or do it yourself, in Claude Code:

```bash
git clone https://github.com/postzen-dev/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
claude mcp add --transport http postzen "https://mcp.postzen.dev/mcp?skill=youtube"
```

Or as a plugin, which registers the PostZen MCP server for you:

```text
/plugin install postzen-youtube --marketplace postzen-dev/youtube-agent-skill
```

That one-step install needs Claude Code 2.1.275 or later. On older versions, add the marketplace first:

```text
/plugin marketplace add postzen-dev/youtube-agent-skill
/plugin install postzen-youtube
```

When the PostZen server is registered, run `/mcp`, select `postzen` and choose Authenticate. Sign in on the PostZen page that opens in your browser and pick **Read & Write** so Claude can upload.

Project-local instead of global: copy the same folders into your repo's `.claude/skills/`. No Claude Code at all? Paste any single `SKILL.md` at the top of a chat and it runs as a mode. You lose the six Python tools and PostZen, but the writing works.

### Connect YouTube

Say “connect my YouTube”. `/yt-publish` requests a connect link from PostZen. Open it, sign in to Google, pick your channel and approve. Two things to do first if you have not already:

- **Verify the channel's phone number** at [youtube.com/verify](https://www.youtube.com/verify). YouTube limits unverified channels to 15-minute uploads and refuses their custom thumbnails.
- **Check which channel you are signed in to.** One Google login can own several channels. `/yt-publish` reads the channel name back before anything is uploaded.

PostZen’s free plan covers 2 connected accounts and 20 posts a month.

PostZen is optional. Every skill works without it, and you upload in YouTube Studio yourself.

Spend ten minutes filling in [`templates/voice.md`](templates/voice.md). Copy it to `~/.youtube-agent/voice.md`, or send Claude three of your own videos and say “write my voice.md from these”. The writing skills read that file. It matters more on YouTube than anywhere else, because you have to say the words out loud.

## The twelve skills

| Command | What it does | With PostZen connected |
| --- | --- | --- |
| `/yt-script` | Turns one idea into a script. Writes five hooks from [21 formulas](skills/yt-script/hooks.json), scores them, then writes the spoken script with the retention beats marked. | Logs the video so `/yt-audit` can match the hook to its result later. |
| `/yt-package` | Writes the title and thumbnail as one pairing. Lints for truncation, duplication and vagueness. | The title and the finished thumbnail image go out with the upload. |
| `/yt-edit` | Turns a transcript into an edit decision list: dead air, filler cues and retakes, with timecodes. | Unchanged. You apply the cuts. |
| `/yt-comment` | Sorts the comment section into four piles, then drafts replies in your voice. Says which comment to pin. | Unchanged. You paste comments in and post the replies. |
| `/yt-plan` | Plans a week that fits the hours you have: one anchor video, one cheap one, three Shorts. | Reads your best posting times, shows what is already scheduled, and sets up queue slots. |
| `/yt-viral` | Finds what is working in your niche, ranked by multiple over each channel's own median. | Unchanged. It reads public listings. |
| `/yt-retention` | Reads your retention export: the hook leak, the cliffs, the slide, and what to change. | Unchanged. Retention comes from your Studio export. |
| `/yt-shorts` | Finds the Shorts inside a long video and writes a new first line for each. | Uploads or schedules the cut files, spread across the week. |
| `/yt-seo` | Writes the description, the tags worth having, and the three queries the video should win. | The description, tags and category go out with the upload. |
| `/yt-chapters` | Writes chapters from a transcript and validates them against YouTube's rules so they render. | The chapters go out inside the description. |
| `/yt-audit` | Reviews the whole channel and ends in one fix. | Pulls views, likes, comments, upload dates and subscriber history. |
| `/yt-publish` | Handles the upload. Takes the file, builds the call, asks for approval, then verifies and logs it. | Provides the PostZen upload workflow. |

## The six tools

Each one runs on a clean Python 3 with no dependencies.

```bash
python3 skills/yt-script/hookscore.py --hook "one line"        # 5-property hook panel
python3 skills/yt-package/title.py --title "..." --thumb "..." # title + thumbnail linter
python3 skills/yt-edit/deadair.py transcript.srt               # edit decision list
python3 skills/yt-chapters/chapters.py transcript.srt          # validated chapters
python3 skills/yt-retention/retention.py retention.csv         # where they left, and why
python3 skills/yt-viral/swipe.py collected.json --min 2.0      # outliers by own-channel multiple
```

## PostZen integration

PostZen is a social media API with a hosted MCP server. It holds the Google API project, the quota and the tokens, so Claude can upload through the official YouTube Data API without you creating a Google Cloud project.

With PostZen, the skills can:

- **Upload, schedule, queue or draft** one video per post, up to 2 GB, as public, unlisted or private. Vertical videos of up to about three minutes become Shorts; YouTube makes that call.
- **Set the packaging on the way in:** title, description, tags, category, custom thumbnail, the made-for-kids declaration, the altered or synthetic content label, and whether subscribers are notified.
- **Release scheduled videos on time.** A scheduled public video uploads privately up to 15 minutes early and YouTube makes it public at the scheduled time, so a slow upload does not make it late.
- **Verify the result.** `/yt-publish` reads the post's status back, reports the watch link, and tells you if YouTube refused the thumbnail.
- **Read analytics:** views, likes and comments per video, including videos you uploaded by hand, plus subscriber history and a best-time table built from your own uploads.

The integration has these limits:

- It cannot edit a video after it is published, or change a scheduled video once its early upload has started. Those changes are made in YouTube Studio.
- It does not manage playlists, premieres, live streams, captions, end screens, cards or monetization.
- It does not read or post comments. `/yt-comment` drafts replies and you post them.
- It does not provide retention, watch time, click-through rate, impressions or traffic sources. `/yt-retention` works from your Studio export.
- It has no Shorts switch and does not check resolution or length before YouTube does.
- Custom thumbnails need a phone-verified channel. Without one the video still uploads and the thumbnail is skipped.

## The fine print

**`hookscore.py` is a heuristic, not a predictor.** The panel was built and calibrated against 74 real short-form hooks (the first 15 seconds of auto-captions, top-8 and bottom-8 by views across five channels). It separates deliberately bad hooks from real ones well. It separates a given creator's hits from their own misses barely at all. A low score is a reason to look again; a high score is not a promise.

**The formula classifier is about the words, not the result.** When `/yt-viral` says a title used The Statistic, that is a judgement about the title you can see, not a claim about why the video got its views.

**`/yt-viral` reads, it does not scrape.** Public listings only. It never logs in as you and never touches your credentials.

**Tags barely matter**, and `/yt-seo` says so instead of generating a wall of them.

**Nothing invents a number.** If a skill wants a figure it does not have, it asks you for it or writes the line without it.

**Nothing runs your channel unattended.** Every upload, schedule and queue placement waits for a yes to the exact title, channel, visibility and time.

## Files

```text
.mcp.json                          registers the PostZen MCP server for the plugin
skills/yt-publish/SKILL.md         the only skill that touches YouTube
skills/yt-script/hooks.json        21 hook formulas
skills/yt-script/hookscore.py      the five-property hook panel
skills/yt-package/title.py         the title and thumbnail linter
skills/yt-edit/deadair.py          transcript to edit decision list
skills/yt-chapters/chapters.py     chapter boundaries, validated against YouTube's rules
skills/yt-retention/retention.py   the retention export reader
skills/yt-viral/swipe.py           outlier ranking and formula classification
templates/voice.md                 your voice profile. Fill this in first.
```

## Credits

This pack is a fork of Jake Schincariol’s [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill), licensed under MIT.

PostZen added `/yt-publish` and integrated uploading, scheduling and analytics across the other skills.

## License

MIT.
