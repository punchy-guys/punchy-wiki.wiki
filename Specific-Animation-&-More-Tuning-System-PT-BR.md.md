# Sistema de Animacoes Custom e Ajustes

Esta pagina explica como adicionar ou sobrescrever animacoes via resource pack e como apontar para elas usando `customAnimation`.

## Onde colocar os arquivos de animacao
O Punchy carrega animacoes destas pastas.

Primeira pessoa:
* Arquivo base do mod `assets/punchy/animations/player.animation.json`
* Overrides e novas animacoes no pack `assets/minecraft/punchy/animations/*.animation.json`

### Regras de merge
O Punchy sempre carrega os arquivos base primeiro. Depois ele carrega todos os outros arquivos encontrados e faz merge por nome de clip. Se um arquivo posterior tiver o mesmo nome, ele substitui o anterior. Assim voce pode criar arquivos pequenos com apenas os clips que quer trocar.

Recarregue com `F3 + T` depois de editar.

## Entradas de customAnimation
Voce pode definir `customAnimation` dentro de `item` ou `itemSpecific`. O sistema ignora maiusculas, espacos, hifens e underlines no campo `type`.

Tipos suportados e comportamento:
* `attack` usa combo em ordem `var_1`, `var_2`, `var_3`
* `mining` usa um unico clip via `name` ou `var_1`
* `useItem` usa um unico clip via `name` ou `var_1`
* `hand_in` toca ao trocar para o item
* `hand_out` toca ao trocar para fora
* `falling_on_ground` toca em loop ao cair em direcao ao chao
* `falling_on_water` toca em loop ao cair em direcao a agua, se nao existir usa `falling_on_ground`
* `inspect` toca quando o jogador usa a tecla de inspecao
* `triggerable` toca ao apertar uma tecla definida
* `idle` e usado apenas para modelos de item animados

Exemplo com varios tipos:
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2" },
        { "type": "mining", "name": "lantern_mining" },
        { "type": "useItem", "name": "lantern_use" },
        { "type": "hand_in", "name": "lantern_hand_in" },
        { "type": "hand_out", "name": "lantern_hand_out" },
        { "type": "falling_on_ground", "name": "lantern_fall_ground" },
        { "type": "falling_on_water", "name": "lantern_fall_water" },
        { "type": "inspect", "name": "lantern_inspect" },
        { "type": "triggerable", "name": "lantern_trigger", "key": "G" }
      ]
    }
  }
}
```

Detalhes importantes:
* `useItem` e o unico tipo valido para uso. O antigo `use` nao funciona.
* Se o nome do clip nao existir, o Punchy usa o padrao.
* Apenas a primeira entrada de cada tipo e usada, exceto `triggerable` que escolhe pela tecla.

## Dual handed por mao (sufixos) ou sem diferenciar a mao
Esta regra vale para qualquer tipo (attack, mining, useItem, hand_in/out, falling_*, inspect, triggerable, etc).

Como funciona:
* Se existir `nome_left` ou `nome_right`, o Punchy ignora `nome` e escolhe a animacao pela mao que disparou.
* Se nao existir nenhum sufixo, o Punchy usa `nome` normalmente.
* Se a animacao escolhida tiver o efeito `dual_handed`, ela roda com as duas maos (independente da mao que disparou).

Exemplos:
* `mining_use_foward_left`/`mining_use_foward_right` substituem `mining_use_foward`.
* Somente `use_crossbow` + `dual_handed` = mesma animacao para qualquer mao.

## Teclas para triggerable
`triggerable` aceita o campo `key`. O resolvedor aceita varios formatos e normaliza removendo espacos, hifens e underlines.

Exemplos validos:
* `G`, `H`, `1`, `0`
* `F1` ate `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Se houver varias entradas triggerable, o Punchy usa a primeira que bate com a tecla. Se nao houver `key`, ele usa a primeira entrada.

## Hold on last frame
A animacao pode usar `loop` com o valor `hold_on_last_frame` para congelar no ultimo frame. Isso e util para acoes de manter, como escudo.

Exemplo:
```json
{
  "animations": {
    "shield_hold": {
      "loop": "hold_on_last_frame",
      "bones": {}
    }
  }
}
```

## Efeitos e timeline
O Punchy le efeitos dos campos `effects`, `effect`, `events`, `event` e tambem de `timeline`. Voce pode usar string unica, array ou objeto. Em uma string, varios efeitos podem ser separados por ponto e virgula.

Efeitos uteis:
* `dual_handed` permite animar as duas maos
* `disable_tuning` desativa tuning do item durante o clip
* `disable_arm_tuning` desativa tuning do braco durante o clip
* `start_mesh_animation`, `loadstart`, `load_start` ajudam no controle da animacao de uso
* `left_switch_item_<id>` e `right_switch_item_<id>` trocam o item renderizado
* `hide_left_switch_item` e `hide_right_switch_item` escondem o item
* `hide_item` esconde a off hand durante clips dual handed

Exemplo de timeline:
```json
{
  "animations": {
    "swap_demo": {
      "timeline": {
        "0.2": "right_switch_item_minecraft:torch",
        "0.7": "hide_right_switch_item"
      }
    }
  }
}
```

## Sound effects
Voce pode tocar sons via `sound_effects`.

Exemplo:
```json
{
  "animations": {
    "charge": {
      "sound_effects": {
        "0.0": "load_bow",
        "0.6": { "effect": "pancada_chaves" }
      }
    }
  }
}
```

Regras de som:
* O Punchy procura em `assets/punchy/sounds/animationssounds/<nome>.ogg`.
* Se voce adicionar um nome novo, inclua `assets/punchy/sounds.json` no pack para registrar o evento.