---
name: yt-publish
description: >-
  Upload, schedule or queue a finished YouTube video or Short through the
  PostZen MCP tools, with its title, description, tags, thumbnail and
  visibility, then verify it actually went out and log it. Use when the user
  says "upload it", "publish this", "schedule it for Thursday", "put it in
  the queue", "connect my YouTube", or when another skill in this pack has a
  finished title, description or thumbnail and the user wants it on the
  channel rather than pasted into Studio.
---

# yt-publish

The one skill in this pack that touches YouTube. Every other skill writes and
hands off here. This one checks the channel, gets the video in, builds the
`createPost` call, gets the user's yes, sends it, and then checks that the
video really went out, because the success message does not prove that.

Without PostZen, this skill has nothing to call. Say so, print the copy-ready
block (title, description, tags, thumbnail brief), and the user uploads in
YouTube Studio. That path is not a failure. It is how the pack worked before
PostZen was added.

## Step 0: is PostZen connected?

Look for the PostZen MCP tools in this session: `listAccounts`, `createPost`,
`createMediaPresign`. If they are there, PostZen is connected. If they are
not, the user has three ways in:

1. **Plugin install.** The plugin ships `.mcp.json`, which registers the
   `postzen` server at `https://mcp.postzen.dev/mcp?skill=youtube`. Run
   `/mcp`, pick `postzen`, then Authenticate. In Codex, run
   `codex mcp login postzen`.
2. **Manual skills copy.** Add the server first:
   `claude mcp add --transport http postzen "https://mcp.postzen.dev/mcp?skill=youtube"`,
   then `/mcp`, `postzen`, Authenticate.
3. **An API key instead of OAuth.** If the user already has a PostZen key:
   `claude mcp add --transport http postzen "https://mcp.postzen.dev/mcp?skill=youtube" --header "Authorization: Bearer pzn_live_..."`.
   Never ask for the key in chat and never paste it into a file you write.

Authenticate opens the browser at `app.postzen.dev/connect/mcp`. The user signs
in to PostZen there, nothing is typed into Claude. Two choices on that screen:

- **Read & Write or Read Only.** Uploading and scheduling need Read & Write.
  Read Only is enough for `/yt-audit` and the timing lookups in `/yt-plan`.
- **Profile access.** All profiles, or selected ones.

Approval mints an API key named `MCP: <client name>`, revocable at
`app.postzen.dev/api-keys`. The consent screen expires after 10 minutes, so
if the user wandered off, run `/mcp` again.

**Connecting the channel.** YouTube connects through Google sign-in.

1. `listProfiles` to get a `profileId` (there is usually one, marked
   `isDefault`).
2. `createConnectUrl({ platform: "youtube", profileId })`. It returns
   `authUrl` and `state`. The link is good for 10 minutes.
3. The user opens `authUrl`, signs in to Google, picks the channel if Google
   asks, and approves. PostZen asks for permission to upload videos and to
   read the channel. The redirect lands on PostZen's own callback, which
   finishes the connection.
4. `listAccounts({ platform: "youtube" })` and check `status` is
   `connected`. Read the channel name back to the user. A Google login can
   own more than one channel, and this is the moment to catch the wrong one.

**The free plan**, so the user is not surprised: $0, no card, 2 connected
accounts, 20 platform-posts per UTC calendar month, 60 API requests a minute.
Published, scheduled, queued and publishing posts count against the 20.
Drafts, failed and canceled ones do not. Going over returns a `402` with
`freePostLimitExceeded`. Paid plans remove the post cap.

Never ask for or handle the user's Google password or tokens. The browser
flow is the only path.

## Step 1: find the channel

```
listAccounts({ platform: "youtube" })
```

Use `accounts[i]._id` as `accountId` everywhere. Show the channel name back to
the user so they can see which channel is about to receive the video. If there
is more than one connected channel, ask. Never guess an `accountId` and never
type one from memory.

Check `status`. Anything other than `connected` means reconnect first (Step
0, the connect flow).

## Step 2: get the video in

A YouTube post is **exactly one video**. No images, no text-only posts, no
community posts. PostZen accepts MP4, MPEG, QuickTime, AVI, WebM and M4V, up
to a hard cap of **2 GB**. Anything larger is rejected, so compress or
re-export first.

**Option A: a public URL.** A direct `https` link to the video file goes
straight into `mediaItems[].url`, and PostZen downloads and re-hosts it. This
route is limited to **100 MB**. Google Drive, Dropbox, OneDrive and iCloud
share links return a web page, not a file, so they fail. Use a direct file
URL or go to Option B.

