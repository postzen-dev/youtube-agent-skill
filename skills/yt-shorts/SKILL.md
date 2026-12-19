---
name: yt-shorts
description: >-
  Find the Shorts hiding inside a long video and write them, using the
  transcript to pick self-contained moments. Use for "cut this into shorts",
  "clip this", "repurpose this video", "what should I clip".
---

# yt-shorts

A Short cut out of a long video is not a clip of the best moment. It is a moment that **survives
without the video around it**, which is a much smaller set.

## Picking

Read the transcript and find spans of 20-55 seconds where all three are true:

1. It opens on a complete thought. If the first sentence needs the previous minute, it is not a Short.
2. There is a turn in it - a claim, then something that complicates or proves it.
3. It ends on a line, not a trail-off.

Rank the candidates and show the user the top five with their timecodes and first line, so they can
reject one without reading the whole transcript.

## Writing each one

- **A NEW first line.** The long video's line assumes context this viewer does not have. Write the
  replacement and run it through `../yt-script/hookscore.py`.
- **On-screen text for the first two seconds**, different words from the spoken line.
- **A loop point**: what the last line sets up so the first line answers it.
- Vertical framing note - what gets cropped out of a 16:9 frame and whether that matters.

## With PostZen connected

This skill picks and writes. The user, or their editor, cuts each span into its own vertical file.
Once those files exist and the PostZen MCP tools are in this session, `/yt-publish` can upload them:

- There is no "Short" setting to send. YouTube decides: a vertical video of up to about three
  minutes is treated as a Short. Export 9:16 and keep it in range.
- Each Short still needs a **title** (up to 100 characters) and a **visibility**. Write the title
  here, from the new first line, not from the long video's title.
- A Short can carry a custom thumbnail on a phone-verified channel.
- Spread them out. Three Shorts from one video go out across the week, not in one afternoon.
  `/yt-publish` can schedule each one or drop them into queue slots.

For a batch, show one confirmation that lists every Short with its title, visibility and time, get
one yes to that list, and then `/yt-publish` sends them one at a time and checks each.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
