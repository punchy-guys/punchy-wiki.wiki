# Bahasa Indonesia: Punchy!-Mod-Debug-Position

(Translated content for Bahasa Indonesia)

<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-EN-US">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-EN-US">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Punchy debug position and tuning guide

This page shows how to enable debug position and how to adjust items and arms in game.

## 1. Turn on debug position
Run this command in chat:
```
/punchy debugposition
```
If debug position is off, the tuning keys do nothing.

## 2. What you can e dit
You can edit three contexts:
* Item transforms
* Arm transforms
* Arm mesh transforms

You can also pick the specificity:
* Group by ToolKind
* Specific item id
* Global values

The on screen text shows the current target, hand, mode, and axis.

## 3. Default keybinds
You can change these in Controls under Punchy Tuning.

Navigation
* Toggle context: `INSERT`
* Toggle specificity: `PAGE UP`
* Cycle kind or type: `HOME`
* Toggle hand: `PAGE DOWN`

Adjustment mode
* Cycle mode: `DELETE`
* Cycle axis: `END`
* Set axis directly: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Apply changes
* Increase value: `UP ARROW`
* Decrease value: `DOWN ARROW`
* Hold Sprint for 5x step
* Hold Shift for 0.2x step

Save and reset
* Save tuning: `F6`
* Reset current target: `R`
* Mirror current target: `F8`

## 4. How the contexts work
* ITEM moves the item.
* ARM moves the arm and the item follows.
* ARM MESH moves only the Punchy arm mesh and does not move the item.

## 5. How specificity works
* GROUP applies to a whole ToolKind or custom group.
* SPECIFIC applies only to the item you are holding.
* GLOBAL applies to everything.

In ARM SPECIFIC mode, pressing `HOME` changes the armKind for the held item.

## 6. Save and export
Press `F6` to save into:
`config/punchy/punchy_tuning.json`

Punchy also creates:
`config/punchy/creator_tuning_helper.json`

That helper file includes only `item` and `itemSpecific` changes. You can paste it into a resource pack compat file.

If you edited arm mesh, copy those parts from `punchy_tuning.json`.

## 7. Tips
* Use `F3 + T` to reload resource packs after editing JSON.
* Pivot mode only affects item transforms.
* The on screen text is the best way to confirm what you are editing.
