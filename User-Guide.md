
---

## 📄 **Página 3: User-Guide.md**

```markdown
# 📖 User Guide

## Interface Overview
┌─────────────────────────────────────────────────────────────┐
│ Menu Bar [File] [Tools] [Help] │
├─────────────────────────────────────────────────────────────┤
│ Toolbar [New] [Open] [Save] | [Clone] [Delete] | [Validate]│
├───────────────────┬─────────────────────────────────────────┤
│ │ │
│ SKILLS LIST │ EDITOR TABS │
│ ┌───────────┐ │ ┌─────┬─────┬──────┬────────┬──────┐ │
│ │ Search: │ │ │Basic│Sets │Tables│Effects │Cond.│ │
│ ├───────────┤ │ └─────┴─────┴──────┴────────┴──────┘ │
│ │ ID │ Name │ │ │
│ │ 400│Trib.│ │ ┌─────────────────────────────────┐ │
│ │ 401│Judge│ │ │ Skill Editor Panel │ │
│ │ 402│Arres│ │ │ │ │
│ │ ...│... │ │ │ │ │
│ └───────────┘ │ │ │ │
│ │ │ │ │
│ │ └─────────────────────────────────┘ │
│ │ │
│ │ [💾 Save Changes] │
└───────────────────┴─────────────────────────────────────────┘

## Left Panel - Skills List

- **Search Box**: Real-time filtering by skill ID or name
- **Skill Table**: Displays ID, Name, Levels, and Enchant Groups
- **Color Highlighting**: Skills with enchant groups appear with **blue background**

## Right Panel - Editor Tabs

### Tab 1: Basic Attributes

| Field | Description | Example |
|-------|-------------|---------|
| Skill ID | Unique identifier (read-only) | `400` |
| Name | Skill display name | `"Tribunal"` |
| Levels | Number of skill levels | `10` |
| Enchant Group 1 | First enchant configuration | `"2"` |
| Enchant Group 2 | Second enchant configuration | `"2"` |
| Enchant Group 3 | Third enchant configuration | `""` |
| Enchant Group 4 | Fourth enchant configuration | `""` |

### Tab 2: Sets

Manage `<set>` tags (skill properties):

**Common Set Names:**
| Name | Description | Example |
|------|-------------|---------|
| `icon` | Skill icon path | `"icon.skill0400"` |
| `operateType` | Operation type (`A1`, `A2`, `P`, `T`) | `"A2"` |
| `targetType` | Target type (`ONE`, `SELF`, `AURA`) | `"ONE"` |
| `mpConsume` | MP cost | `"52"` |
| `hpConsume` | HP cost | `"0"` |
| `castRange` | Casting range | `"40"` |
| `reuseDelay` | Cooldown in milliseconds | `"4000"` |
| `power` | Base power (can reference table) | `"#power"` |

**Operations:**
- **Add Set**: Click "Add Set", enter name and value
- **Edit Set**: Select a row and click "Edit"
- **Remove Set**: Select a row and click "Remove"

### Tab 3: Tables

Manage `<table>` tags with level-based values:

- Values are **space-separated**
- Number of values must match the skill's `levels` attribute

**Example:**
```xml
<table name="#power">924 1054 1146 1240 1337 1437 1538 1639 1741 1841</table>

<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(15, 17, 21); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span>Toolbar Functions</span></h2><div class="ds-scroll-area _1210dd7 c03cafe9" style="z-index: 0; --ds-scroll-area-gutters-disappear-delay: 1s; position: relative; overflow-x: auto; scrollbar-width: none; color: rgb(15, 17, 21); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #e5e5e5; --scrollbar-hover: #d4d4d4; pointer-events: none; z-index: 1000; display: block; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 368px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; display: block; top: 354px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -360px; width: 10px;"></div></div>
Button | Function | Description
-- | -- | --
New | Create Skill | Creates a new skill with next available ID
Open | Load XML | Opens a skill XML file
Save | Save XML | Saves current skills to XML file
Clone | Clone Skill | Duplicates the selected skill
Delete | Delete Skill | Removes the selected skill
Validate | Validate | Checks all skills for errors
Export | Export CSV | Exports skill data to CSV file

</div><!--EndFragment-->
</body>
</html>

Status Bar
The status bar at the bottom shows:
Current operation status
Confirmation messages
Error notifications