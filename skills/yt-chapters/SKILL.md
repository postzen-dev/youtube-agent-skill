---
name: yt-chapters
description: >-
  Write YouTube chapters from a transcript, validated against YouTube's own
  rules so they actually render. Use for "add chapters", "timestamps",
  "break this video into sections".
---

# yt-chapters

```bash
python3 chapters.py transcript.srt --target 8
```

## The rules, which are not optional

A chapter list that breaks any of these silently does not become chapters at all - the block just
sits in the description doing nothing:

- The first entry must be **00:00**.
- There must be **at least three**.
- Each must be **at least 10 seconds** long.

The tool checks all three and tells you when a list is invalid rather than letting you paste it.

## Retitle every line

`chapters.py` finds the BOUNDARIES well - it scores the pauses you actually took by how much the
vocabulary shifts across them. The titles it emits are the topic words, and they are a draft. A
chapter called "Thumbnails Titles Packaging" is a placeholder. Rewrite each one as the promise of
that section, in the user's voice, three to five words.

Chapters are also a retention diagnostic: if a section cannot be named in five words, it is two
sections or it is filler.

## Where the block goes

Chapters are lines in the description, nothing more. For a video that is not uploaded yet, hand the
validated block to `/yt-seo`, which places it under the first two lines, and `/yt-publish` sends the
whole description with the upload when PostZen is connected. For a video that is already live, the
user pastes the block into the description in YouTube Studio; published videos cannot be edited
through PostZen.

Chapters depend on the final cut. If the user is still trimming with `/yt-edit`, run this on the
transcript of the exported file, not the raw recording, or every timestamp is wrong.

## The gate

Nothing here publishes. Every output ends in a block the user copies, and the last line of every
run is the question: **ship it, or change it?** `/yt-publish` is the only skill in this pack that
uploads anything, and it asks again before it does.
