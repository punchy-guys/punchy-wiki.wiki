<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-EN-US">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-EN-US">➡️</a></td>
</tr>
</table>
</div>

This guide explains how to make physics work correctly for bucket creatures in the current Punchy pipeline.

Current code status:
- Axolotl: uses `BedrockAxolPhysicsStateMachine` and requires axolotl model detection.
- Pufferfish: uses `BedrockPufferPhysicsStateMachine` and requires puffer model detection.
- Other creatures: do not have a dedicated state machine yet (needs implementation).

## 1. Definitions (JSON)

In `model_parts_items/definitions/<your_model>.json`, set:

```json
{
  "physicsFeedback": true
}
```

Key compatibility accepted by the parser:
- `physicsFeedback` (recommended)
- `fallingFeedBack` (legacy)
- `fallingFeedback` (legacy)

Note:
- For axolotl, `physicsFeedback: true` is required to apply physics.
- For pufferfish, detection is currently tied to the resolved puffer model, but keep `physicsFeedback: true` for future consistency.

## 2. Bone Structure - Axolotl

Expected names (case-sensitive):
- `fish`
- `head`
- `top_gills`
- `left_gills`
- `right_gills`
- `body`
- `legs_front`
- `legs_rear`
- `leg1`
- `leg2`
- `leg4`
- `leg5`
- `tail`

Important contract:
- `head` must be the parent of the gills / visual head structure to avoid drift.
- `body` must be the parent of the main torso and leg structure.
- `leg1` / `leg2` / `leg4` / `leg5` are the arms/legs used for the raised pose during high falls.
- `tail` should not receive aggressive isolated physics; it should follow the body through hierarchy.

## 3. Bone Structure - Pufferfish

Expected base names for puffer detection:
- `fish` (root of the fish body)
- `body`
- `left_fin` or `fin_left`
- `right_fin` or `fin_right`

Recommended:
- Use `fish` as the root of the puffer (body + fins + extra parts as children).
- Keep fins in separate bones so they can receive "little arm" style feedback.

## 4. Correct Hierarchy (avoid "loose bones")

Practical rule:
- Everything that needs to "stick" must be a child of the bone that moves.

Examples:
- Axolotl: gills should be children of `head`.
- Axolotl: legs and tail should follow `body` / the body chain.
- Pufferfish: fins should be children of the fish chain (`fish` / `body`) according to your geo.

If a child looks frozen while the parent moves:
- check the parent in the `.geo.json`
- check whether you are animating a parallel bone instead of the real parent

## 5. Separate Creature vs Bucket

The bucket must not inherit the creature's physics.

Best practices:
- Bucket bones should use their own names (`bucket`, `water`, `handle`, etc.).
- Creature bones should stay separate (`fish`, `head`, `body`, `legs`, etc.).
- In `bone_textures`, declare creature bones and bucket bones separately.

## 6. Quick Debug Checklist

1. `definitions` has `physicsFeedback: true`.
2. The item resolves to this definition (correct item / CMD).
3. Bone names match 100% exactly (case matters).
4. The hierarchy is correct (children attached to the right parent).
5. The bone you want to move actually has cubes or children with rendered cubes.
6. There is no conflict with `disable_physics_bones` in the active animation.
7. For axolotl: confirm that `head` / `body` / `legs` exist in the current geo.
8. For pufferfish: confirm detectable `fish` + `body` + fins.

## 7. Expected Behavior Per Creature

Axolotl:
- Jump / fall / landing feedback.
- Arms raise gradually during high falls.
- Camera reaction and walk behavior are integrated in the state machine.

Pufferfish:
- More "jelly-like / bouncy" feedback.
- Fins respond like limbs.
- Jump / fall / landing and camera / walk reaction are handled in the state machine.
