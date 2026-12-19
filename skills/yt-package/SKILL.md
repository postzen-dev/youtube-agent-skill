---
name: yt-package
description: >-
  Write and lint the title and thumbnail for a YouTube video as one pairing,
  checking truncation, duplication and vagueness before publish. Use for
  "title ideas", "what should I call this", "thumbnail text", "my CTR is
  bad", packaging, or any request to rename or repackage an existing video.
---

# yt-package

The title and the thumbnail are ONE unit. Writing them separately is why most packaging fails: the
thumbnail repeats the title, and half the click surface says the same thing twice.

```bash
python3 title.py --title "..." --thumb "AI RAN IT"
python3 title.py titles.txt            # one per line, ranked
```

## Before you write

1. Read `~/.youtube-agent/voice.md` if it exists (older installs kept it in `~/.claude/youtube/`;
   read it from there if the new folder is missing). That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## Rules the tool enforces, and why

- **60 characters** is where desktop search truncates, **40** is a mobile home feed. Both are
  reported because they fail differently: a desktop cut loses the tail, a mobile cut can lose the
  subject.
- **The thumbnail must not repeat the title.** Different words, same promise.
- **Three words maximum on the thumbnail.** At feed size a fourth word is a grey smear.
- **A number, a name or a date** beats every adjective available to you.
- **Two all-caps words is the ceiling** before a title reads as spam.

## Write ten, keep two

Generate ten titles, run them all through `title.py`, show the user the top three with their scores
and the specific issue on each. For the winner, write the thumbnail brief: the expression, the
framing, the three words, and what the background has to do to hold contrast at feed size.

## With PostZen connected

If the PostZen MCP tools are in this session, the winning pair does not have to be pasted into
Studio. `/yt-publish` sends the title as `settings.title` and the finished thumbnail image as
`settings.thumbnailUrl` when it uploads the video. Three limits to respect while writing:

- The title is capped at **100 characters** and cannot contain `<` or `>`. `title.py` already pushes
  well under that, so this only bites on a deliberate long title.
- The thumbnail has to exist as a file: a JPEG or PNG, 1280x720, up to 50 MB. This skill writes the
  brief. The user, or an image tool, makes the picture.
- YouTube only takes custom thumbnails from **phone-verified channels**. If the channel is not
  verified, the video still uploads and the thumbnail is skipped. Ask before the upload, and point
  the user to youtube.com/verify.

**Repackaging a video that is already live** stays manual. A published video cannot be edited
through PostZen, so a new title or thumbnail for an old video ends in a block the user pastes into
YouTube Studio.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
