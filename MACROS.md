# Priest Healing Macros for WoW Classic Hardcore

This document provides a highly efficient mouseover macro for Priest healers in WoW Classic Hardcore.

## Combined Flash Heal and Greater Heal Mouseover Macro

This macro allows you to cast **Flash Heal** by default and **Greater Heal** when holding the **Shift** modifier. It prioritizes your mouseover target, then your current target, and finally yourself.

### The Macro

```lua
#showtooltip
/cast [mod:shift, @mouseover, help, nodead][mod:shift, help, nodead][mod:shift, @player] Greater Heal; [@mouseover, help, nodead][help, nodead][@player] Flash Heal
```

### Breakdown of Logic

1.  **`#showtooltip`**: Automatically updates the icon and tooltip based on whether you are holding Shift.
2.  **`mod:shift`**: Checks if the Shift key is held down.
3.  **`@mouseover, help, nodead`**: Casts on the unit under your cursor if they are friendly and alive.
4.  **`help, nodead`**: If no mouseover, casts on your current target if they are friendly and alive.
5.  **`@player`**: If no mouseover or friendly target, casts on yourself.
6.  **`;`**: Separates the Shift-modifier spells from the default spells.

### Why use this in Hardcore?

*   **Reaction Speed**: Mouseover macros eliminate the need to click individual raid frames, saving precious milliseconds that can prevent a death.
*   **Mana Management**: Having easy access to both a fast heal (Flash Heal) and an efficient heal (Greater Heal) on the same keybind helps you make better split-second decisions about mana usage.
*   **Focus**: Allows you to keep an enemy targeted (e.g., for Shackling or Mind Control) while still healing your party via mouseover.
