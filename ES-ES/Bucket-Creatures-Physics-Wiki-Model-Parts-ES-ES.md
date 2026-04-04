<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-ES-ES">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-ES-ES">➡️</a></td>
</tr>
</table>
</div>

Esta guía explica cómo hacer que la física funcione correctamente para las criaturas tipo cubo en el canal actual de Punchy.

Estado actual del código:
- Axolotl: usa `BedrockAxolPhysicsStateMachine` y requiere detección del modelo axolotl.
- Pez globo: utiliza `BedrockPufferPhysicsStateMachine` y requiere detección del modelo de globo.
- Otras criaturas: aún no tienen una máquina de estados dedicada (necesita implementación).

## 1. Definiciones (JSON)

En `model_parts_items/definitions/<your_model>.json`, establezca:

```json
{
  "physicsFeedback": true
}
```

Compatibilidad clave aceptada por el analizador:
-  `physicsFeedback`  (recommended)
- `fallingFeedBack` (heredado)
- `fallingFeedback` (heredado)

Nota:
- Para el ajolote, se requiere `physicsFeedback: true` para aplicar la física.
- En el caso del pez globo, la detección está actualmente vinculada al modelo de pez globo resuelto, pero se mantiene `physicsFeedback: true` para mantener la coherencia en el futuro.

## 2. Estructura ósea - Ajolote

Nombres esperados (distingue entre mayúsculas y minúsculas):
-`fish`
-`head`
-`top_gills`
-`left_gills`
-`right_gills`
-`body`
-`legs_front`
-`legs_rear`
-`leg1`
-`leg2`
-`leg4`
-`leg5`
-`tail`

Contrato importante:
- `head` debe ser el padre de la estructura de branquias/cabeza visual para evitar la deriva.
- `body` debe ser el padre de la estructura principal del torso y las piernas.
- `leg1` / `leg2` / `leg4` / `leg5` son los brazos/piernas utilizadas para la postura elevada durante caídas altas.
- `tail` no debería recibir física aislada agresiva; debe seguir al cuerpo a través de la jerarquía.

## 3. Estructura ósea - Pez globo

Nombres base esperados para la detección de peces globo:
- `fish` (raíz del cuerpo del pez)
-`body`
- `left_fin` o `fin_left`
- `right_fin` o `fin_right`

Recomendado:
- Utilice `fish` como raíz del globo (cuerpo + aletas + partes extra como niños).
- Mantenga las aletas en huesos separados para que puedan recibir retroalimentación al estilo "pequeño brazo".

## 4. Jerarquía correcta (evite "huesos sueltos")

Regla práctica:
- Todo lo que necesita “pegarse” debe ser hijo del hueso que se mueve.

Ejemplos:
- Ajolote: las branquias deben ser hijas de `head`.
- Ajolote: las patas y la cola deben seguir `body`/la cadena del cuerpo.
- Pez globo: las aletas deben ser hijas de la cadena de peces (`fish` / `body`) según tu geografía.

Si un niño parece congelado mientras el padre se mueve:
- verifique el padre en `.geo.json`
- comprueba si estás animando un hueso paralelo en lugar del padre real

## 5. Separar criatura vs cubo

El cubo no debe heredar la física de la criatura.

Mejores prácticas:
- Los huesos del cubo deben usar sus propios nombres (`bucket`, `water`, `handle`, etc.).
- Los huesos de las criaturas deben permanecer separados (`fish`, `head`, `body`, `legs`, etc.).
- En `bone_textures`, declara los huesos de criatura y los huesos de cubo por separado.

## 6. Lista de verificación de depuración rápida

1. `definitions` tiene `physicsFeedback: true`.
2. El elemento se resuelve según esta definición (elemento correcto/CMD).
3. Los nombres de los huesos coinciden exactamente al 100% (el caso importa).
4. La jerarquía es correcta (hijos adjuntos al padre correcto).
5. El hueso que deseas mover en realidad tiene cubos o hijos con cubos renderizados.
6. No hay ningún conflicto con `disable_physics_bones` en la animación activa.
7. Para ajolote: confirme que `head` / `body` / `legs` existen en la geografía actual.
8. Para pez globo: confirme `fish` + `body` + aletas detectables.

## 7. Comportamiento esperado por criatura

Ajolote:
- Comentarios de salto/caída/aterrizaje.
- Los brazos se elevan gradualmente durante las caídas altas.
- La reacción de la cámara y el comportamiento de caminata están integrados en la máquina de estados.

Pez globo:
- Más comentarios "gelatinosos/rebotantes".
- Las aletas responden como extremidades.
- La reacción de salto/caída/aterrizaje y cámara/caminata se manejan en la máquina de estados.