---
name: hera-batch
description: Make many things in Hera at once and keep track of them, such as one design in several sizes, a campaign set, a visual for each product in a list, or several different ideas to compare. Use when the person asks for more than two or three separate items, a set, a series, a batch, one for each of something, or every size of something. Covers confirming the count, sending the requests together, the limit on runs at a time, following every run, and reporting the set. Do not use for several versions of one idea (that is variant_count in hera-design) or for a single item.
---

# Run a batch in Hera

Read `hera-start-here` first if you have not: it covers the connection, the money rules, uploads and brand kits.

## The rule

**N independent items are N requests sent together, not one after another.** Each `hera_canvas_generate` call without `chat_id` opens its own chat on the canvas, and chats run side by side. Requests sent one at a time, each awaited before the next, take N times as long for the same result.

The one exception is a set whose items must match each other: the first is made and checked before the rest are sent, as the next section says.

## Versions or items?

- **Several versions of one idea** ("three takes on this poster"): one request with `settings.variant_count` (1 to 12). This is not a batch.
- **Different items** (five products, three sizes, four concepts): one request per item. This is a batch.

A size is an item: each aspect ratio is its own request. Sizes that must match follow the next section.

## A set that must match: one first, then the rest

When the items must look like one series (the same layout in every size, language or product), do not send them all at once. Each request runs in its own chat and cannot see a card another run is still making: told to "match the first one", the canvas agent answers that it is waiting, and the run ends `succeeded` with nothing made.

1. Make one item, the master. Look at it and fix it until it is right.
2. Then send the others together, each with the master's card id in `references` and a prompt that says what changes ("same layout as the referenced design; swap the pack shot for img-3 and the headline for …").

Items that only share a brand kit, not a layout, can all go at once.

## 1. Agree the list before spending

Write the list out and get a yes before sending anything:

> I will make 5 designs on the canvas "Autumn sale", one per product: jacket, boots, scarf, bag, hat. Each is one generation. Go ahead?

A batch spends the person's credits or allowance N times. Never start one on a guess.

## 2. Prepare once

One canvas for the set. Apply the brand kit with `hera_update_canvas`, and add the person's material with `hera_add_to_canvas`, before the first request: every run then starts from the same brand and the same cards.

## 3. Send the requests together

Send as many calls to `hera_canvas_generate` in one turn as your limit on runs at once allows (the number in its description; six for most accounts), each without `chat_id`, each with its own prompt and the same settings:

```json
{
  "canvas_id": "…",
  "prompt": "Product card for the JACKET from the product shot. Headline: \"Up to 40% off\". Warm, premium, plenty of empty space.",
  "references": ["img-1"],
  "settings": { "type": "design", "aspect_ratio": "1:1", "effort": "fast" }
}
```

Keep a table as the calls return: item, `run_id`, `chat_id`. It is your record of the batch: `hera_get_canvas` lists only the 10 most recent runs, with long requests cut short.

That limit counts your runs in progress across all canvases. A call past it is refused with `rate_limited`: **nothing was started**, and the error lists the runs in progress. For more items than the limit, send that many, follow them to the end, then send the next batch. A run you stopped following is still in progress and still holds its place until it ends; stop it with `hera_cancel_canvas_run` if its result is no longer wanted.

## 4. Follow every run

Call `hera_get_canvas_run` for each `run_id`. Each call waits for its run (30 seconds by default), so call them together, and call again for the ones whose `done` is still false. Give up on a run after 30 minutes from its start (2 hours for a run with `ai_clips` or effort `ultra`).

For each finished run:

- Look at its picture and check it against that item's prompt.
- Read `reply` and `actions`; a `failed` action means that item was not made. No cards and no actions means no card was made or changed: read `reply`. Send the request again only if it says the run is waiting for something that is now there; if it says the work is done, do not.
- A `question` means that chat is waiting for an answer. Ask the person once for all the questions, then answer each in its own `chat_id`.

Before you call a set consistent, look at it as a set: `hera_view_cards` with up to 8 card ids shows them side by side. Cards checked one at a time can each be right and still not match.

## 5. When something goes wrong

- **A call timed out or the connection dropped.** Send the same call again, unchanged, right away. If the run had started and is still in progress, that run comes back with `deduplicated: true` and nothing is made twice.
- **You are not sure what was sent.** Compare your table with `runs` in `hera_get_canvas` (the 10 most recent, each with the start of its request). Send only the items that are missing.
- **One item failed.** Fix that item in its own chat (`chat_id`, the card in `references`, only the change). Do not send the whole batch again.
- **`insufficient_credits`.** Stop the batch. Do not send the remaining items. Tell the person what was made and what was not.
- **The person changes their mind mid-batch.** `hera_cancel_canvas_run` stops a run; cards it already finished stay.

## 6. Tidy up and report

Group the set so the person finds it: `hera_organize_canvas` with one section per group, and `rename_cards` so each card is named for its item:

```json
{
  "canvas_id": "…",
  "sections": [{ "name": "Autumn sale 1:1", "add_card_ids": ["<id>", "<id>", "<id>"] }],
  "rename_cards": [{ "card_id": "<id>", "name": "Jacket 1:1" }]
}
```

Remove failed or rejected cards with `hera_remove_cards` after saying which.

Report the set as a table: item, result (made, needs a decision, failed and why), and the card's `edit_url` where it has one (designs and animations do; images do not). End with the `canvas_url`. Say plainly which items you looked at and which need the person's eye.

Export files only for what the person asks for, one `hera_export_card` per card and one at a time: a second export started while another is starting, or while three are rendering, is refused with `conflict`.
