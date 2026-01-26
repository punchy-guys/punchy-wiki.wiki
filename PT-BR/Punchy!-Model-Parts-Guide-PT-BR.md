<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-PT-BR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-PT-BR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guia de Model Parts

Model Parts sao modelos JSON de item que o Punchy renderiza quando voce segura um item. Voce pode animar se os nomes dos ossos baterem com os clips.

## Setup rapido
### 1. Criar o arquivo de mapeamento
Crie um JSON que termine com `rp_geo_map.json` dentro de:
```
assets/<namespace>/punchy/
```

### 2. Mapear o item para o modelo
Use `model` na entrada do mapa.

Formato do target
* `namespace:item/<item_id>`
* Exemplo `minecraft:item/end_crystal`

Formato do model
* Completo `mymod:models/item/end_crystal.json`
* Curto `mymod:item/end_crystal`

Exemplo `rp_geo_map.json`:
```json
{
  "mappings": [
    {
      "target": "minecraft:item/end_crystal",
      "model": "minecraft:item/end_crystal"
    }
  ]
}
```

### 3. Criar o arquivo do modelo
Coloque o model aqui:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Adicionar texturas
As texturas usam o item atlas. Coloque aqui:
```
assets/<namespace>/textures/item/
```

### 5. Recarregar
Pressione `F3 + T` no jogo.

## Regras do modelo
* O model precisa ter `elements` ou sera ignorado.
* `groups` viram ossos. Sem groups, o nome do elemento vira osso.
* `texture_size` funciona para texturas maiores.
* Usa o item atlas padrao.

## Opcoes de luz
Adicione por `element` no JSON.

### light_emission
De 0 a 17. Quanto maior, mais brilho.

### world_light
Se true, o elemento contribui para hand light do shader.
Isso nao cria luz real no mundo.

Exemplo
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Notas sobre shader
* Hand light depende do Iris e de uma opcao como Dynamic Handlight.
* Se o shader estiver desligado, `world_light` nao tem efeito.
* `light_emission` ainda controla o brilho.

## Problemas comuns
* Modelo nao aparece. Confira o map e o id do model.
* Sem animacao. Os nomes dos ossos precisam bater.
* Sem luz na mao. Tenha `world_light: true` em algum elemento e shader ligado.
