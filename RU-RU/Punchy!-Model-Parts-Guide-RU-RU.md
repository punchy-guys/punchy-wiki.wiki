<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-RU-RU">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-RU-RU">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Руководство по частям модели Punchy

Части модели (Model Parts) — это обычные JSON-модели предметов, которые Punchy рендерит, когда вы держите предмет. Вы можете анимировать их, если имена костей совпадают с вашими клипами анимации.

## Быстрая настройка
### 1. Создать файл сопоставления
Создайте JSON-файл, который заканчивается на `rp_geo_map.json`, внутри:
```
assets/<namespace>/punchy/
```

### 2. Сопоставить предмет с моделью
Используйте `model` в записи сопоставления.

Целевой формат
* `namespace:item/<item_id>`
* Пример `minecraft:item/end_crystal`

Формат модели
* Полный ID `mymod:models/item/end_crystal.json`
* Короткий ID `mymod:item/end_crystal`

Пример `rp_geo_map.json`:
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

### 3. Создать файл модели
Поместите модель здесь:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Добавить текстуры
Текстуры используют атлас предметов. Поместите их здесь:
```
assets/<namespace>/textures/item/
```

### 5. Перезагрузить
Нажмите `F3 + T` в игре.

## Правила модели
* Модель должна включать `elements`, иначе она игнорируется.
* `groups` становятся костями. Если вы не используете группы, имена элементов становятся костями.
* `texture_size` поддерживается для текстур, отличных от 16x16.
* Использует стандартный атлас предметов.

## Опции освещения
Добавьте это для каждого `element` в JSON модели.

### light_emission
Диапазон от 0 до 17. Чем выше, тем ярче.

### world_light
Если true, элемент способствует освещению руки для шейдеров.
Это не создает реального света в мире.

Пример
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Примечания к шейдерам
* Свет руки зависит от Iris и опции шейдера, такой как Dynamic Handlight.
* Если шейдеры выключены, `world_light` не имеет эффекта.
* `light_emission` все еще влияет на яркость.

## Устранение неполадок
* Модель не отображается. Проверьте расположение файла карты и ID модели.
* Нет анимации. Имена костей должны совпадать с вашими клипами анимации.
* Нет света руки. Убедитесь, что хотя бы один элемент имеет `world_light: true`, и шейдеры включены.