**Option B: a local file.** This is the normal route for a long video. Three
steps:

```
createMediaPresign({ filename: "episode-14.mp4", contentType: "video/mp4", size: 734003200 })
```

returns `uploadUrl`, `publicUrl`, `key`, `type`. Then the bytes go up with a
plain HTTP PUT, which the MCP cannot do, so run it in the shell:

```bash
curl -X PUT --upload-file episode-14.mp4 -H "Content-Type: video/mp4" "<uploadUrl>"
```

Then `publicUrl` goes into `mediaItems[].url`. Do the PUT right away; the
upload URL is short-lived. If the PUT never ran, `createPost` fails with
"Media upload is not complete for <url>". `size` is the byte count of the
file, which you can read with `stat` or `wc -c`. A large file takes a while
on a home connection. Tell the user it is uploading rather than going quiet.

Video `contentType` values: `video/mp4`, `video/mpeg`, `video/quicktime`,
`video/avi`, `video/x-msvideo`, `video/webm`, `video/x-m4v`.

A presigned upload that never ends up in a post is deleted after about 24
hours. Upload, then create the post, the same day. A scheduled post keeps its
file until it publishes.

**The thumbnail** goes up the same way: `createMediaPresign` with
`image/jpeg` or `image/png`, PUT the file, and keep its `publicUrl` for
`settings.thumbnailUrl` in Step 3. JPEG or PNG only, up to 50 MB, 1280x720
recommended. A public image URL works too.

**Two things YouTube decides, not PostZen:**

- **Length.** A channel that has not verified a phone number is limited to
  15-minute uploads. Verification is at youtube.com/verify.
- **Shorts.** There is no Shorts setting. YouTube treats a vertical or square
  video of up to about 3 minutes as a Short on its own. To publish a Short,
  upload a 9:16 file that is short enough. To keep a vertical video out of
  the Shorts feed, there is nothing to send; that is YouTube's call.

## Step 3: build the call

One `createPost` per video. The **description** goes in `content`, up to
5,000 characters. Everything else YouTube-specific goes in `platforms[]` with
`platform: "youtube"`, the `accountId` from Step 1, and `settings`:

| key | values | rules |
| --- | --- | --- |
| `title` | string | **required**. Up to 100 characters, and it cannot contain `<` or `>`. `/yt-package` writes it |
| `privacyStatus` | `"public"`, `"unlisted"`, `"private"` | **required**. Ask; never assume public |
| `tags` | array of strings, or one comma-separated string | up to 500 characters when joined. `/yt-seo` writes them |
| `categoryId` | string | YouTube's category id. Defaults to `"22"`, People & Blogs. Others: `"27"` Education, `"28"` Science & Technology, `"26"` Howto & Style, `"24"` Entertainment, `"20"` Gaming, `"10"` Music |
| `madeForKids` | boolean | YouTube's made-for-kids declaration. Ask if the channel is aimed at children; otherwise `false` |
| `notifySubscribers` | boolean, default `true` | `false` uploads without sending the notification |
| `thumbnailUrl` | public URL of a JPEG or PNG | the channel must be phone-verified. Works on Shorts too |
| `containsSyntheticMedia` | boolean | adds YouTube's altered or synthetic content label. Leave it out and nothing is disclosed |

Write the keys exactly as shown. A missing `title` or `privacyStatus` is a
validation error, which is the good outcome: nothing uploads half-configured.

