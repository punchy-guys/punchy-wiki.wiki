### This guide explains how to activate the `debugPosition` feature in the Punchy mod and how to use its associated keybinds for in-game model tuning.

<img src="https://github.com/user-attachments/assets/16906447-9fa9-4023-b472-4c501ed0337d" width="40%"/>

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

### Navigation & Context Logic

The system uses a "Context" and "Specificity" model for navigation:

*   **Context:** Determines *what* object you are editing: the **ITEM** held in your hand or the **ARM** holding it.
*   **Specificity:** Determines *how broadly* your changes apply:
    *   **KIND (Group):** Applies to all items of that type (e.g., "All Swords", "All Axes").
    *   **SPECIFIC:** Applies *only* to the exact item ID you are holding (e.g., `minecraft:diamond_sword` only).
    *   **GLOBAL:** Applies to *everything* (e.g., moves every single item or every single arm).

### Keybind Categories and Default Mappings

| Keybind Category    | Keybind Name                   | Default Key   | Description                                                                                                                                                                                                                                                                                                                                                                                                                         |
| :------------------ | :----------------------------- | :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Navigation**      | `Toggle Context`               | `INSERT`      | **Switches between ITEM and ARM context.** <br>Example: If you are editing `ITEM_KIND` (Sword Group), pressing `Insert` switches to `ARM_KIND` (Arm settings for Sword Group).                                                                                                                                                                                                                                                        |
|                     | `Toggle Specificity`           | `PAGE UP`     | **Cycles through specificity levels:** <br>`KIND` (Group) -> `SPECIFIC` (Item ID) -> `GLOBAL`. <br>*(Note: In Arm context, includes `ARM_MESH` for the 3D model mesh itself)*.                                                                                                                                                                                                                                                      |
|                     | `Cycle Kind / Type`            | `HOME`        | **Cycles through available Tool Kinds** (e.g., SWORD -> AXE -> PICKAXE). <br>**Special Function in `ARM_SPECIFIC` Mode:** Changes the *Arm Kind* associated with the specific item you are holding. For example, you can make a specific sword use the "Axe" arm positioning logic by cycling to "AXE" while holding it.                                                                                                            |
|                     | `Toggle Hand`                  | `PAGE DOWN`   | **Toggles between adjusting the `MAIN_HAND` and `OFF_HAND`**.                                                                                                                                                                                                                                                                                                                                                                     |
| **Adjustment Mode** | `Cycle Mode`                   | `DELETE`      | **Cycles through adjustment modes:** <br>- `TRANSLATE`: Modifies position (offsets). <br>- `ROTATE`: Modifies rotation. <br>- `SCALE`: Modifies size. <br>- `PIVOT`: Modifies the pivot point for transformations.                                                                                                                                                                                                 |
|                     | `Cycle Axis`                   | `END`         | **Cycles through the `X`, `Y`, `Z` axes** for `TRANSLATE`, `ROTATE`, and `PIVOT` modes.                                                                                                                                                                                                                                                                                                                                           |
|                     | `Direct Axis Selection`        | `NumPad 4,5,6`| Directly selects X (4), Y (5), or Z (6) axis.                                                                                                                                                                                                                                                                                                                                                                                       |
| **Applying Adjustments** | `Increase Value`               | `UP ARROW`    | **Increases the selected value** (offset, rotation, scale, or pivot) along the current axis. <br>- Hold `Sprint` (default `Ctrl`) for 5x larger steps. <br>- Hold `Shift` for 0.2x smaller steps.                                                                                                                                                                                                                           |
|                     | `Decrease Value`               | `DOWN ARROW`  | **Decreases the selected value** (offset, rotation, scale, or pivot) along the current axis. <br>- Hold `Sprint` (default `Ctrl`) for 5x larger steps. <br>- Hold `Shift` for 0.2x smaller steps.                                                                                                                                                                                                                           |
| **Saving / Resetting** | `Save Tuning`                  | `F6`          | **Saves your session changes.** <br>1. Updates your local `config/punchy/punchy_tuning.json`. <br>2. **Crucially**, it generates `config/punchy/creator_tuning_helper.json`. This file contains *only* the Item and Item Specific changes made in the current session, formatted perfectly for copy-pasting into a Resource Pack compat file.                                                                                                                                                                                                                                                                                |
|                     | `Reset Current Target`         | `R`           | **Resets the adjustments for the currently selected target only.**                                                                                                                                                                                                                                                                                        |

### Workflow Example

1.  **Enter Debug Mode:** `/punchy debugposition true`
2.  **Select Target:** Hold the item you want to edit (e.g., a Sword).
3.  **Adjust Item Group:**
    *   Target is `ITEM_KIND` (default).
    *   Use `Delete` to pick `TRANSLATE` or `ROTATE`.
    *   Use Arrows to move the item group.
4.  **Adjust Specific Item:**
    *   Press `Page Up` to switch to `ITEM_SPECIFIC`.
    *   Move the specific item.
5.  **Adjust Arm for that Item:**
    *   Press `Insert` to switch context to `ARM_SPECIFIC` (or `ARM_KIND`).
    *   Move the arm. The item will follow the arm naturally.
6.  **Save:** Press `F6`.
7.  **Export:** Check `config/punchy/creator_tuning_helper.json` to get your clean changes to put in your Resource Pack.

### Tips for Tuning

*   **Watch the Toast Messages:** The mod provides pop-up messages indicating exactly what you are editing (e.g., "Tuning item-specific [minecraft:diamond_sword | MAIN]").
*   **Arm Inheritance:** When you edit an Arm Group or Specific Arm, the item "sticks" to it. This makes positioning much easier you don't need to re align the item after moving the arm.
*   **Creator Helper:** Always use the `creator_tuning_helper.json` if you are making a Resource Pack. It saves you from cleaning up the main config file manually.