The CustomCursorMod allows you to change the in-game cursor using a set of png images and a json config file.

## Configuration
To configure CustomCursorMod, you need to create the following section in the `Nuterra.json` file:

```json
"CustomCursorMod": {
    "Folder": "Nuterra_Data/CustomCursor/HighVis_Black"
}
```

The `Folder` setting specifies the path to a directory (relative to TerraTech root dir) containing the cursor files. If the folder does not exist, or the setting is missing, the mod will be disabled.

### Cursor folders
The contents of the cursor folder must be as follows:
- default.png
- hover.png
- pressed.png
- painting.png
- hotspots.json

### Hotspots
In terms of cursors, a hotspot is the pixel coordinate (from top-left corner) that will be the clicking pixel for the cursor. The default cursors of TerraTech use the center pixel for this.
The hotspot configuration file should have the following contents (numbers of x and y coordinates are configurable as floats).

```json
{
    "Default": { "x": 6, "y": 0 },
    "Hover": { "x": 6, "y": 0 },
    "Pressed": { "x": 6, "y": 0 },
    "Painting": { "x": 0, "y": 43 },
}
```

