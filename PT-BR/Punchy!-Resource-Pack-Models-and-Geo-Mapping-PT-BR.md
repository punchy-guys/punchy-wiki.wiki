<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-PT-BR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Modelos e Mapeamento Geo no Resource Pack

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
