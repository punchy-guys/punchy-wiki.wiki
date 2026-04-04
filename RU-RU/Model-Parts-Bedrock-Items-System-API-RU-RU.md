<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-RU-RU">⬅️</a></td>
<td align="center"><a href="Model-Parts-Particle-System-RU-RU">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>

<div align="center"> 
 <table> 
 <tr> 
 <td align="center"> <a href="Home"> 🏠 </a> </td> 
 <td align="center"> <a href="#idtop"> ⬆️ </a> </td> 
 <td align="center"> <a href="Bucket-Creatures-Physics-Wiki-Model-Parts-EN-US"> ⬅️ </a> </td> 
 <td align="center"> <a href="Model-Parts-Particle-System-EN-US"> ➡️ </a> </td> 
 </tr> 
 </table> 
 </div>

Подробное руководство по API частей модели Punchy (предметы типа Bedrock), посвященное:

- `definitions` (основной JSON)
- `geo` (модель коренной породы)
- `animations` (клипы коренных пород)
- `modelPartsAnimation` (выбор клипа по состоянию/триггеру)
- текстуры для каждой кости / анимация текстур
- излучательная способность на кость
- физические хуки/специальные кости
- частицы объявлены в `definition` (JSON)
- интеграция с `compat`

В этом документе описывается общедоступный API разработки JSON (с низким уровнем кода) для частей модели/элементов основы.
Основное внимание здесь уделяется конфигурации пакета ресурсов (реквизиты, форматы, примеры и ожидаемое поведение), ориентированной на поведение общедоступного API и разработку JSON.
Части модели проще рассматривать как четырехуровневый JSON API с низким кодом:

1. `definition` выбирает элемент(ы), гео, текстуру, анимацию и поведение.
2. `geo` определяет кости/кубы (модель Bedrock)
3. `animations` определяет клипы (поворот/положение/масштаб)
4. `modelPartsAnimation` решает, какой клип должен воспроизводиться в каждом состоянии (бездействие, использование, майнинг, падение и т. д.)

На практике система применяется:

- преобразование отображения
- анимация костей
- текстуры для каждой кости
- излучательная способность на кость
- обратная связь по физике (аксолотль/фугу)
- частицы из `definition`

## Где мод ищет файлы

Система загружает `definitions` из любого пространства имен, если путь:

- `punchy/model_parts_items/definitions/*.json`

Пример общего пакета ресурсов:

- `assets/minecraft/punchy/model_parts_items/definitions/bucket_milk.json`

`geo` и `animations` ссылаются на `Identifier` внутри `definition` .

## Обзор использования

При обычном использовании поток составляет:

1. пакет ресурсов предоставляет `definition`, `geo` и `animations`. 
2. `definition` ссылается на файлы и настраивает поведение.
3. `modelPartsAnimation` выбирает клипы по состоянию/триггеру.
4. система применяет анимацию, текстуры, эмиссию и частицы из конфигурации.

## Рекомендуемая структура папок (пакет ресурсов)

```txt
assets/<namespace>/punchy/model_parts_items/
  definitions/
    my_item.json
  geo/
    my_item.geo.json
  animations/
    my_item.animation.json
  textures/
    base.png
    water.png
    glow.png
```

## `definition` (основной JSON)

`definition` — это основной файл API частей модели.

### Обязательные поля (на практике)

Чтобы `definition` был действительным, API требует:

- `items` (или `item` )
- `geo` 
- `texture`

Если какой-либо из них отсутствует, `definition` отбрасывается.

### Поддерживаемые поля верхнего уровня (1.21.11)

## Идентификация и сопоставление предметов

- `items`: массив элементов/тегов.
- `item`: одна строка (простой псевдоним)
- `customName`: точное совпадение пользовательского имени (без учета регистра).
- `name`: псевдоним `customName`.

## Ссылки на основные файлы

- `geo` : `.geo.json` файл `Identifier` 
- `texture`: базовая текстура (нормализуется автоматически)
- `animations`: массив файлов `.animation.json`.
- `animation`: одна строка (псевдоним)

## Анимация частей модели (выбор клипа)

- `modelPartsAnimation`: массив записей (`CustomAnimationEntry`)

## Отображение/рендеринг/поведение

