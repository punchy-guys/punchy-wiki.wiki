<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-PT-BR">⬅️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-PT-BR">➡️</a></td>
</tr>
</table>
</div>

<br>
# Resource Pack Models and Geo Mapping

Esta pagina cobre apenas mapeamento de Geo. Para Model Parts, use o guia de Model Parts.

## O que isso faz
O Punchy pode mapear itens para modelos geo do seu pack para render e animacao.

## Arquivos e pastas
Use esta estrutura:
```
seu-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        meu_item.geo.json
```

Notas
* O arquivo pode ter qualquer nome que termine com `rp_geo_map.json`.
* Ele precisa ficar em `assets/<namespace>/punchy/`.

## Formato do mapa
Use `geo` dentro de `mappings`.

Formato do target
* `namespace:item/<item_id>`
* Exemplo `minecraft:item/diamond_sword`

Formato do geo
* Exemplo `mymod:geo/diamond_sword.geo.json`

Exemplo
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## Mapeamento condicional por encantamento
Voce pode trocar o modelo quando o item tem um encantamento.
Use `require_enchant` com o id completo.

A ordem importa. Coloque o mais especifico primeiro.

Exemplo
```json
{
  "mappings": [
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword_fire.geo.json",
      "require_enchant": "minecraft:fire_aspect"
    },
    {
      "target": "minecraft:item/diamond_sword",
      "geo": "mymod:geo/diamond_sword.geo.json"
    }
  ]
}
```

## Dica de animacao
Use `customAnimation` no compat para escolher clips de ataque, mining, uso e idle.
Os nomes dos ossos precisam bater com os clips.
