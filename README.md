# EditorScenesToolbar

A Unity Editor overlay toolbar that adds a **Scenes** dropdown button directly to the Scene View, allowing quick switching and management of scenes registered in Build Settings.

## Features

- Dropdown list of all scenes from Build Settings
- Open a scene in **Single** or **Additive** mode (hold `Shift` for additive)
- Unload a currently loaded scene with one click
- Works both in **Edit Mode** and **Play Mode**
- Integrated into the Scene View as a native Unity overlay

## Installation

1. Place `EditorScenesToolbar.cs` inside any `Editor/` folder in your Unity project.
2. Unity will automatically compile it as an Editor-only script.
3. No additional setup or packages required (requires Unity 2021.2+, which introduced `ToolbarOverlay`).

## Usage

1. Open the **Scene View** (`Window → General → Scene View`).
2. Click the **⋮** (overlay menu) icon in the top-right corner of the Scene View.
3. Enable **Scenes Toolbar** from the list of available overlays.
4. A **Scenes** button will appear in the Scene View toolbar.

### Dropdown actions

| Action | Result |
|---|---|
| Click a scene name | Opens the scene (replaces current scene in Edit Mode) |
| `Shift` + click a scene name | Opens the scene in **Additive** mode |
| Click a scene that is already loaded | **Unloads** the scene |

> Note: A scene cannot be unloaded if it is the only one currently loaded (`SceneManager.sceneCount > 1` is required).

## Requirements

- Unity **2021.2** or newer (`UnityEditor.Overlays` and `UnityEditor.Toolbars` namespaces)
- Scenes must be added to **Build Settings** (`File → Build Settings → Scenes In Build`)
