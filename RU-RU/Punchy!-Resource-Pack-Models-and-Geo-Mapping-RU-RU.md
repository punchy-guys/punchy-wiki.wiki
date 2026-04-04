<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-RU-RU">⬅️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-RU-RU">➡️</a></td>
</tr>
</table>
</div>

<br>
# Модели пакетов ресурсов и геокартографирования

Эта страница охватывает только Гео-маппинг. Для частей модели используйте руководство по частям модели.

## Что это делает
Punchy может сопоставлять предметы с гео-моделями Bedrock из вашего пакета, чтобы их можно было рендерить и анимировать.

## Файлы и папки
Разместите файлы следующим образом:
```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

Примечания
* Файл карты может иметь любое имя, заканчивающееся на `rp_geo_map.json`.
* Файл должен находиться внутри `assets/<namespace>/punchy/`.

## Формат сопоставления
Используйте `geo` внутри `mappings`.

Целевой формат
* `namespace:item/<item_id>`
* Пример `minecraft:item/diamond_sword`

Гео-формат
* Пример `mymod:geo/diamond_sword.geo.json`

Пример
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

## Условное сопоставление по зачарованию
Вы можете заменить гео-модель, когда предмет имеет зачарование.
Используйте `require_enchant` с полным ID.

Порядок имеет значение. Поместите наиболее специфичную запись первой.

Пример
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

## Совет по анимации
Используйте `customAnimation` в JSON совместимости, чтобы выбрать клипы атаки, добычи, использования и бездействия (idle).
Имена костей в модели должны совпадать с костями клипа.
