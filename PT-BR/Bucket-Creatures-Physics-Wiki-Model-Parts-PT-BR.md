<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-PT-BR">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-PT-BR">➡️</a></td>
</tr>
</table>
</div>

# Bucket Creatures Physics Wiki (Model Parts)

Este guia explica como fazer a física funcionar corretamente para criaturas em balde no pipeline atual do Punchy.

Estado atual do código:
- Axolotl: usa `BedrockAxolPhysicsStateMachine` e exige detecção de modelo axol.
- Pufferfish: usa `BedrockPufferPhysicsStateMachine` e exige detecção de modelo puffer.
- Outras criaturas: não têm state machine dedicada ainda (precisa implementar).

## 1. Definitions (JSON)

No arquivo `model_parts_items/definitions/<seu_modelo>.json`, configure:

```json
{
  "physicsFeedback": true
}
```

Compatibilidade de chave (aceitas no parser):
- `physicsFeedback` (recomendado)
- `fallingFeedBack` (legacy)
- `fallingFeedback` (legacy)

Observação:
- Para axolotl, `physicsFeedback: true` é obrigatório para aplicar física.
- Para puffer, hoje a detecção está ligada ao modelo puffer resolvido, mas mantenha `physicsFeedback: true` por consistência futura.

## 2. Estrutura de Bones - Axolotl

Nomes esperados (case-sensitive):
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

Contrato importante:
- `head` deve ser pai de gills/cabeça visual para evitar drift.
- `body` deve ser pai da estrutura principal do tronco e pernas.
- `leg1/leg2/leg4/leg5` são os bracinhos/pernas usados no levantamento em queda alta.
- `tail` não recebe física isolada agressiva; deve acompanhar o corpo via hierarquia.

## 3. Estrutura de Bones - Pufferfish

Nomes-base esperados para detecção de puffer:
- `fish` (root do corpo do peixe)
- `body`
- `left_fin` ou `fin_left`
- `right_fin` ou `fin_right`

Recomendado:
- Fazer `fish` como root do puffer (corpo + fins + extras como filhos).
- Fins separados em bones próprios para receber feedback tipo “bracinho”.

## 4. Hierarquia correta (evitar “bone solto”)

Regra prática:
- Tudo que precisa “grudar” deve ser filho do bone que move.

Exemplos:
- Axolotl: gills filhos de `head`.
- Axolotl: pernas e cauda devem acompanhar `body`/cadeia corporal.
- Puffer: fins filhos da cadeia do peixe (`fish`/`body`) conforme seu geo.

Se um filho parecer parado enquanto o pai move:
- verifique parent no `.geo.json`
- verifique se você não está animando um bone paralelo em vez do pai real

## 5. Separar criatura x balde

O balde não deve herdar a física da criatura.

Boas práticas:
- Bones do balde com nomes próprios (`bucket`, `water`, `handle`, etc.).
- Bones da criatura separados (`fish/head/body/legs...`).
- Em `bone_textures`, declare ossos da criatura e do balde separadamente.

## 6. Checklist rápido de debug

1. `definitions` está com `physicsFeedback: true`.
2. Item resolve para este definition (item/cmd corretos).
3. Nomes dos bones batem 100% (maiúscula/minúscula importa).
4. Hierarquia está correta (filhos presos ao pai certo).
5. O bone que você quer mover realmente tem cubes ou filhos com cubes renderizados.
6. Não existe conflito com `disable_physics_bones` na animação ativa.
7. Para axolotl: confirmar que `head/body/legs` existem no geo atual.
8. Para puffer: confirmar `fish + body + fins` detectáveis.