- `display`: преобразования для каждой руки (клавиши, подобные отображению предметов)
- `physicsFeedback`: обратная связь по физике (аксолотль)
- `fallingFeedBack`: устаревший псевдоним (поддерживается опечатка)
- `fallingFeedback`: устаревший псевдоним.
- `disable_sprint_lateral_tilt` 
- `keep_arm_tuning` 
- `keep_trigger_arm_tuning` 
- `keep_arm_tuning_l` 
- `keep_arm_tuning_r`

Приоритет настройки «держать руку»:

- `keep_arm_tuning_l` управляет только левой рукой
- `keep_arm_tuning_r` управляет только правой рукой
- `keep_trigger_arm_tuning` продолжает настройку только на той руке, которая вызвала анимацию.
- `keep_arm_tuning` работает как общий запасной вариант, когда поля, специфичные для стороны, не установлены.

## Текстура каждой кости и излучательная способность

- `bone_textures` 
- `texture_anim` 
- `bone_texture_anim` 
- `bone_emission` 
- `bone_mirror`

## Специальные кости / элементы управления конвейером

- `disable_physics_bones` 
- `disable_pendulum_bones` (псевдоним)
- `camera_transparent_bones` 
- `inside_visible_bones` (псевдоним)

## Частицы в определении (JSON)

- `particle` 
- `particles` 
- `particle_effects` 
- `particle_emission` 
- `particleEmission`

## Пример минимального определения

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Соответствие элемента ( `items` / `item` )

`definition` может быть применен:

- идентификатор прямого предмета: `"minecraft:water_bucket"` 
- тег: `"#c:bucket"` (или любой действительный тег)

Пример:

```json
{
  "items": [
    "minecraft:cod_bucket",
    "#minecraft:fishes"
  ],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_cod.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

### Как работает сопоставление (важная деталь)

- если какой-либо `definition` для этого элемента имеет `customName` , система отдает приоритет именованным определениям.
- если для элемента существуют именованные определения и ни одно из них не соответствует текущему пользовательскому имени, рендеринг может быть заблокирован (даже если существует общее определение)

Это полезно для:

- варианты индивидуального имени
- специальные скины без CMD

## `customName` / `name`

Правила сравнения:

- использует элемент `CUSTOM_NAME` 
- сравнение без учета регистра
- обрезает окружающие пробелы

Пример:

```json
{
  "items": ["minecraft:bucket"],
  "customName": "Bucket of Stars",
  "geo": "minecraft:meupack/punchy/model_parts_items/geo/bucket_stars.geo.json",
  "texture": "minecraft:meupack/punchy/model_parts_items/textures/bucket_stars"
}
```

##`texture` (базовая текстура) и нормализация

API автоматически нормализует `texture`:

- если он начинается с `punchy/model_parts_items/textures/`, он гарантирует только `.png`. 
- в противном случае он ставит префикс `textures/` и обеспечивает `.png`.

Эквивалент на практике:

- `minecraft:punchy/model_parts_items/textures/baldes` 
- `minecraft:punchy/model_parts_items/textures/baldes.png`

## `animations` / `animation`

Принял:

- `animations`: массив файлов `.animation.json`.
- `animation`: одна строка

Загруженные клипы регистрируются двумя ключами:

- `name` (например: `idle_axo`)
- `namespace:name` (например: `minecraft:idle_axo`)

Это позволяет `modelPartsAnimation` ссылаться на клипы с пространством имен или без него.

## `display` (преобразование отображения для каждой руки)

Формат:

```json
{
  "display": {
    "thirdperson_righthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    },
    "thirdperson_lefthand": {
      "rotation": [70, 0, 0],
      "translation": [0, 1.5, -1.75],
      "scale": [0.6, 0.6, 0.6]
    }
  }
}
```

### Ключи, принимаемые API

Для каждой руки определение пытается:

- `thirdperson_righthand` (резервный вариант `firstperson_righthand`)
- `thirdperson_lefthand` (резервный вариант `firstperson_lefthand`)

Примечание:

- что действительно важно для средства рендеринга частей модели, так это `definition.display`. 
- `item_display_transforms` внутри `.geo.json` (обычный при экспорте Bedrock) не используется этой системой.

Если `display` не определен:

- рендерер возвращается к преобразованию ванильного предмета ( `FIRST_PERSON_LEFT/RIGHT_HAND` )

##`modelPartsAnimation` (выбор клипа по состоянию)

Это ядро ​​API анимации частей модели.

Каждая запись `modelPartsAnimation` использует одну и ту же структуру `CustomAnimationEntry` (из пользовательской системы анимации), включая:

- `type` 
- `name` / `animation` / `var_1` (название клипа)
- `keep_looping` 
- `skip_blend_in` 
- `skip_blend_out` 
- `loop_speed_max` 
- `loop_speed_ramp` 
- `isJavaBlock` 
- `disable_swim_animation` 
- `disable_walk_on_water_animation` 
- `disable_rain_dry_out` 
- `disable_physics_bones` / `disable_pendulum_bones` 
- мировые триггеры ( `in_water` , `inside_water` , `block_detection` , `weather_detection` , `time_detection` , `biome_detection` )
- локальный фильтр `items` для каждой записи

### Реальный пример (упрощенные сегменты)

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo"
    },
    {
      "type": "falling",
      "name": "falling_puffer",
      "keep_looping": "falling_puffer_loop",
      "in_water": false
    }
  ]
}
```

