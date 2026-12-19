---
name: yt-seo
description: >-
  Write the description, tags and search-facing text for a YouTube video,
  aimed at the query a real person types. Use for "write my description",
  "tags", "SEO", "help this video get found", "nobody is finding this".
---

# yt-seo

Search is a smaller lever than packaging and a bigger one than people think for evergreen videos.
For a video aimed at the subscriber feed, say so and spend the effort on `/yt-package` instead.

## Before you write

1. Read `~/.youtube-agent/voice.md` if it exists (older installs kept it in `~/.claude/youtube/`;
   read it from there if the new folder is missing). That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The description

- **The first two lines are the only ones anyone reads.** They show above "...more" and they are
  the search snippet. Say what the video gives them, in the words they would have typed.
- Then the link or the resource, if there is one, so it is above the fold.
- Then chapters (`/yt-chapters` writes them).
- Then the long version: what is covered, who it is for, what it assumes.

## Tags, honestly

Tags are a weak signal and YouTube has said so. Use them for disambiguation - spellings, the tool
names, the abbreviations people actually type - and stop. Fifteen is plenty. A wall of tags is not
a strategy and stuffing unrelated ones is against the terms.

## The query test

Before handing anything over, write the three search queries this video should win, and check the
title and first two description lines contain the words in those queries. If they do not, the
problem is the title, not the description.

## With PostZen connected

If the PostZen MCP tools are in this session, `/yt-publish` uploads the video with this text
attached, so write it to fit:

- The description goes in as the post's `content`, capped at **5,000 characters**, chapters
  included.
- Tags go in as `settings.tags`, capped at **500 characters when joined**. Count the commas too.
  Fifteen ordinary tags fit; fifteen long phrases may not.
- The category is `settings.categoryId` and defaults to People & Blogs. Name the right one for the
  video (Education, Howto & Style, Science & Technology, Gaming) so `/yt-publish` does not ship the
  default by accident.

A description for a video that is already live is pasted into YouTube Studio by hand. Published
videos cannot be edited through PostZen.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
