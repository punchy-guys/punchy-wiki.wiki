[🇺🇸 English](Punchy!-Resource-Pack-Compatibility-Guide-EN-US.md) | [🇧🇷 Português](Punchy!-Resource-Pack-Compatibility-Guide-PT-BR.md) | [🇪🇸 Español](Punchy!-Resource-Pack-Compatibility-Guide-ES-ES.md)

# Guia de Compatibilidade para Resource Packs

Como criar ajustes de itens e bracos que so funcionam quando o Punchy esta ativo.

O Punchy permite enviar dados de tuning dentro do resource pack. Tudo ativa e desativa junto do pack, entao voce pode corrigir itens flutuando, bracos desalinhados e casos especiais sem mexer no config do mod.

## Onde colocar os arquivos de compatibilidade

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

## Ordem de carregamento e camadas

O Punchy aplica os ajustes nesta ordem:
1. Padroes do mod
2. Config local `config/punchy/punchy_tuning.json`
3. Todos os arquivos de compatibilidade do resource pack

Dentro de cada arquivo, a ordem de sobreposicao e:
1. `globalItem` e `globalArm`
2. grupos em `item`
3. `itemSpecific`

As camadas mais recentes sobrescrevem as anteriores.

## Fluxo rapido com o tuning in game

Voce nao precisa escrever JSON na mao.
1. Ative o modo debug com `/punchy debugposition`.
2. Use os atalhos de tuning para mover itens e bracos em tempo real.
3. Pressione `F6` para salvar.
4. Copie de `config/punchy/creator_tuning_helper.json` para o seu arquivo de compatibilidade.

Importante: `creator_tuning_helper.json` so exporta `item` e `itemSpecific`. Se voce ajustar `armMesh` ou os proxies, copie esses blocos de `config/punchy/punchy_tuning.json`.

## Visao geral do JSON

Chaves principais disponiveis:
* `customGroups` para alias
* `globalItem` e `globalArm`
* `item` para ajustes de grupo
* `itemSpecific` para ajustes por item
* `armMesh` para a malha do braco do Punchy
* `chestProxy`, `fluidProxy`, `enchantParticleProxy` para renders especiais

### Custom groups

Use `customGroups` para criar alias e reutilizar no bloco `item`.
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

Aplica para todos os itens de um `ToolKind` ou de um custom group.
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

Aplica somente para um id de item.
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

### Arm mesh

Move apenas a malha do braco do Punchy, sem mover o item.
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

## Referencia de campos de pose

`transforms`, `armTransforms` e os proxies usam esta estrutura.

Transform do item:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` pode ser usado por lado

Transform do braco:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` e ignorado para braco

Transform do proxy:
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`

## Physics

Voce pode definir physics no grupo ou no item especifico. O valor pode ser:
* string como `FULL_PENDULUM`
* objeto com `name` e campos de ajuste
* lista de objetos, o Punchy usa o primeiro valido

Campos de physics:
* `name` com `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`

## ToolKind

Lista de item kinds para `item` e `itemSpecific.kind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `CHEST`, `TORCH`, `LANTERN`,
`FLOWER_PENDULUM`, `CREATURE_BUCKET`, `MINECART`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`,
`CARPET`, `BED`, `BOW`, `ARROW`, `CROSSBOW`, `SPYGLASS`, `FLINT`, `FOOD`, `SHUBBA_DUCK`,
`MACE`, `SPEAR`, `TRIDENT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`

Lista de arm kinds para `armKind`:
`AXE`, `PICKAXE`, `HOE`, `SWORD`, `SHOVEL`, `SHIELD`, `BLOCK`, `BLOCK_DOUBLE`, `FOOD`, `BOW`,
`BOW_DOUBLE`, `CROSSBOW`, `CROSSBOW_DOUBLE`, `SHUBBA_DUCK`, `MACE`, `SPEAR`, `TRIDENT`,
`TORCH`, `LANTERN`, `BOAT`, `BUTTON_PLATE`, `TRAPDOOR`, `CARPET`, `BED`, `ARROW`, `SPYGLASS`,
`FLINT`, `FISHING_ROD`, `REDSTONE`, `INGREDIENT`, `MINECART`, `CREATURE_BUCKET`,
`FLOWER_PENDULUM`

## Notas finais

* `armKind` permite usar logica de braco diferente do item.
* `armTransforms` move o braco e o item acompanha.
* Use `F3 + T` para recarregar o resource pack depois de editar JSON.
* Animacoes custom ficam no bloco `customAnimation` e estao no guia de animacoes.
* `customGroups` pode ser definido em qualquer arquivo de compat e usado em outro.
