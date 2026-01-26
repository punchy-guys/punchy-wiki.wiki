<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-PT-BR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guia de Compatibilidade para Resource Packs

Este guia mostra como colocar ajustes do Punchy dentro do resource pack. O pack ativa e desativa junto, entao voce corrige itens e bracos sem mexer no config do mod.

## Onde colocar os arquivos
Dentro do seu resource pack:
```
seu-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <qualquer_nome>.json
```
O Punchy carrega todos os JSON dentro de `assets/minecraft/punchy/compat/`.

## Ordem de carregamento
O Punchy aplica os ajustes nesta ordem:
1. Padroes do mod
2. Config local `config/punchy/punchy_tuning.json`
3. Compat do resource pack

Dentro de cada arquivo, a ordem e:
1. `globalItem` e `globalArm`
2. `item`
3. `itemSpecific`

As camadas mais recentes sobrescrevem as anteriores.

## Fluxo rapido com o tuning
1. Use `/punchy debugposition`.
2. Ajuste itens e bracos com os atalhos.
3. Pressione `F6` para salvar.
4. Copie de `config/punchy/creator_tuning_helper.json` para o compat.

Nota
`creator_tuning_helper.json` so exporta `item` e `itemSpecific`.
Se voce editou `armMesh`, copie do `config/punchy/punchy_tuning.json`.

## Visao geral do JSON
Chaves principais:
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Custom groups
Crie alias para usar em `item`.
```json
{
  "customGroups": [
    {
      "name": "adagas",
      "items": [
        "bettercombat:iron_dagger",
        "bettercombat:gold_dagger"
      ]
    }
  ]
}
```

### Global
```json
{
  "globalItem": {
    "right": { "offY": -0.02 },
    "left": { "offY": -0.02 }
  },
  "globalArm": {
    "right": { "rotZ": 2.0 },
    "left": { "rotZ": -2.0 }
  }
}
```

### Grupo
Aplica para um ToolKind ou um custom group.
```json
{
  "item": {
    "SWORD": {
      "transforms": {
        "right": { "offY": -0.05, "rotZ": 8.0 },
        "left":  { "offY": -0.05, "rotZ": -8.0 }
      },
      "armTransforms": {
        "right": { "offX": 0.06 },
        "left":  { "offX": -0.06 }
      },
      "physics": {
        "name": "FORWARD_PENDULUM",
        "limitDeg": 25.0,
        "speed": 1.0
      }
    },
    "adagas": {
      "transforms": {
        "right": { "scale": 0.9 }
      }
    }
  }
}
```

### Item especifico
Aplica para um item.
```json
{
  "itemSpecific": {
    "minecraft:diamond_sword": {
      "kind": "SWORD",
      "armKind": "TRIDENT",
      "transforms": {
        "right": { "offY": -0.1 }
      },
      "armTransforms": {
        "right": { "rotZ": 35.0 }
      }
    }
  }
}
```

### Mao vazia
Usado quando a mao esta vazia.
```json
{
  "emptyHand": {
    "armTransforms": {
      "right": { "rotZ": 3.0 },
      "left": { "rotZ": -3.0 }
    },
    "customAnimation": [
      { "type": "attack", "var_1": "punch_air_1", "var_2": "punch_air_2" }
    ]
  }
}
```

### Arm mesh
Move apenas a malha do braco do Punchy. O item nao se move.
```json
{
  "armMesh": {
    "global": {
      "right": { "offX": 0.02 },
      "left": { "offX": -0.02 }
    }
  }
}
```

## Campos de pose
`transforms` e `armTransforms` usam estes campos.

Transform do item
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` pode ser por lado

Transform do braco
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` e ignorado para braco

## Physics
Voce pode definir physics no grupo ou no item.
O valor pode ser:
* String como `FULL_PENDULUM`
* Objeto com `name` e campos
* Lista de objetos. O Punchy usa o primeiro valido

Campos de physics
* `name` com `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

Notas
* `limitDegUp` e `limitDegDown` limitam o pitch para cima e para baixo.
* `handSpace: true` aplica o pendulo antes das rotacoes do item.
* `enableCreaturePhysics: false` desativa o movimento em buckets com criatura.

## Listas de ToolKind
Regras de blocos
* Blocos full cube sempre usam `FULL_BLOCK`.
* Outros blocos podem virar `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS` ou `FUNCTIONAL_BLOCKS` se a tag vanilla bater.
* Se nada bater, o Punchy usa `BLOCK`.

Item kinds para `item` e `itemSpecific.kind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Arm kinds para `armKind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Notas finais
* `armKind` permite usar logica de braco diferente do item.
* `armTransforms` move o braco e o item acompanha.
* Use `F3 + T` para recarregar o resource pack depois de editar JSON.
* Animacoes custom ficam em `customAnimation` no guia de animacoes.
* `customGroups` pode ser definido em qualquer compat e usado em outro.