### Как определяется имя клипа (порядок)

Для каждой записи:

1. `animation` 
2. НЕТ_ТРАНС_ТОКЕН_166 
3. `var_1`

Затем система пытается:

1. `clipName_<left|right>` (например: `idle_axo_left` )
2. НЕТ_ТРАНС_ТОКЕН_170

### Общие значения `type`, используемые системой

Типы, естественно используемые конечными автоматами/системами:

- `idle` 
- `useItem` 
- `useDrink` 
- `useEat` 
- `mining` 
- `falling` 
- `hand_in` 
- `hand_out`

Примечания:

- `type` нормализуется (нижний регистр + убирается `_`, `-`, пробелы)
- `in_water` рассматривается как вариант `idle` (совместимое поведение)

Эквивалентные примеры:

- `"useDrink"` 
- `"use_drink"` 
- `"use-drink"`

### `keep_looping` (вступление + цикл)

Полезный шаблон для двухфазной анимации:

- Клип `name` воспроизводится один раз (вступление)
- когда он заканчивается, система переключается на клип `keep_looping` в цикле

Пример:

```json
{
  "modelPartsAnimation": [
    {
      "type": "falling",
      "name": "falling_intro",
      "keep_looping": "falling_loop"
    }
  ]
}
```

деталь системы:

- `keep_looping` использует небольшое окно отсрочки запуска (`KEEP_LOOP_FALSE_GRACE_TICKS`), чтобы избежать мерцания.

### Флаги смешивания

- `skip_blend_in`: смешивание обрезков/нулей
- `skip_blend_out`: сглаживание обрезков/нулей.

Общее использование:

- мгновенные реакции ( `falling` , `useDrink` )
- избежание ореолов между очень разными клипами

## Мировые триггеры в `modelPartsAnimation`

Записи `modelPartsAnimation` поддерживают триггеры мира (той же формы, что и пользовательские анимации).

### 1) Вода

- `in_water`: контакт с водой (надежная проверка; образцы вокруг игрока)
- `inside_water`: глаза в воде (с галочками, когда `true`)

Пример:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_underwater",
      "inside_water": true
    }
  ]
}
```

### 2) Погода ( `weather_detection` )

Поля:

- `raining` 
- `thundering` 
- `clear`

Пример:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_rain",
      "keep_looping": "idle_rain_loop",
      "weather_detection": {
        "raining": true
      }
    }
  ]
}
```

деталь системы:

- `raining=true` использует галочки для уменьшения мерцания, когда дождь прекращается/переключается.

### 3) Время ( `time_detection` )

Поля:

- `min` 
- `max` 
- `range` ( `[min, max]` )

Поддерживает диапазоны, пересекающие полночь.

Пример:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_night",
      "time_detection": {
        "range": [13000, 23000]
      }
    }
  ]
}
```

### 4) Блокировать (`block_detection`)

Поля:

- `block` (одна строка)
- `blocks` (список)
- `radius` 
- `offsetX` 
- `offsetY` 
- `offsetZ`

Принимает идентификаторы и теги элементов ( `#tag` ).

