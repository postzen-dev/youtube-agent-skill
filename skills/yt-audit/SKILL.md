---
name: yt-audit
description: >-
  Audit a YouTube channel end to end - packaging, consistency, the first
  fifteen seconds, and what to fix first. Use for "audit my channel", "why
  isn't my channel growing", "review my videos", a pasted channel URL, or
  when PostZen is connected and the user asks what is working.
---

# yt-audit

An audit that lists twenty problems is a way of avoiding the one that matters. This ends in ONE fix.

## Before you write

1. Read `~/.youtube-agent/voice.md` if it exists (older installs kept it in `~/.claude/youtube/`;
   read it from there if the new folder is missing). That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## What to look at, in this order

1. **The last ten titles, as a set.** Read them as a list, the way the channel page shows them. Do
   they promise different things? Run them through `../yt-package/title.py`. A channel where every
   title is the same shape has a format problem, not a title problem.
2. **The thumbnails, at feed size.** Shrink them. What survives? If three of them are unreadable at
   that size, that is the fix and nothing else matters yet.
3. **The first fifteen seconds of the three most recent.** Transcribe them and score with
   `../yt-script/hookscore.py`. This is where most channels lose.
4. **Upload rhythm.** Not frequency - CONSISTENCY. Six videos in one week and then nothing for a
   month is worse than one a fortnight forever.
5. **The retention shape**, if they can export it. `/yt-retention`.

## Pulling the numbers through PostZen

If the PostZen MCP tools are in this session, the public numbers come from there and the user only
supplies what the API does not carry. Read Only access is enough.

1. `listAccounts({ platform: "youtube" })` for the channel's `_id`.
2. `getAnalytics({ platform: "youtube", accountId, source: "all", fromDate, toDate, limit: 100,
   sortBy: "date" })`. Per video you get `content`, `publishedAt`, `platformPostUrl` (the watch
   link), and `analytics` with `views`, `likes` and `comments`. `content` is the title for a video
   uploaded by hand and the description for one sent through PostZen; for those, take the title from
   `~/.youtube-agent/log.md` or the watch link. `source: "all"` includes videos
   uploaded by hand, not only the ones sent through PostZen. Date ranges are clamped to 366 days;
   page with `page` when `pagination` says there is more. If recent uploads are missing,
   `syncExternalPosts({ accountId })` fetches the channel's latest on demand.
3. `getFollowerStats({ accountIds: "<_id>", fromDate, toDate })` for the subscriber curve.
   `accountIds` is a comma-separated string, not an array. The history is built from PostZen's own
   daily readings, so it starts on the day the channel was connected. A channel that hides its
   subscriber count returns nothing here.
4. `getPostTimeline({ postId })` for one video's day-by-day views, when the question is whether it
   spiked and died or kept getting found.

Be exact about what these numbers are:

- **They are the public counts**: views, likes, comments. `impressions` repeats the view count. It
  is not Studio's thumbnail impressions, so **do not compute a click-through rate from it**.
- `shares`, `saves`, `reach` and `clicks` come back as 0 for YouTube. They are not reported. They
  are not real zeros.
- There is no watch time, no average view duration, no retention curve, no traffic sources and no
  CTR. Those live only in YouTube Studio. Ask for the retention export of the best and worst video
  and run `/yt-retention`; ask for a screenshot of the CTR column for the last ten.

What the PostZen data is enough for: ranking every video by **multiple over the channel's own median
views**, the same measure `/yt-viral` uses on other channels, and reading the upload rhythm in step
4 straight from the `publishedAt` dates instead of from memory. If `~/.youtube-agent/log.md` exists,
match each video to the hook formula `/yt-script` logged for it, and say which formulas sit in the
top five.

## What to hand back

- The single biggest fix, named, with what to do this week.
- Three things that are already working, so they do not break them. Be specific; "your energy is
  good" is not an observation.
- What NOT to do yet, and why.

Never open an audit with praise you do not mean, and never end one with a list of twenty things.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
