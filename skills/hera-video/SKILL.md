---
name: hera-video
description: Make a motion-graphics video in Hera, such as an animated ad, product launch clip, explainer, social video or logo animation, or bring a design to motion, with a storyboard first when it has several scenes. Use when the person asks for a video, an animation, motion graphics, a reel, a Hera template remixed, or to animate a design or image they have. Covers the brief, duration and format, storyboards, checking the result, changing it and exporting the MP4. Do not use for still designs (use hera-design) or for many separate videos at once (use hera-batch).
---

# Make a video in Hera

Read `hera-start-here` first if you have not: it covers the connection, the money rules, uploads and brand kits.

In Hera a video is an **animation card** on a canvas.

## The rules

1. **An animation has no video file until it is exported.** The card's `url` is one still frame. The MP4 comes from `hera_export_card`, and only when the person asks for the file.
2. **Check the whole video, at several moments.** The picture in a run's result shows an animation as one frame, which is one line of its copy. `hera_view_cards` with the animation card alone shows it at up to 8 moments from start to end: read every tile against the brief before you say the video is right. You see how it looks at those moments, not its motion or its sound: say so, and give the person the `edit_url` to watch it.

## 1. Set up

As for a design: a canvas, the brand kit applied with `hera_update_canvas`, and the person's material (logo, product shots, screenshots, video clips) uploaded and added with `hera_add_to_canvas`. Only images and videos can be put on a canvas; an audio file cannot.

## 2. Write the brief

Say what the video is for, then what happens, in order. A good brief has:

1. **Purpose and audience**: "15-second launch teaser for our scheduling app, for LinkedIn".
2. **The message**: the one thing the viewer should remember.
3. **Copy**: the exact words on screen, in quotes, in the order they appear.
4. **What to show**: the product shots or screens to feature, named in `references`.
5. **Look and pace**: calm and premium, fast and punchy, and so on.

Leave the length and the format to the settings.

## 3. Choose the settings

```json
{
  "canvas_id": "…",
  "prompt": "15-second launch teaser for our scheduling app, for LinkedIn. Message: booking a meeting takes one click. On screen, in order: \"Scheduling, solved.\" then \"One link. One click.\" then the logo. Feature the app screenshot. Calm, premium, confident pace.",
  "references": ["img-1", "img-2"],
  "settings": {
    "type": "animation",
    "aspect_ratio": "16:9",
    "animation": { "duration_seconds": 15 }
  }
}
```

- `type`: `animation`.
- `aspect_ratio`: `16:9` for web and YouTube, `9:16` for Reels, Shorts and TikTok, `1:1` or `4:5` for feeds.
- `animation.duration_seconds`: 1 to 120. Leave it out to let Hera pick a length. It sets the length of a new animation only; an edit keeps the card's own length.
- `animation.audio`: `{ "music": true, "voiceover": false }`, on paid plans. Leave it out and audio is added only when the prompt asks for it.
- `animation.ai_clips`: `true` asks Hera for new AI video clips of real things (a product, a person, a hand, liquid, fabric) placed in the animation. Use it when the video needs real footage, not only motion graphics. It adds clips where real things can move, and may make none when nothing suits a clip, every attempt fails or there is no time left. Leaving it out makes no new clips, except that a remix of a Hera template whose film has clips (`ai_clips_by_default` on its card, `ai_clips` from `hera_add_template`) gets them on a paid plan: tell the person the cost before that run, and send `{type: "animation", animation: {ai_clips: false}}` if they don't want them. An edit keeps the clips the animation already has. It is for paid plans: `ai_clips.available` in `hera_get_account` says whether this account has it. Each clip takes minutes and costs credits for each second of clip (`ai_clips.credits_per_second` in `hera_get_account`), and the run can take up to 2 hours, so keep following it past 30 minutes. Offer it to the person when real footage would help, and tell them the cost. Turn it on only when they agree; never turn it on by yourself.
- `effort`: `fast`, `balance` or `smart`. Use `smart` for the version the person will publish.
- `variant_count`: each variant is a whole video. Ask before making more than one or two.

## 4. A storyboard first, for more than one scene

For a video with several scenes, agree the scenes as stills before animating. Stills are quick to make and to change.

```json
{
  "canvas_id": "…",
  "prompt": "<the script, scene by scene>",
  "settings": { "type": "storyboard", "aspect_ratio": "16:9", "storyboard": { "scene_count": 5 } }
}
```

The scenes land together in a storyboard section (1 to 20 scenes). Show the person, change scenes in the same chat until they agree, then ask for the animation in the same chat: `type: "animation"`, the same `chat_id`, and the storyboard's scene cards in `references`, in order.