Пример:

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_on_sand",
      "block_detection": {
        "blocks": ["minecraft:sand", "#minecraft:sand"],
        "radius": 1,
        "offsetY": -1
      }
    }
  ]
}
```

### 5) Биом ( `biome_detection` )

Поля:

- `biome` (одна строка)
- `biomes` (список)
- `radius` 
- `offsetX` 
- `offsetY` 
- `offsetZ`

Принимает идентификаторы и теги биомов ( `#tag` ).

Пример (аналогично Refined Buckets):

```json
{
  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_cold",
      "inside_water": false,
      "biome_detection": {
        "biomes": [
          "minecraft:snowy_plains",
          "minecraft:ice_spikes"
        ],
        "radius": 2,
        "offsetY": 0
      }
    }
  ]
}
```

### Приоритет между записями

Когда совпадают несколько записей одного и того же `type`:

- система отдает приоритет тому, у кого более высокая специфичность мирового триггера
- специфичность подсчитывает, сколько таких полей существует:
- `in_water` 
- `inside_water` 
- `block_detection` 
- `weather_detection` 
- `time_detection` 
- `biome_detection`

Если привязано, порядок массива может повлиять на то, какой из них будет работать как резервный.

## `geo` (геометрия коренных пород) — реальная поддержка в версии 1.21.11

Система поддерживает практический набор геометрии Bedrock.

### Ожидаемая структура

- корень с `minecraft:geometry` (массив)
- используется только первый элемент
- должен иметь `bones`

### Размеры текстуры

Читать с:

1. `description.texture_width` / `description.texture_height` 
2. устаревший запасной вариант: root `texture_width` / `texture_height`.

### Поддерживается `bones`

Используемые костные поля:

- `name` 
- `parent` 
- `pivot` 
- `rotation` 
- `cubes`

### Поддерживается `cubes`

Используемые поля куба:

- `origin` 
- `size` 
- `inflate` 
- `mirror` 
- `pivot` (поворотная точка для каждого куба)
- `rotation` (покубовое вращение)
- `uv`

### Поддерживается UV (2 формата)

1. Простой УФ (классический Bedrock):

```json
"uv": [0, 0]
```

2. УФ-излучение на лицо:

```json
"uv": {
  "north": { "uv": [0, 0], "uv_size": [4, 4] },
  "south": { "uv": [4, 0], "uv_size": [4, 4] },
  "up":    { "uv": [0, 4], "uv_size": [4, 4], "uv_rotation": 90 }
}
```

При индивидуальном УФ-облучении система использует:

- `uv` 
- `uv_size` 
- `uv_rotation` (или псевдоним `rotation`)

### Bedrock -> Яркие примечания по совместимости

система преобразует/отражает координаты/повороты в системном пространстве:

- Положение X зеркально отражено
- Повороты X и Y зеркально отображаются (во время импорта гео/анимации)

Практическое резюме:

- Файлы, экспортированные из Bedrock, обычно работают.
- но точная настройка все равно может потребовать тестов из-за зеркального/левостороннего поведения

### Что обычно игнорируется/не используется

Общие поля файла Bedrock, которые эта система не использует напрямую:

- `item_display_transforms` внутри `.geo.json` 
- метаданные редактора
- более продвинутые функции Bedrock за пределами `bones/cubes/uv`.

Используйте `definition.display` для преобразований отображения элементов.

##`animations` (`*.animation.json`) — реальная поддержка в 1.21.11

Система анимации поддерживает формат Bedrock с некоторыми изменениями.

### Ожидаемая структура

```json
{
  "format_version": "1.8.0",
  "animations": {
    "idle_axo": {
      "animation_length": 2.0,
      "loop": true,
      "bones": { ... }
    }
  }
}
```

### Поддерживаемые поля уровня клипа

- `animation_length` 
- `loop`

`loop` принимает:

- логическое значение ( `true` / `false` )
- строка (`"true"`, `"false"`)
- специальная строка: `"hold_on_last_frame"`

Когда `loop = "hold_on_last_frame"`:

- клип не зацикливается
- держится на последнем кадре

### Поддерживаемые костные дорожки

