[KeyCode]: https://docs.unity3d.com/ScriptReference/KeyCode.html

# Configuration
The mod is configured by editting values in `Nuterra_Data/nuterra.json`. When adding values to the configuration, they need to be put inside the `MaritariaMod` section. Example of a `nuterra.json` containing a few settings for this mod:
```json
{
  "MaritariaMod": {
    "DrillKey": "Alpha1",
    "MobileSolarPanels": true,
  },
}
```
**Config keys are case insensitive**

# Keybindings
Key | Type | Description
--- | --- | ---
DrillKey | [KeyCode] | Key to manually fire all drills
HammerKey | [KeyCode] | Key to manually fire all hammers
ScoopKey | [KeyCode] | Key to manually activate all scoops
PlasmaKey | [KeyCode] | Key to manually fire all plasma cutters
SawKey | [KeyCode] | Key to manually activate all saws
MagnetToggleKey | [KeyCode] | Key to toggle magnets on/off
ProductionToggleKey | [KeyCode] | Key to toggle SCU and scrappers on/off


# Mobile solar panels
When enabled, allows for solar panels to be used on techs. As a balance mechanic you can only use solar panels while standing still. Though the balance mechanics can be fully customized.

Key | Type | Description
--- | --- | ---
MobileSolarPanels | [Boolean] | When set to `true` enabled mobile solar panels feature
MobileSolarVelocityThreshold | [Number] | Mobile solar panels will be disabled if the tech is moving faster than this value
MobileSolarMultiplier | [Number] | The penalty/bonus given to the output of mobile solar panels (applied as: `output * MobileSolarMultiplier`)

# First person mode
The first person camera is used by placing a GSO cockpit block on your tech and pressing the keybind while driving the tech. First person mode is disabled when pressing the keybind again, the tech is destroyed or if the build beam is activated.

Key | Type | Description
--- | --- | ---
FirstPersonKey | [KeyCode] | Toggles first person mode (requires cockpit block)

# Misc
Key | Type | Description
--- | --- | ---
TurnDayKey | [KeyCode] | When pressed, makes it day
TurnNightKey | [KeyCode] | When pressed, makes it night
SuicideKey | [KeyCode] | When pressed, self-destructs all cabs on tech