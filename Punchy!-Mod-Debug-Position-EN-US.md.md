[🇺🇸 English](Punchy!-Mod-Debug-Position-EN-US.md) | [🇧🇷 Português](Punchy!-Mod-Debug-Position-PT-BR.md) | [🇪🇸 Español](Punchy!-Mod-Debug-Position-ES-ES.md)

# Punchy debug position and tuning guide

This guide explains how to activate debug position and how to use the tuning keybinds to edit items and arms in game.

## 1. Enable debug position

Use the command below to toggle the mode.
`/punchy debugposition`

When debug position is off, tuning keys do nothing.

## 2. What you can edit

The tuning system has a context and a specificity.

Context targets:
* Item transforms
* Arm transforms
* Arm mesh transforms
* Proxy transforms for chest, fluid, and enchant particle

Specificity targets:
* Group by ToolKind
* Specific item id
* Global values

The overlay shows the current target, selection, hand, mode, and axis.

## 3. Default keybinds

These are the default bindings in the Punchy Tuning category. You can remap them in Minecraft controls.

Navigation:
* Toggle context: `INSERT`
* Toggle specificity: `PAGE UP`
* Cycle kind or type: `HOME`
* Toggle hand: `PAGE DOWN`

Adjustment mode:
* Cycle mode: `DELETE`
* Cycle axis: `END`
* Set axis directly: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Apply adjustments:
* Increase value: `UP ARROW`
* Decrease value: `DOWN ARROW`
* Hold `Sprint` for 5x step
* Hold `Shift` for 0.2x step

Save and reset:
* Save tuning: `F6`
* Reset current target: `R`
* Mirror current target: `F8`

## 4. Context behavior details

* `ITEM` context edits the item transforms.
* `ARM` context edits the arm transforms.
* `ARM MESH` edits only the Punchy arm mesh, it does not move the item.
* `CHEST PROXY`, `FLUID PROXY`, and `ENCHANT PROXY` edit the special in hand renders.

## 5. Specificity behavior

* `GROUP` applies to all items of a ToolKind.
* `SPECIFIC` applies to the exact item you are holding.
* `GLOBAL` applies to every item or arm.

In `ARM SPECIFIC` mode, pressing `HOME` changes the `armKind` for the held item. This lets a specific item use a different arm logic than its item kind.

## 6. Saving and exporting

`F6` saves your tuning to `config/punchy/punchy_tuning.json`.

It also writes `config/punchy/creator_tuning_helper.json`, which contains only `item` and `itemSpecific` changes from this session. That file is ready to paste into a resource pack compat file.

If you tuned arm mesh or proxy sections, copy those blocks from `punchy_tuning.json` into your compat JSON manually.

## 7. Tips

* Use `F3 + T` to reload resource packs after editing compat JSON.
* If pivot mode is selected, it only applies to item transforms, not arms or proxies.
* The HUD toast is your best reference for what you are editing.