В `animations.<clip>.bones.<bone>`:

- `rotation` 
- `position` 
- `scale`

Каждый из них может быть:

1. фиксированный массив (применяется в `0.0`)
2. объект ключевого кадра с ключами времени ( `"0.0"` , `"0.5"` и т. д.)

### Поддерживаемые значения ключевых кадров

система принимает:

- простой массив: `[x, y, z]` 
- объект с `post` 
- объект с `vector` 
- объект с `pre`

Пример (работает):

```json
"position": {
  "0.0": { "post": [0, 0, 0], "lerp_mode": "catmullrom" },
  "0.5": { "post": [0, 1, 0], "lerp_mode": "catmullrom" }
}
```

### Важное ограничение: `lerp_mode`

система:

- принимает объект
- но в настоящее время игнорирует `lerp_mode` 
- и создает ключевые кадры с интерполяцией `"linear"`

Если вы экспортируете `catmullrom`, он принимается, но система не использует эту кривую в `1.21.11`.

### Выражения в анимации (строки)

Компонентами `position` / `rotation` / `scale` могут быть:

- номер
- числовая строка ( `"1.25"` )
- выражение, компилируемое `AnimationExpression`

Пример (в зависимости от вашего варианта использования):

```json
"rotation": {
  "0.0": ["0", "0", "0"],
  "0.5": ["query.anim_time * 10", 0, 0]
}
```

Примечания:

- если строка не компилируется как выражение, система пытается принять числовое значение.
- если оба терпят неудачу, происходит возврат к `0`.

## Временная шкала в файлах анимации (эффекты)

система по-прежнему принимает `timeline` и собирает строковые эффекты по времени.

Примечание к версии для `1.21.11`:

- частицы временной шкалы из `.animation` отключены
- JSON `on_animation` в определении частиц является основным источником.

Практическое резюме:

- В файле может существовать `timeline`
- но для частиц предпочитайте `particles` в `definition` + `on_animation`

## `bone_textures` (текстура для каждой кости)

Позволяет менять текстуры для каждой кости без замены всей базовой текстуры.

### Принимаемые форматы

### 1) Объект (карта)

```json
{
  "bone_textures": {
    "water": "minecraft:punchy/model_parts_items/textures/water",
    "fish": "minecraft:punchy/model_parts_items/textures/axos"
  }
}
```

### 2) Массив (часто используется в примерах)

```json
{
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["bucket", "handle"]
    }
  ]
}
```

### Как это решается в рендерере

- каждая кость использует свою сопоставленную текстуру (если она определена)
- в противном случае он наследует / возвращается через иерархию к базовой текстуре
- рендерер обрабатывает текстуру для каждой кости с учетом иерархии

## `texture_anim` и `bone_texture_anim` (анимация текстуры вертикальной полосы)

Эти поля анимируют текстуры по кадру (например: вода, лава).

### `texture_anim` (глобальное значение по умолчанию)

Применяется по умолчанию для костей/текстур (если допустимо):

- `frames` 
- `frametime` 
- `frame_height`

### `bone_texture_anim` (переопределение для каждой кости)

Тот же формат, но для каждой кости:

```json
{
  "bone_texture_anim": {
    "water": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  }
}
```

### Важные правила системы

Чтобы анимация работала, рендерер проверяет:

- `frames > 1` 
- `frametime > 0` 
- реальный размер загруженной текстуры
- `texturePixelHeight == frame_height * frames`

Если высота не совпадает, анимация текстуры игнорируется.

Это позволяет избежать сломанной UV-анимации.

## `bone_emission` (излучение для каждой кости)

Управляет свечением/излучением каждой кости (отдельно от частиц).

### Формат

```json
{
  "bone_emission": {
    "lava": 100,
    "strength": 100,
    "blur": false,
    "clamp": true
  }
}
```

### Специальные клавиши

- `strength` (псевдонимы: `intensity`, `brightness`) -> глобальный масштаб `0..100` 
- `blur` -> эмиссионное размытие
- `clamp` -> эмиссионный зажим слоя рендеринга

### Костяные ключи

Любая другая цифровая клавиша рассматривается как интенсивность кости:

- `0..100`

Поведение:

- `1..15`: базовое свечение
- `> 15`: дополнительное свечение.

