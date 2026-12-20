---
name: save-to-tinoto
description: Save an itinerary planned in the conversation to the traveller's Tinoto account as a trip, with a link to open it. Use when someone says "save this to Tinoto", "add this trip to my app", "put this in Tinoto" or agrees to save a plan.
---

# Save a trip to Tinoto

## Before saving

Save only after the traveller has seen the plan and said to save it. If the plan is still changing, finish it first.

## Save

Call `create_trip` once with:

- `title`: short and specific ("Lisbon food weekend").
- `destinations` in order, and `main_location` (the main city, used to find places on the map).
- `start_date` and `end_date` (YYYY-MM-DD) when the traveller gave dates. Without dates the trip is saved undated; say so.
- `overview`: two or three sentences.
- `days`: each day number with its stops in order. Each stop: `name` as on a map, `area`, `category` (food, nature, activity, stay, transport or sight), `time_of_day`, and `start_time`, `duration`, `notes`, `estimated_cost` when known. Leave `lat` and `lng` out unless certain; Tinoto finds each place.

Limits: 30 days, 12 stops a day, 60 stops in all. For a longer plan, save the first part and offer to add the rest with `add_to_day`.

## After saving

- Give the link from the result: "Open it in Tinoto".
- If `not_found_on_map` lists stops, name them and offer to add them with a more precise name or area using `add_to_day`.
- Mention once that the traveller can undo it ("undo that"): for 10 minutes with `undo_last_change`, or for 24 hours with `undo_change`.
- If the result says the connection is read-only, tell the traveller to allow changes for Claude in Tinoto (Profile → Connected assistants) and try again.

Never save the same plan twice. If the traveller asks again, use the trip already saved.
