# Overview
Status Bars come in 3 parts:
- The json for registration
- The Renderer 
- The Logic

The json is your typical datapack json file whilst the renderer and logic must be registered with java through the API.

# JSON
This is an example datapack file. The status bar must me located under the `status_bar` folder.
`data/custom_hotbar_datapack/status_bar/custom.json`
```
{
  "before": [
    "minecraft:armor"
  ],
  "after": [
    "minecraft:health"
  ],
  "replace": "minecraft:hunger",
  "texture": "custom_hotbar_datapack:textures/gui/custom_hunger.png",
  "position": "LEFT",
  "direction" : "L2R",
  "renderer": "customhunger:hunger_renderer",
  "logic": "hotbarapi:default"
}
```