## `bone_mirror` (переопределение зеркального отображения импорта анимации)

Импортер уже применяет Bedrock -> зеркалирование системы.

`bone_mirror` существует для исправления случаев, когда определенная кость должна сохранять/удалять часть этого зеркального отображения.

### Принимаемые форматы

### 1) Простое логическое значение

```json
{
  "bone_mirror": {
    "meu_bone": false
  }
}
```

### 2) Объект для каждого аспекта

```json
{
  "bone_mirror": {
    "meu_bone": {
      "position": false,
      "rotation": true
    }
  }
}
```

Примечание:

- `false` на `position` / `rotation` заставляет систему «отменить» часть зеркалирования, примененного во время импорта.
- это инструмент тонкой настройки; используйте его только в том случае, если кость отражена неправильно

## `disable_physics_bones` / `disable_pendulum_bones`

Список костей, на которые не должно оказываться влияние физики предметов (маятник/дельта физики).

Можно определить:

- в `definition` (глобальный для элемента)
- в активной записи `modelPartsAnimation` (динамически для каждого состояния)

Пример:

```json
{
  "disable_pendulum_bones": ["fish"]
}
```

деталь системы:

- активная запись `modelPartsAnimation` может переопределить это поведение через `disable_physics_bones`.

## `camera_transparent_bones` / `inside_visible_bones`

Список костей, отображаемых с особым поведением прозрачности/видимости, когда камера входит внутрь модели.

Пример:

```json
{
  "camera_transparent_bones": ["inside", "water"]
}
```

деталь системы:

- учитывается иерархия (если указан предок, потомки могут наследовать поведение)

## `physicsFeedback` (и псевдонимы)

Принимаемые поля:

- `physicsFeedback` 
- `fallingFeedBack` (старая опечатка)
- `fallingFeedback`

В `1.21.11`:

— этот флаг используется для включения обратной связи по физике на моделях, подобных аксолотлю (`axolModel`).
- puffer имеет собственную специальную интеграцию состояния/конвейера в рендерере.

Реальный пример (`Refined Buckets`):

```json
{
  "items": ["minecraft:pufferfish_bucket"],
  "physicsFeedback": true,
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_puffer.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes"
}
```

## Частицы в частях модели `definition` (JSON) [рекомендуется]

Model Parts поддерживает частицы, объявленные непосредственно в `definition` , используя те же поля, которые описаны в документе частиц.

Принятые поля частиц верхнего уровня:

- `particle` 
- `particles` 
- `particle_effects` 
- `particle_emission` 
- `particleEmission`

### Текущая рекомендация (1.21.11)

Используйте частицы через `definition` + `on_animation` (JSON), потому что:

- Частицы временной шкалы в `.animation` отключены в текущей системе.

### Пример: свечение воды на кости `water`

```json
{
  "items": ["minecraft:water_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_water.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/water",
      "bones": ["water"]
    }
  ],
  "particles": [
    {
      "type": "minecraft:end_rod",
      "bone": "water",
      "rate": 6,
      "life": 0.8,
      "size": 0.02,
      "size_end": 0.0,
      "alpha": 0.8,
      "alpha_end": 0.0,
      "fullbright": true,
      "tint": [0.45, 0.85, 1.0]
    }
  ]
}
```

