# Tinoto for Claude

Plan trips in Claude that already know how you travel, then keep them in [Tinoto](https://tinoto.life), the personalised travel app for the web, iPhone and Android.

## What it does

The plugin adds three skills that teach Claude to use the [Tinoto connector](https://tinoto.life/mcp):

- **Plan a trip** (`plan-trip`): reads your Tinoto travel profile (pace, travel styles, diet, home city), your trip templates and the places you've saved, adds tips from Tinoto creators, and builds a day-by-day itinerary that follows the same pace rules as Jarawa, Tinoto's own assistant. Nothing is saved until you say so.
- **Save it to Tinoto** (`save-to-tinoto`): saves the plan as a trip, finds every stop on the map, and gives you a link to open it in the app.
- **Refine it** (`refine-trip`): add, change, move, reorder or remove stops; add, rename or remove days; edit notes; change dates; rename, copy, archive or remove a trip; and undo a change or restore something you removed.

## Setup

The first time Claude uses Tinoto you sign in to Tinoto and choose what Claude may do:

- **Read**: your trips, profile, templates, saved places and creator tips.
- **Read and change**: also save trips and change stops, days, notes and dates.
- **Read, change and remove**: also remove stops, days, notes and trips.

You can change this, or disconnect, at any time in Tinoto under **Profile → Connected assistants**.

## Safe to try

Claude asks before removing anything. Anything removed goes to a trash in Tinoto for 30 days and can be restored, and any single change can be undone for 24 hours.

## What the plugin connects to

The plugin contains only instructions (skills) and one connector reference. It runs no code on your computer, and the only service it talks to is the Tinoto connector at `https://mcp.tinoto.life`, run by Tinoto Pty Ltd, using your own Tinoto sign-in. It sends no data anywhere else.

## Privacy

Claude never sees passport, visa or licence numbers, dates of birth, documents, expenses, payments or booking references. Your travel party (children's ages), allergies and religious dietary needs are shared only if you switch that on when you connect. See the [Tinoto privacy policy](https://tinoto.life/privacy).

## Try it

- "Plan 4 relaxed days in Lisbon in March using my Tinoto preferences."
- "Use my foodie weekend template for Melbourne."
- "Save this to Tinoto."
- "On my Bali trip, move the cliff sunset to day 5."
- "Show me what you changed today and undo the last change."

## Support

[hello@tinoto.life](mailto:hello@tinoto.life) · [tinoto.life](https://tinoto.life) · [How the connector works](https://tinoto.life/mcp)

Released under the MIT License (see `LICENSE`).