## 5. Animate something that exists

To bring a design or an image to motion, name it in `references` and say how it should move:

```json
{
  "canvas_id": "…",
  "prompt": "Animate this poster: the headline slides in, the product settles into place, the price pops last.",
  "references": ["<design card id>"],
  "settings": { "type": "animation", "animation": { "duration_seconds": 8 } }
}
```

If the person wants real things to move in it (a product in use, a hand, liquid, fabric), offer AI Clips (`animation.ai_clips`, see step 3) and ask before you turn it on.

### A Hera template

A template is a film made by the Hera team, named by its key (for example "masyda"). Put it on the canvas with `hera_add_template`, then call `hera_canvas_generate` with the card it returns in `references` and the person's brief as the prompt: their brand, product and copy in the template's motion.

Only Hera has the template itself. Without Hera's tools, stop and say how to connect, as `hera-start-here` says; never rebuild the film from its preview.

## 6. Follow the run and check

Call `hera_get_canvas_run`. It waits for the run (30 seconds per call by default), so call it again at once until `done` is true. An animation usually takes 1 to 10 minutes, and one at effort `smart` often takes longer. Give up only after 30 minutes from its start (2 hours for a run with `ai_clips` or effort `ultra`) and give the person the `canvas_url`; the run goes on, and still counts toward your limit of runs in progress, until it ends or you stop it with `hera_cancel_canvas_run`.

When it has ended:

- Call `hera_view_cards` with the animation card alone. The picture shows the video at several moments, in time order, each tile captioned with its time; `preview.tiles` gives each moment's `seconds` and, when the animation names what is on screen around then, a `label`. Check each line of copy letter by letter, the order, the opening, the end card, the logo and the referenced material.
- If a line is cut off or half drawn in a tile, that moment may be mid-transition: look again with `at_seconds`, for example `[4.2, 4.8]`, before calling it a defect.
- Read `reply` and `actions`. An action with `status: "failed"` means the animation was not made or not changed; its `message` says why when Hera knows.
- A `question` means the canvas agent stopped to ask. Ask the person and answer in the same chat.
- `cards_generating` above 0 means a card is still being made after the run ended. Look again with `hera_view_cards` in a minute.

Tell the person what you checked (the moments you saw) and what you did not (the motion, the pacing, the sound), and give them the `edit_url`.

## 7. Change it in the same chat

Send only the change, with the `chat_id` and the animation card in `references`:

```json
{
  "canvas_id": "…",
  "chat_id": "…",
  "prompt": "Slow the first scene down and hold the logo for the last two seconds.",
  "references": ["<animation card id>"]
}
```

Then check `actions` in the run's result to confirm the edit landed, and look at the card again with `hera_view_cards`.

## 8. Export, when the person asks for the file

1. `hera_export_card` with the `canvas_id` and the animation's `card_id`. It answers one of two ways:
   - `status: "rendering"` with an `export_id`: a render was started. Go to step 2.
   - `status: "ready"` with a `download_url`: the card's current version was already exported with these settings. Skip to step 3.
2. `hera_get_export` with the same `canvas_id` and `card_id`, and that `export_id`. It waits for the render, so call it again while `done` is false. A render takes 1 to 5 minutes; give up after 15. The link is not at the top of this result: it is the `download_url` of the entry in `exports` whose `export_id` is yours, once that entry's `status` is `ready`.
3. Give the person that `download_url` (it expires after 24 hours; a later `hera_get_export` returns a fresh one).

The default is an MP4 at 1080p and 30 fps. Pass `format`, `resolution` or `fps` only when the person asks for something else. WebM, GIF, ProRes, other resolutions and 60 fps depend on their plan, a 4K export costs 10 credits, and the free plan adds a watermark.

`hera_export_card` answers `conflict` in three cases, and none of them started a render: a run is still changing the card (wait for the run), another export is being started for the account (call again in a few seconds), or three exports are already rendering (wait for one with `hera_get_export`). So start exports one at a time, never several together. An export made before the card last changed is marked `outdated`; export again.

## What goes wrong

- **Giving the person the card's `url` as "the video".** It is a still. Give the `edit_url` to watch it, or export it.
- **Calling a video checked from the run's picture.** That is one frame. Look at its moments with `hera_view_cards`.
- **Saying the motion is good.** You saw stills.
- **Exporting every draft.** Renders take minutes. Export the version the person approved.
- **Asking for a new length on an edit.** An edit keeps the card's length. For a different length, make a new animation.
