1. Enable holograms module
2. Goto to minecraft\meteor-client\holograms\{server} folder
3. Example hologram:
```json
{
  "x": {hologram cordinate x},
  "y": {hologram cordinate y},
  "z": {hologram cordinate z},
  "text": "Durablitity",
  "world": "{not used value}",
  "dimension": "Overworld",
  "color": {
    "r": 255,
    "g": 255,
    "b": 0,
    "a": 255
  },
  "max_render_distance": 16,
  "item_id": 0,
  "scale": 1,
  "item_scale": 2,
  "distanceScaling": true,
  "other_holograms": [
    {
      "x": -150,
      "y": 0,
      "z": 0,
      "text": "12",
      "world": "oldfrog.org",
      "dimension": "Overworld",
      "color": {
        "r": 0,
        "g": 255,
        "b": 0,
        "a": 255
      },
      "max_render_distance": 16,
      "item_id": 0,
      "scale": 1,
      "item_scale": 2,
      "distanceScaling": false
    },
	{
      "x": -120,
      "y": 27,
      "z": 0,
      "text": "",
      "world": "oldfrog.org",
      "dimension": "Overworld",
      "color": {
        "r": 0,
        "g": 255,
        "b": 0,
        "a": 255
      },
      "max_render_distance": 16,
      "item_id": 806,
      "scale": 1,
      "item_scale": 2,
      "distanceScaling": false
    }
  ]
}
```