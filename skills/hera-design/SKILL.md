---
name: hera-design
description: Make a static visual in Hera and get it right, such as a poster, social post, ad, banner, thumbnail, product image or illustration, as an editable design or an image. Use when the person asks to design, create, make or mock up a still visual, wants variations of one, or wants an existing design changed. Covers the brief, references, variations, looking at the result, fixing it and exporting the file. Do not use for animation or video (use hera-video) or for many different items at once (use hera-batch).
---

# Design on a Hera canvas

Read `hera-start-here` first if you have not: it covers the connection, the money rules, uploads and brand kits.

## The rule

**Look at what was made before you say it is done.** A run can end `succeeded` with the wrong text, the wrong size, or nothing changed at all. The result of `hera_get_canvas_run` carries a picture of the cards. Check it against the brief.

## 1. Set up

1. The canvas: `hera_create_canvas`, or an existing one read with `hera_get_canvas`.
2. The brand, when there is one: apply the kit with `hera_update_canvas` before generating. Everything made on the canvas afterwards follows its colors, fonts and voice. A design places the kit's logo file itself; a generated image only takes it as a reference, so check the logo in the picture.
3. The person's material (product shots, a logo, a screenshot): upload it and add it with `hera_add_to_canvas`. Each becomes a card you can name in `references`.

## 2. Write the brief

Write the prompt as you would brief a designer. A brief that names these five things gets a usable first result far more often than a one-line request:

1. **Subject**: what it shows.
2. **Use**: where it will appear and for whom ("Instagram post announcing a sale to existing customers").
3. **Copy**: the exact words, in quotes. Say when there should be no text.
4. **Look**: style, mood, colors when there is no brand kit.
5. **Avoid**: what must not be there.

Do not restate what the settings already say (the size, the count).

## 3. Choose the settings

```json
{
  "canvas_id": "…",
  "prompt": "Instagram post announcing our autumn sale to existing customers. Headline: \"Up to 40% off\". Sub-line: \"This week only\". Feature the jacket from the product shot. Warm, premium, plenty of empty space. No discount badges.",
  "references": ["img-2"],
  "settings": { "type": "design", "aspect_ratio": "1:1", "variant_count": 3, "variety": "wide" }
}
```

- `type`: `design` makes a card the person can edit in Hera (text stays text). `image` makes a picture. Leave it out, or `auto`, to let Hera decide from the prompt.
- `aspect_ratio`: `1:1`, `4:5`, `9:16` or `16:9`. Leave it out to follow the prompt and the references.
- `variant_count`: 1 to 12 versions of this one request. `variety` says how different they are: `close`, `balanced` or `wide`. Use `wide` to explore, `close` to polish.
- `effort`: `fast`, `balance` or `smart`. `fast` is cheapest; `smart` is best. Use `fast` for a first look and when the person is exploring.
- `references`: the cards the request is about, by id or `img-N` label. A product shot to feature, a design to match, a card to change.

Settings are not remembered between calls. Send them every time.

Versions of one idea are one call with `variant_count`. Different ideas are separate calls: see `hera-batch`.

## 4. Follow the run and look

Call `hera_get_canvas_run` with the `run_id`. It waits for the run, so call it again at once until `done` is true. A run usually takes 1 to 10 minutes; a simple image or design can be quicker.

Then, in the same result:

- Look at the picture. Each tile's caption starts with a letter; `cards[].tile` maps the letter to the card.
- Read `reply` (what the canvas agent says it did) and `actions` (one entry per thing it tried; `failed` means it was not made or not changed, and `message` says why when Hera knows).
- A `question` means it stopped to ask. Ask the person, then answer in the same chat.

Check: Is the copy exactly right? Is anything cut off or overlapping? Does it show the referenced product? Is it the size asked for? Does it follow the brand?

To look at cards again later, or at cards from other runs, call `hera_view_cards` with up to 8 card ids.

## 5. Fix it in the same chat

Send only the change, with the run's `chat_id` and the card in `references`:

```json
{
  "canvas_id": "…",
  "chat_id": "…",
  "prompt": "Make the headline one line and move the logo to the bottom right.",
  "references": ["<card id>"]
}
```

The canvas agent remembers the chat, so do not repeat the brief. Then follow the run and look again.

Sending the same prompt again is a re-roll, not a fix. If the same defect survives a real change to the request, stop and tell the person what you tried.

## 6. Tidy up and hand over

- Group what is worth keeping: `hera_organize_canvas` with `sections: [{ "name": "Finals", "add_card_ids": [...] }]`, and `rename_cards` for clear names.
- Remove what the person turned down with `hera_remove_cards`, after saying which. It can be undone with `hera_restore_cards`.
- Give the person the `canvas_url` with every new generation, and each design's `edit_url` so they can change it themselves; when they are changing one design, its `edit_url` is the link to give. They can open both as they are; leave the canvas's sharing alone unless they ask for a link anyone can open.
- When they ask for the file: `hera_export_card`. An image comes back at once; a design is rendered to a full-size PNG, which can take up to a minute. Give them the `download_url`.

## What goes wrong

- **Reporting without looking.** The most common failure. `status: "succeeded"` is not the result.
- **Handing over `url` as the file.** A design's `url` is a preview still. The file is `hera_export_card`.
- **Changing a design in a new chat.** Without the `chat_id` the canvas agent has no memory of the brief.
- **Leaving `references` off an edit.** Name the card to change, so the canvas agent changes that card and does not have to guess which one you mean.
- **Text in a language the brief did not use.** Give the copy in quotes, in the language it must appear in.
