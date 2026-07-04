# Narrative Sync — Per-Customer Product Storytelling

A dynamically-personalized product-copy prototype built for Landmark Group.

## The problem

One "best-fit" product description gets written for every customer, even though a 23-year-old buying a party dress and a 45-year-old buying the same dress for a wedding want completely different things emphasized. Generic copy converts worse than copy that feels written for you.

## What this does

Same product, same real facts (name, price, material — these never change), but the narrative copy regenerates live via a real OpenAI call depending on which of 5 customer-profile presets is selected (budget-conscious, wedding-season, monsoon-practical, luxury/gifting, fitness). Switch profiles and watch the story change in front of you, grounded only in the product's real attributes — never inventing specs.

## Run it

Single self-contained HTML file, no build step, no server. Needs an OpenAI API key pasted into the in-page key panel (stored only in your browser's local storage, sent only to OpenAI's API).

```
open index.html
```

Get a key at [platform.openai.com](https://platform.openai.com).

## Status

Prototype / concept demo built with synthetic product data ahead of a Landmark Group scoping call. Not connected to the real product catalog.
