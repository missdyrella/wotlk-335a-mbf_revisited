# Minimap Button Frame Revisited (v3.2)

A World of Warcraft **3.3.5a (WotLK)** addon that collects minimap buttons into a single movable, customizable frame.

**Maintained by:** Dyrella  
**Repository:** https://github.com/missdyrella/wotlk-335a-mbf_revisited  
**Based on:** Minimap Button Frame Enhanced (v3.1) by Angelouss, which itself updated the original Minimap Button Frame:  
- Original Curse Link: http://wow.curse.com/downloads/wow-addons/details/minimap-button-frame.aspx

---

## Changes in Revisited v3.2
- **Fixed Alphabetical Sorting:** Now reads `dataObject.label` (ignoring live `.text` values like BugSack error counts or Questie quest status) and strips common wrapper prefixes/suffixes (`LibDBIcon10_`, `FuBarPlugin`, `MinimapButton`, `ButtonFrame`, etc.).
- **Consistent Sort Modes:** Cached sort keys in `sortChildren()` so both **Alphabetical** and **Blizzard First / Last** modes sort identically.
- **Updated Minimap Button Controls:** Left-click opens the configuration window, Right-click shows/hides the frame, and Shift + Right-click opens the rearrange menu.
- **Rebrand:** Renamed to **Minimap Button Frame Revisited** by Dyrella.

---

## Installation
1. Download or clone the repository:
   ```bash
   git clone https://github.com/missdyrella/wotlk-335a-mbf_revisited.git
   ```
2. Extract/copy the `Minimap_Button_Frame_Revisited` folder into your `<WoW_dir>\Interface\AddOns\` directory.
3. Restart WoW (or run `/reload` if updating).

---

## Minimap Button Controls
- **Left-click:** Open the configuration screen
- **Right-click:** Show / hide the frame and all collected buttons
- **Shift + Right-click:** Open the rearrange menu
- **Right-click and drag:** Move the minimap button anywhere

---

## Slash Commands
| Command | Description |
| --- | --- |
| `/mbf` | Opens the options / command line help |
| `/mbf add [button]` | Adds a non-gathered button (uses the button under the cursor if omitted) |
| `/mbf remove [button]` | Removes a gathered button (uses the button under the cursor if omitted) |
| `/mbf show` | Shows the main MBF frame |
| `/mbf hide` | Hides the main MBF frame |
| `/mbf info` | Prints debug info about the frame under the cursor |
| `/mbf config` | Opens the configuration screen |
| `/mbf help` | Displays command help |

---

## Known Incompatibilities / Bugs
- **MetaMap:** Continually resets its button position, making it incompatible with MBF.
- **SexyMap:** Turn off all minimap icon control for best results.
- **Unnamed buttons:** MBF cannot collect minimap buttons that do not have a Lua frame name (e.g., *Enchantrix*, *onRaid*, *Critline*).