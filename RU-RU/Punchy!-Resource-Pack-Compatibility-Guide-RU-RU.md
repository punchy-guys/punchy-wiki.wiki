<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Mod-Debug-Position-RU-RU">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Руководство по совместимости пакетов ресурсов

В этом руководстве показано, как добавить настройки Punchy в пакет ресурсов. Пакет загружается и выгружается вместе с Punchy, поэтому вы можете исправлять позиции предметов и рук, не затрагивая конфигурацию мода.

## Куда поместить файлы совместимости
Внутри вашего пакета ресурсов:
```
your-resourcepack/
  pack.mcmeta
  assets/
    minecraft/
      punchy/
        compat/
          <любое_имя>.json
```
Punchy загружает каждый JSON внутри `assets/minecraft/punchy/compat/`.

## Порядок загрузки
Punchy применяет настройки в следующем порядке:
1. Значения мода по умолчанию
2. Ваш локальный конфиг `config/punchy/punchy_tuning.json`
3. Файлы совместимости из пакетов ресурсов

Внутри каждого файла порядок такой:
1. `globalItem` и `globalArm`
2. Группы `item`
3. `itemSpecific`

Более поздние слои переопределяют более ранние.

## Быстрый рабочий процесс с инструментом настройки
1. Запустите `/punchy debugposition`.
2. Используйте клавиши настройки для перемещения предметов и рук.
3. Нажмите `F6` для сохранения.
4. Скопируйте из `config/punchy/creator_tuning_helper.json` в ваш файл совместимости.

Примечание
`creator_tuning_helper.json` экспортирует только `item` и `itemSpecific`.
Если вы редактируете `armMesh`, скопируйте его из `config/punchy/punchy_tuning.json`.

## Обзор структуры JSON
Ключи верхнего уровня:
* `customGroups`
* `globalItem`, `globalArm`
* `item`
* `emptyHand`
* `itemSpecific`
* `armMesh`

### Пользовательские группы (Custom groups)
Используйте псевдонимы, которые можно повторно использовать в `item`.
```json
{
  "customGroups": [
    {
      "name": "daggers",
      "items": [
        "bettercombat:iron_dagger",
        "bettercombat:gold_dagger"
      ]
    }
  ]
}
```

### Глобальная настройка (Global tuning)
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

### Настройка группы (Group tuning)
Применяется к `ToolKind` или имени пользовательской группы.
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
    "daggers": {
      "transforms": {
        "right": { "scale": 0.9 }
      }
    }
  }
}
```

### Настройка конкретного предмета (Item specific tuning)
Применяется к одному ID предмета.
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

### Пустые руки (Empty hands)
Используется, когда рука пуста.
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

### Меш руки (Arm mesh)
Перемещает только меш руки Punchy. Не перемещает предмет.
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

## Поля позы
`transforms` и `armTransforms` используют эти поля.

Трансформации предмета
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivotX`, `pivotY`, `pivotZ`
* `physics` можно установить для каждой стороны

Трансформации руки
* `scale`, `offX`, `offY`, `offZ`
* `rotX`, `rotY`, `rotZ`
* `pivot` игнорируется для рук

## Опции физики
Вы можете установить физику для группы или конкретного предмета.
Значение может быть:
* Строкой, например `FULL_PENDULUM`
* Объектом с `name` и полями настройки
* Списком объектов. Punchy использует первый допустимый

Поля физики
* `name` одно из `NONE`, `FULL_PENDULUM`, `FORWARD_PENDULUM`
* `limitDeg`, `limitDegUp`, `limitDegDown`, `force`, `speed`, `cameraSens`, `gravity`, `motionSens`, `invert`, `handSpace`, `enableCreaturePhysics`

Примечания
* `limitDegUp` и `limitDegDown` позволяют ограничить наклон вверх и вниз.
* `handSpace: true` применяет маятник до вращения предмета.
* `enableCreaturePhysics: false` отключает движение внутри ведер с существами.

## Списки ToolKind
Правила блоков
* Полные кубы блоков всегда используют `FULL_BLOCK`.
* Другие блоки могут использовать `BUILDING_BLOCKS`, `COLORED_BLOCKS`, `NATURAL_BLOCKS`, или `FUNCTIONAL_BLOCKS`, если ванильный тег совпадает.
* Если ничего не совпадает, Punchy использует `BLOCK`.

Виды предметов для `item` и `itemSpecific.kind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, CHEST, TORCH, LANTERN,
FLOWER_PENDULUM, CREATURE_BUCKET, MINECART, BOAT, BUTTON_PLATE, TRAPDOOR,
BUCKET, CARPET, BED, BOW, ARROW, CROSSBOW, SPYGLASS, FLINT, FOOD, SHUBBA_DUCK,
MACE, SPEAR, TRIDENT, FISHING_ROD, REDSTONE, INGREDIENT
```

Виды рук для `armKind`
```
AXE, PICKAXE, HOE, SWORD, SHOVEL, SHIELD, BLOCK, FULL_BLOCK, BUILDING_BLOCKS,
COLORED_BLOCKS, NATURAL_BLOCKS, FUNCTIONAL_BLOCKS, BLOCK_DOUBLE, FOOD, BOW,
BOW_DOUBLE, CROSSBOW, CROSSBOW_DOUBLE, SHUBBA_DUCK, MACE, SPEAR, TRIDENT,
TORCH, LANTERN, BOAT, BUTTON_PLATE, TRAPDOOR, CARPET, BED, ARROW, SPYGLASS,
FLINT, FISHING_ROD, REDSTONE, INGREDIENT, MINECART, CREATURE_BUCKET,
BUCKET, FLOWER_PENDULUM
```

## Общие примечания
* `armKind` позволяет предмету использовать логику руки, отличную от его вида предмета.
* `armTransforms` перемещает руку, и предмет следует за ней.
* Используйте `F3 + T` для перезагрузки пакетов ресурсов после редактирования JSON.
* Пользовательские анимации задаются в `customAnimation` и описаны в руководстве по анимации.
* `customGroups` можно определить в любом файле совместимости и использовать в другом.
