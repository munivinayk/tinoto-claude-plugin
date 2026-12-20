---
expect:
  trip_id: /^[0-9a-f-]+$/
  day: number
  name: string
---
{"message":"Added {{input.name}} to day {{input.day}}. Open it in Tinoto: https://tinoto.life/itinerary/{{input.trip_id}}","undo_until":"in 10 minutes"}
