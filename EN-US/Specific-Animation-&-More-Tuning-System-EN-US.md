<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-EN-US">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-EN-US">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br># Sistema de Animacoes Custom e Ajustes

Esta pagina mostra como adicionar ou substituir animacoes via resource pack e como chamar usando `customAnimation` e outras definicoes no compat JSON.

## Arquivos de animacao
O Punchy carrega:

Primeira pessoa
* Arquivo base `assets/punchy/animations/player.animation.json`
* Arquivos do pack `assets/minecraft/punchy/animations/*.animation.json`

Regras de merge
O Punchy carrega o base primeiro. Depois carrega todos os arquivos do pack e faz merge por nome do clip. Se existir o mesmo nome, o ultimo substitui.

Recarregue com `F3 + T` depois de editar.

## Usando o bbmodel do Punchy
Este e o fluxo simples. Voce vai receber o bbmodel e o animation JSON default do Punchy.

Downloads
```
https://github.com/punchy-mod/punchy-wiki/blob/main/player.animation.json
https://github.com/punchy-mod/punchy-wiki/blob/main/punchy-player.geo.bbmodel
```

Notas do bbmodel
* `right_arm` e `left_arm` sao os bones principais que controlam os bracos do personagem no jogo e executam as animacoes.
* Dentro deles ficam `itemgrip_right` e `itemgrip_left`, que servem para prender os itens e aplicar as animacoes neles.
* Esses bones enviam para os meshes dos bracos e dos itens as informacoes de posicao, rotacao e escala.
* Os cubos 3D do arquivo bbmodel servem apenas como guia visual e nao sao usados dentro do jogo.

1. Abra o bbmodel do Punchy no Blockbench.
2. Edite ou crie suas animacoes.
3. Exporte para `.animation.json`.
4. Coloque em `assets/minecraft/punchy/animations/` no pack.
5. Use o nome do clip em `customAnimation` ou em `default_animations`.
6. Recarregue com `F3 + T`.

Notas
* Mantenha os mesmos nomes de ossos.
* Se o clip ja existir, seu arquivo substitui.

## Entradas de customAnimation
Voce pode usar `customAnimation` em `item`, `itemSpecific` ou `emptyHand`.
O campo `type` nao liga para maiusculas e ignora espacos, hifens e underlines.

Tipos suportados
* `attack` usa combo `var_1`, `var_2`, `var_3`
  * Opcional `critical_hit` para critico
* `mining` usa `name` ou `var_1` (versao legada)
* `mining_v2` usa `start`, `looping` e `end` para fases da animacao
* `useItem` usa `name` ou `var_1`
* `eating` usa `start`, `looping` e `end` (opcional `skip_blend_in`: true/false)
* `drinking` usa `start`, `looping` e `end` (opcional `skip_blend_in`: true/false)
* `spear_charge` usa `stage_1`, `stage_2`, e `stage_3`
* `hand_in` e `hand_out` tocam na troca de item
* `falling_on_ground` toca em loop caindo no chao
* `falling_on_water` toca em loop caindo na agua, volta para ground se faltar
* `inspect` toca na tecla de inspecao
* `triggerable` toca em tecla custom
* `idle` e para item animado

Exemplo
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
        { "type": "mining_v2", "start": "lantern_mine_start", "looping": "lantern_mine_loop", "end": "lantern_mine_end" },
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

Notas
* `useItem` e o unico tipo valido de uso. `use` nao funciona.
* `loop_speed_max` e `loop_speed_ramp` so valem para clips em loop.
* Se o clip nao existir, o Punchy usa o padrao.
* So a primeira entrada de cada tipo e usada, exceto `triggerable` que casa pela tecla.
* Para item renomeado em `itemSpecific`, use `renamed` e uma chave unica com sufixo, por exemplo `minecraft:totem_of_undying#patrick`.

## Animacoes Padrao (default_animations)
Voce pode definir animacoes padrao para o jogador inteiro diretamente no JSON, sem precisar especificar item a item. Fica no escopo principal do compat:

```json
{
  "default_animations": [
    {
      "type": "mining_v2",
      "start": "new_punch_start",
      "looping": "new_punch_loop",
      "end": "new_punch_end"
    },
    {
      "type": "attack",
      "var_1": "new_punch_attack"
    },
    {
      "type": "eating",
      "skip_blend_in": true,
      "start": "eat_start",
      "looping": "eat_loop",
      "end": "eat_end"
    },
    {
      "type": "drinking",
      "skip_blend_in": true,
      "start": "drink_start",
      "looping": "drink_loop",
      "end": "drink_end"
    }
  ]
}
```

## Sufixos left e right
Se voce usar `_left` ou `_right`, o Punchy escolhe pela mao que acionou.
Sem sufixo, ele usa `name`.
Se o clip tiver `dual_handed`, toca nas duas maos.

## Teclas para triggerable
Exemplos validos
* `G`, `H`, `1`, `0`
* `F1` ate `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Se houver varias entradas, o Punchy usa a primeira que bate.

## Hold on last frame
Use `loop` com `hold_on_last_frame` para travar no ultimo frame.

Exemplo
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
O Punchy le efeitos de `effects`, `effect`, `events`, `event` e `timeline`.
Voce pode usar string, array ou objeto. Separe efeitos com ponto e virgula.

Efeitos comuns
* `dual_handed`
* `sync_walk_arms` (use junto com `dual_handed` para manter as duas maos sincronizadas no walk/sprint/sway de camera, com movimento mais leve)
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` e `right_switch_item_<id>`
* `hide_left_switch_item` e `hide_right_switch_item`
* `hide_item`

Exemplo de timeline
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

Exemplo dual hand com walk sincronizado
```json
{
  "animations": {
    "inspect_dual_demo": {
      "timeline": {
        "0.0": "dual_handed;sync_walk_arms;"
      }
    }
  }
}
```

## Sound effects
Voce pode usar `sound_effects` no JSON de animacao.

Exemplo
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

Regras de som
* O Punchy procura `assets/punchy/sounds/animationssounds/<nome>.ogg`.
* Se voce adicionar sons novos, inclua `assets/punchy/sounds.json`.son`.