### Пример: взрыв во время анимации ( `on_animation` )

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],
  "particles": [
    {
      "type": "minecraft:crit",
      "bone": "milk",
      "count": 10,
      "chance": 1.0,
      "spread": [0.03, 0.03, 0.03],
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.58
      }
    }
  ]
}
```

### Пример: частица с мировым триггером

```json
{
  "particles": [
    {
      "type": "minecraft:splash",
      "bone": "water",
      "rate": 8,
      "triggers": {
        "swimming": true
      }
    }
  ]
}
```

Примечание:

- частица `triggers` оценивается системой частиц
- это отдельно от триггеров `modelPartsAnimation`.

## `compat` + Части модели (как они работают вместе)

Детали модели не заменяют `compat` ; они дополняют друг друга.

Типичное использование (как в `Refined Buckets` ):

- `compat.json` обрабатывает:
- трансформации предметов/рук
- физика (маятник/физика существ)
- пользовательская анимация руки (не выбор клипа модели Bedrock)

- `definition` обрабатывает:
- гео/текстура/анимация для частей модели
- `modelPartsAnimation` (модельные клипы)
- текстуры для каждой кости/эмиссивные/частицы

### Практическое правило

Используйте `compat` для определения «как рука держит предмет».

Используйте `definition` для определения того, «как ведет себя 3D-модель объекта».

## Полный пример (упрощенный)

```json
{
  "items": ["minecraft:milk_bucket"],
  "geo": "minecraft:punchy/model_parts_items/geo/bucket_milk.geo.json",
  "texture": "minecraft:punchy/model_parts_items/textures/baldes",
  "animations": [
    "minecraft:punchy/model_parts_items/animations/bucket_milk.animation.json"
  ],

  "bone_textures": [
    {
      "texture": "minecraft:punchy/model_parts_items/textures/baldes",
      "bones": ["handle", "outside", "bottom", "inside", "top"]
    },
    {
      "texture": "minecraft:punchy/model_parts_items/textures/milk",
      "bones": ["milk"]
    }
  ],

  "bone_texture_anim": {
    "milk": {
      "frames": 32,
      "frametime": 2,
      "frame_height": 16
    }
  },

  "modelPartsAnimation": [
    {
      "type": "idle",
      "name": "idle_axo",
      "disable_walk_on_water_animation": true,
      "disable_rain_dry_out": true
    },
    {
      "type": "useDrink",
      "name": "drink_milk",
      "skip_blend_in": true,
      "skip_blend_out": true
    }
  ],

  "particles": [
    {
      "type": "minecraft:cloud",
      "bone": "milk",
      "on_animation": {
        "name": "drink_milk",
        "timecode": 1.4
      },
      "count": 4,
      "spread": [0.02, 0.02, 0.02],
      "alpha": 0.8,
      "alpha_end": 0.0
    }
  ]
}
```

## Устранение неполадок (детали модели)

### "Ничего не отображается"

Контрольный список:

- `items` / `item` присутствует
- действительный `geo` 
- действительный `texture` 
- файл находится под `assets/<ns>/punchy/model_parts_items/definitions/*.json` 
- пакет перезагружен ( `F3 + T` )

### "Модель появляется, но нет анимации"

- `animations` указывает на правильный файл.
- клип существует в файле анимации
- `modelPartsAnimation` имеет `type`, который фактически использует система ( `idle` , `useItem` , `useDrink` , `mining` , `falling` и т. д.)
- имя клипа существует в `name`/`animation`/`var_1`

### "Анимация существует, но клип не воспроизводится"

- для левой руки проверьте как суффикс `_left`, так и клип без суффикса.
- проверить триггеры входа (`inside_water`, `weather_detection` и т.д.)
- проверьте локальный фильтр `items` внутри записи (если используется)

### "Анимированная текстура не анимируется"

- проверьте `frames`, `frametime`, `frame_height` 
- проверьте фактическую высоту текстуры: должна соответствовать `frame_height * frames` 
- проверьте, что кость сопоставлена с `bone_textures`/`bone_texture_anim`.

### "Частица, синхронизированная по времени анимации, не срабатывает"

- используйте `particles` в `definition`, а не временную шкалу в `.animation` (частицы временной шкалы отключены в `1.21.11`)
- проверьте `on_animation.name` на соответствие фактическому названию клипа.
- проверьте `timecode` 
- сначала протестируйте без триггера ( `rate` ), чтобы проверить спавн/базу

### «Преобразование отображения географического изображения не применяется»

- `item_display_transforms` в `.geo` распространен у экспортеров, но в этой системе используется `definition.display`. 
- если `display` отсутствует, рендерер использует стандартное преобразование

## Ограничения и важное поведение (1.21.11)

- Частицы временной шкалы в `.animation` отключены в текущей системе.
- `lerp_mode` в ключевых кадрах Bedrock игнорируется (система использует линейный режим для импортированных ключевых кадров).
- `definition.display` — это официальный путь преобразования отображения для средства рендеринга частей модели.
- Недействительный `definition` (отсутствует `items` , `geo` или `texture` ) автоматически отбрасывается.
- Неизвестные ключи часто молча игнорируются.

