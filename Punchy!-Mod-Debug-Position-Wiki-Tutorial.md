### This guide explains how to activate the `debugPosition` feature in the Punchy mod and how to use its associated keybinds for in-game model tuning.

<img src="https://github.com/user-attachments/assets/2d80643a-bc2b-4c76-ba05-20c27e7b50e9" width="40%"/>


## 1. Activating Debug Position

The `debugPosition` feature allows mod developers and artists to finely tune the position, rotation, scale, and pivot points of items and arms directly within the game. It must be enabled to use the tuning keybinds.

### Using the In-Game Command (Recommended)

You can toggle or set the `debugPosition` state using a simple chat command.

1.  Open the chat in Minecraft (default key: `T`).
2.  Type one of the following commands:
    *   To **enable** `debugPosition`:
        ```
        /punchy debugposition true
        ```
    *   To **disable** `debugPosition`:
        ```
        /punchy debugposition false
        ```
    *   To **toggle** the current state of `debugPosition` (from true to false, or false to true):
        ```
        /punchy debugposition
        ```
3.  You will receive a chat message confirming the new state of Debug Position.

## 2. Using the Tuning Keybinds

Once `debugPosition` is active, a set of developer-only keybinds become active, allowing you to manipulate model transforms in real-time. These keybinds are categorized under "Punchy Tuning" in your Minecraft controls settings.

**Note:** Changes made via keybinds are not saved automatically. Remember to use the `Save Tuning` keybind regularly.

### Keybind Categories and Default Mappings

| Keybind Category    | Keybind Name                   | Default Key   | Description                                                                                                                                                                                                                                                                                                                                                                                                                         |
| :------------------ | :----------------------------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Navigation / Target Selection** | `Next Kind`                    | `INSERT`      | **Cycles to the next item `ToolKind`** (e.g., SWORD, AXE, PICKAXE). Only applies when `Target` is `ITEM_KIND`. You will need to hold an item of the desired kind to apply changes.                                                                                                                                                                                                                             |
|                     | `Previous Kind`                | `HOME`        | **Cycles to the previous item `ToolKind`**. Only applies when `Target` is `ITEM_KIND`.                                                                                                                                                                                                                                                                                                                                            |
|                     | `Toggle Target`                | `PAGE UP`     | **Cycles through the active tuning target:** <br>- `ITEM_KIND`: Adjusts all items of a specific category (e.g., all swords). <br>- `ITEM_SPECIFIC`: Adjusts a specific item by its ID (e.g., `minecraft:diamond_sword`). Auto-selects the item you are holding. <br>- `ITEM_GLOBAL`: Adjusts all items globally. <br>- `ARM`: Adjusts the player's arm model. <br>- `ARM_MESH`: Adjusts the arm mesh (the 3D model of the arm). |
|                     | `Toggle Hand`                  | `PAGE DOWN`   | **Toggles between adjusting the `MAIN_HAND` and `OFF_HAND`**.                                                                                                                                                                                                                                                                                                                                                                     |
| **Adjustment Mode / Axis Selection** | `Cycle Mode`                   | `DELETE`      | **Cycles through adjustment modes:** <br>- `TRANSLATE`: Modifies position (offsets). <br>- `ROTATE`: Modifies rotation. <br>- `SCALE`: Modifies size. <br>- `PIVOT`: Modifies the pivot point for transformations.                                                                                                                                                                                                 |
|                     | `Cycle Axis`                   | `END`         | **Cycles through the `X`, `Y`, `Z` axes** for `TRANSLATE`, `ROTATE`, and `PIVOT` modes.                                                                                                                                                                                                                                                                                                                                           |
| **Applying Adjustments** | `Increase Value`               | `UP ARROW`    | **Increases the selected value** (offset, rotation, scale, or pivot) along the current axis. <br>- Hold `Sprint` (default `Ctrl`) for 5x larger steps. <br>- Hold `Shift` for 0.2x smaller steps.                                                                                                                                                                                                                           |
|                     | `Decrease Value`               | `DOWN ARROW`  | **Decreases the selected value** (offset, rotation, scale, or pivot) along the current axis. <br>- Hold `Sprint` (default `Ctrl`) for 5x larger steps. <br>- Hold `Shift` for 0.2x smaller steps.                                                                                                                                                                                                                           |
| **Saving / Resetting** | `Save Tuning`                  | `F6`          | **Saves all current tuning settings** to your `config/punchy/punchy_tuning.json` file. These changes will persist across game sessions.                                                                                                                                                                                                                                                                                |
|                     | `Reset Current Target`         | `R`           | **Resets the adjustments for the currently selected target** (e.g., if `ITEM_KIND` and `SWORD` are selected, only swords will be reset).                                                                                                                                                                                                                                                                                        |

### Tips for Tuning

*   **Watch the in-game toast messages:** The mod provides small toast messages in the top left corner of the screen (similar to advancement pop-ups) that indicate the current tuning target, mode, axis, and the value of the last adjustment.
*   **Select items:** When tuning `ITEM_KIND` or `ITEM_SPECIFIC`, make sure you are holding the relevant item in the selected hand for auto-selection to work effectively.
*   **Experiment:** The best way to understand the effects of each parameter is to try them out!

Feel free to share your custom tuning profiles with others!