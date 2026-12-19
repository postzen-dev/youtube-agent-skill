---
name: yt-plan
description: >-
  Plan a week or a month of YouTube uploads - what to post, when, and in
  what order, sized to the creator's actual capacity. Use for "plan my
  week", "content calendar", "what should I post", "I have no idea what to
  make next".
---

# yt-plan

A plan that does not fit the week is a list of regrets. Ask two questions before writing anything:
**how many hours do you actually have**, and **what is already half-made**.

## Before you write

1. Read `~/.youtube-agent/voice.md` if it exists (older installs kept it in `~/.claude/youtube/`;
   read it from there if the new folder is missing). That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The shape of a week

- **One anchor.** The video the week is for. It gets the most time and it goes out on the day the
  channel's own analytics say is best - ask for that, do not assume Tuesday.
- **One cheap one.** Built from something that exists: a clip, a reaction, a follow-up to the
  comment that got the most replies last week.
- **Shorts from the anchor.** Three, cut from the long video, not written separately. `/yt-shorts`
  finds them.

Three uploads on a seven-day week, not seven. A plan that posts daily is not a plan anyone
recognises, and the empty days are what make the filled ones survive a bad week.

## What to hand back

A table: day, format, working title, the one sentence it promises, and what already exists for it.
Then the honest line at the bottom - how many hours this costs, and what to drop first if the week
goes wrong.

## With PostZen connected

If the PostZen MCP tools are in this session, parts of the plan stop being questions to the user.
Read `~/.youtube-agent/log.md` too if it exists, so the week does not repeat a topic from the last
fortnight.

- `listAccounts({ platform: "youtube" })` for the channel's `accountId`.
- `getBestTimeToPost({ platform: "youtube", accountId })` buckets the channel's videos from the last
  366 days by publish weekday and hour and ranks the buckets by average engagement, which on YouTube
  means likes and comments. Hours come back in **UTC**; convert them before they go in the table.
  Show `post_count` beside each slot, because a slot built on one video can rank first. This is a
  weaker signal than Studio's "when your viewers are on YouTube" chart. If the user can read that
  chart out, it wins.
- `getAnalytics({ platform: "youtube", accountId, source: "all", sortBy: "engagement" })` for which
  topics carried the last 90 days. `/yt-audit` does this properly; use its conclusion if it has run.
- `listPosts({ platform: "youtube", accountId, status: "scheduled", sortBy: "scheduledFor" })` so
  the plan shows what is already booked and does not double up a day. Only videos scheduled through
  PostZen appear here.

**Queue slots.** If the user wants a standing schedule rather than a time per video, PostZen's queue
does that: a video goes in with `queuedFromProfile` and takes the next free slot.

- `listProfiles` for the `profileId`, then `listQueueSlots({ profileId })` to see what exists.
- `createQueue({ profileId, name: "YouTube", timezone: "America/Toronto", slots: [{ dayOfWeek: 4,
  time: "16:00" }, { dayOfWeek: 6, time: "10:00" }] })` creates one. `dayOfWeek` is 0 for Sunday,
  and `time` is 24-hour wall-clock time in the queue's timezone. Show the slots with the timezone
  and get a yes before creating.
- `updateQueue` **replaces every slot** in the queue. Send the full list each time.
- `deleteQueue` **without a `queueId` deletes every queue on the profile.** Never call it without
  one, and confirm with the user first.

Writing a time into the plan schedules nothing. `/yt-publish` does that, one video at a time, once
each one exists and is approved.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