If the video contains realistic AI-generated or AI-altered footage (an AI
clone, a generated scene, a voice that is not the speaker's), send
`containsSyntheticMedia: true` and show it in the Step 5 block. If you cannot
tell whether it does, ask.

**Chapters** are part of the description. Paste the validated block from
`/yt-chapters` into `content`, starting at `00:00`. There is no chapters
field.

An example, a scheduled public video:

```json
{
  "content": "The exact prompt I use to turn one call transcript into a proposal.\nTemplate: https://example.com/proposal-template\n\n00:00 The five-hour version\n01:12 What the transcript needs\n04:40 The prompt\n08:05 Where it still gets it wrong",
  "mediaItems": [{ "url": "https://media.postzen.dev/.../episode-14.mp4" }],
  "platforms": [{
    "platform": "youtube",
    "accountId": "<_id from listAccounts>",
    "settings": {
      "title": "I cut proposal writing from 5 hours to 20 minutes",
      "privacyStatus": "public",
      "tags": ["proposal template", "freelance proposals", "client proposals"],
      "categoryId": "27",
      "madeForKids": false,
      "thumbnailUrl": "https://media.postzen.dev/.../episode-14-thumb.jpg"
    }
  }],
  "scheduledFor": "2026-10-08T16:00:00-04:00",
  "x-request-id": "yt-2026-10-08-proposals"
}
```

`x-request-id` is an idempotency key. Repeating a call with the same value
does not create a second video. It returns the original post under
`existingPost` with the message "Post already exists for this request id".
That makes it the only safe way to retry an upload you are unsure about.

## Step 4: pick exactly one mode

| mode | set | notes |
| --- | --- | --- |
| **draft** | `isDraft: true` | saved in PostZen, nothing goes to YouTube. `platforms` is optional. No confirmation needed |
| **now** | `publishNow: true` | uploads inside the request, at the `privacyStatus` you set |
| **schedule** | `scheduledFor: "<ISO 8601>"` | at least 60 seconds in the future. An offset (`-04:00`) or `Z` both work. Always write the offset for the user's timezone rather than converting to UTC in your head |
| **queue** | `queuedFromProfile: "<profileId>"`, optional `queueId` | PostZen claims the profile's next free slot and returns it as `scheduledFor`. The profile needs a queue with slots; `/yt-plan` sets those up |

Two modes in one call is an error. No mode at all is an error too. Never call
`getNextQueueSlot` and feed its answer back as `scheduledFor`; it is a
preview and reserves nothing. Use queue mode.

**What scheduling a public video actually does.** YouTube needs time to take
a file in, so PostZen starts the upload up to 15 minutes before the scheduled
time with the video set to private, and YouTube flips it to public at the
scheduled time. Tell the user this before they schedule, because it has
consequences:

- From the moment the early upload starts, the video is on YouTube and the
  post **cannot be edited or deleted in PostZen**. To change it or stop the
  release, the user goes to YouTube Studio. Disconnecting the channel does
  not stop it either.
- During that window the target reads `publishing` and has a
  `platformPostId` but no `platformPostUrl` yet.
- This applies to public videos scheduled more than 10 minutes ahead. A post
  scheduled closer than that uploads as public at its time and goes live when
  the upload finishes. Unlisted and private videos upload at the scheduled
  time.

So the last safe moment to change a scheduled public video in PostZen is
about 15 minutes before it goes out.

**When to post.** If the user has not chosen a time, offer
`getBestTimeToPost({ platform: "youtube", accountId })`. It returns `slots[]`
of `day_name`, `hour` (**UTC**), `avg_engagement` and `post_count`, ranked by
average engagement, from the channel's own last 366 days of videos. Convert
every hour to the user's timezone before you show it, and show `post_count`:
a slot built on one video can rank first. On YouTube, engagement here means
likes and comments. It knows nothing about watch time or when subscribers
are online, and YouTube Studio's own "when your viewers are on YouTube"
chart is the better source when the user can read it out. A channel with ten
videos of history gets a guess, and you should call it one.

Every time shown to the user carries a timezone.

## Step 5: the gate

Before `createPost` with `publishNow`, `scheduledFor` or `queuedFromProfile`,
show all of this and get an explicit yes in this conversation:

```
UPLOAD  ·  Channel Name (youtube)

title:       "I cut proposal writing from 5 hours to 20 minutes" (48 chars)
visibility:  public, subscribers notified
video:       episode-14.mp4, 700 MB, 1920x1080, 9:41
thumbnail:   episode-14-thumb.jpg, 1280x720
description: "The exact prompt I use to turn one call transcript..." (412 chars, 4 chapters)
tags:        proposal template, freelance proposals, client proposals
category:    27 Education  ·  not made for kids  ·  no AI label
when:        Thu Oct 8, 4:00 PM EDT (2026-10-08T16:00:00-04:00)
             uploads privately about 15 minutes earlier; locked in PostZen from then

Reply "yes" to schedule it, or tell me what to change.
```

"Looks good" about the script or the title earlier in the conversation is not
a yes to this. The yes is to this block, with this channel, this visibility
and this time. Drafts (`isDraft: true`) do not need it.

Be most careful with `publishNow` and `public` together. A public upload
notifies subscribers, and a video cannot be edited through PostZen once it is
out. If the user is unsure about anything, offer `unlisted` first: they can
watch it on YouTube, then switch it to public in Studio.

If the user wants to change something, change it and show the block again. Do
not send a version they have not seen.

## Step 6: verify

`createPost` returns `{ post, message }`. The `message` describes the mode
that was requested, not what YouTube did with the file. So:

1. Read `post.platforms[].status`. It is one of `draft`, `scheduled`,
   `pending`, `publishing`, `published`, `failed`, `canceled`.
2. If `failed`, read `post.platforms[].error` and tell the user the actual
   text. Do not retry blindly. If a retry makes sense (a transient network
   error, say), reuse the same `x-request-id`.
3. If `publishing`, the upload is in progress, or it is a scheduled public
   video waiting for its release time. Poll `getPost({ postId: post._id })`
   every minute or so for an upload that should be going live now, and tell
   the user what you are waiting on.
4. If `published`, take `platformPostId` (the YouTube video id) and
   `platformPostUrl` (the watch link) and give the user the link.
5. If `scheduled`, repeat the time back with its timezone and stop. Nothing
   to verify yet.

**Check for a `warning` on the target.** A thumbnail problem never fails the
upload. If YouTube refuses the image, usually because the channel is not
phone-verified, the video publishes anyway and the target carries a `warning`
that says why. Read it from `getPost`, tell the user, and send them to
YouTube Studio to add the thumbnail by hand. PostZen does not try again. For
a video that could be a Short, PostZen waits for YouTube to finish processing
before it sets the thumbnail, which can take up to about 20 minutes, so a
missing thumbnail in the first few minutes is not yet a failure.

A `402` with `freePostLimitExceeded` means the month's 20 are used. Say so,
save the post as a draft if the user wants, and leave the upgrade decision
to them.

## Step 7: log it

On `published` or `scheduled`, append one line to `~/.youtube-agent/log.md`.
`/yt-audit` reads it to match hook formulas to results and `/yt-plan` reads
it to avoid repeating a topic:

```
2026-10-08  VIDEO  Before and After  "I cut proposal writing from 5 hours to 20 minutes"  postzen:<post._id>  https://www.youtube.com/watch?v=XXXX
```

Date, `VIDEO` or `SHORT`, the hook formula if `/yt-script` named one, the
title, the PostZen post id, and the watch link if there is one yet. Create
the file if it does not exist. If `/yt-script` already logged this video when
the script was approved, add `postzen:<post._id>` and the link to that line
rather than writing a second one; one video, one line.

## Afterwards

- **Change a scheduled video:** `updatePost({ postId, ... })`. Same fields as
  create, every one optional, omitted fields keep their values. Works on
  drafts and on scheduled or queued posts that have not started uploading.
  Once the early upload has begun, or the video is published, PostZen
  refuses and the change is made in YouTube Studio.
- **Cancel a scheduled video:** `deletePost({ postId })`, under the same
  limits. Nothing PostZen does removes a video from YouTube.
- **See what is scheduled:** `listPosts({ platform: "youtube", accountId,
  status: "scheduled", sortBy: "scheduledFor" })`. It covers posts created
  in PostZen only.

## What this skill cannot do

Say so when asked rather than attempting a workaround. All of these are done
in YouTube Studio:

- Editing a published video: title, description, thumbnail, visibility.
  Repackaging an old video with `/yt-package` ends in a block the user pastes
  into Studio.
- Playlists, premieres and live streams.
- Captions and subtitle files, end screens and cards.
- Monetization settings.
- Community posts and image posts.
- Reading or replying to comments. `/yt-comment` drafts replies and the user
  posts them.
- Choosing whether a video counts as a Short.
- Checking resolution, aspect ratio or length before YouTube does.

## Cautions

- Uploading is a real, outward-facing action. Never call `createPost` with
  `publishNow: true`, a `scheduledFor`, or `queuedFromProfile` without the
  user's explicit yes to the exact title, channel, visibility and time in
  this conversation.
- Never invent `accountId` or `profileId` values. They come from
  `listAccounts` and `listProfiles` in this session.
- If a `createPost` call fails, report the actual error. A blind retry can
  upload the video twice if the first attempt landed; a retry with the same
  `x-request-id` cannot.
- The `message` is a mode label. `platforms[].status` is the truth.
- One video, one call. For a week of Shorts, `/yt-shorts` collects one
  confirmation that lists every one, then this skill sends them one at a time
  and verifies each.
