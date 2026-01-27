<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Mod-Debug-Position-RU-RU">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Model-Parts-Guide-RU-RU">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Система пользовательской анимации

Эта страница показывает, как добавить или заменить анимации в пакете ресурсов и как вызывать их из `customAnimation` в JSON совместимости.

## Файлы анимации
Punchy загружает эти файлы.

Анимации от первого лица
* Базовый файл `assets/punchy/animations/player.animation.json`
* Файлы пакета `assets/minecraft/punchy/animations/*.animation.json`

Правила слияния
Punchy сначала загружает базовый файл. Затем загружает все файлы пакета и объединяет их по имени клипа. Если более поздний файл имеет такое же имя клипа, он заменяет старый.

Перезагрузите с `F3 + T` после изменений.

## Использование bbmodel для Punchy
Это упрощенный рабочий процесс использования анимационных ресурсов мода.

![Desktop2026-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/924318dd-9df9-4045-83fd-8c8ca31679f0)

Примечания к bbmodel
* `right_arm` и `left_arm` — это основные кости, которые управляют руками игрока в игре и запускают анимации.
* Внутри них `itemgrip_right` и `itemgrip_left` используются для прикрепления предметов и их анимации.
* Эти кости передают данные о положении, вращении и масштабе сеткам (meshes) рук и предметов.
* 3D-кубы в bbmodel являются лишь визуальными ориентирами и не используются в игре.

### 📥 Скачать файлы
[**Нажмите здесь, чтобы скачать пакет анимаций (.zip)**](https://github.com/punchy-mod/punchy-wiki/releases/download/Release/Punchy.Custom.Animation.Files.zip)

**Файлы, включенные в пакет:**
* `player.animation.json`
* `punchy-player.geo.bbmodel`

> ⚠️⚠️ **Использование глобального пространства (Global space) записывает анимацию в мировых координатах. В игре Punchy применяет трансформации костей в локальном пространстве, а также применяет трансформации родительских объектов (рука, камера и т. д.). Это означает, что к глобальной анимации трансформации применяются дважды: один раз из записанных глобальных значений и второй раз из родительской иерархии. В результате возникают смещения и вращения, которые в игре выглядят искаженными или «сломанными». Для анимаций Punchy вы должны анимировать в локальном пространстве (Local space), чтобы ключи сохранялись относительно родительской кости — именно так игра их обрабатывает.** ⚠️⚠️

---

### 🎥 Требуется: Плагин Cameras
<img width="259" height="115" alt="Cameras Plugin" src="https://github.com/user-attachments/assets/1fd87141-8d22-4b45-bbb3-2f21eb6ad337" />

Убедитесь, что у вас установлен **плагин Cameras** перед открытием модели, чтобы включить камеру от первого лица.

[Плагин Cameras на GitHub](https://github.com/JannisX11/blockbench-plugins/tree/master/plugins/cameras.js)

---

### 🛠️ Этапы рабочего процесса
1. **Откройте** bbmodel Punchy в Blockbench.
2. **Отредактируйте или создайте** ваши анимации.
3. **Экспортируйте** в `.animation.json`.
4. **Поместите** файл в `assets/minecraft/punchy/animations/` внутри вашего пакета.
5. **Вызовите** имя клипа в `customAnimation`.
6. **Перезагрузите** с `F3 + T`.

Примечания
* Сохраняйте те же имена костей.
* Если имя клипа уже существует, ваш файл заменяет его.

## Записи customAnimation
Вы можете использовать `customAnimation` внутри `item`, `itemSpecific` или `emptyHand`.
Поле `type` нечувствительно к регистру и игнорирует пробелы, дефисы и подчеркивания.

Поддерживаемые типы
* `attack` использует порядок комбо `var_1`, `var_2`, `var_3`
  * Опционально `critical_hit` для критических ударов
* `mining` использует `name` или `var_1`
* `useItem` использует `name` или `var_1`
* `hand_in` и `hand_out` воспроизводятся при смене предмета
* `falling_on_ground` зацикливается при падении на землю
* `falling_on_water` зацикливается при падении в воду, возвращается к земле, если отсутствует
* `inspect` воспроизводится по клавише осмотра
* `triggerable` воспроизводится по пользовательской клавише
* `idle` для анимированных моделей предметов

Пример
```json
{
  "itemSpecific": {
    "minecraft:lantern": {
      "customAnimation": [
        { "type": "attack", "var_1": "lantern_attack_1", "var_2": "lantern_attack_2", "critical_hit": "lantern_attack_crit" },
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

Важные примечания
* `useItem` — единственный допустимый тип использования. `use` игнорируется.
* `loop_speed_max` и `loop_speed_ramp` работают только для зацикленных клипов.
* Если клип не существует, Punchy использует свою логику по умолчанию.
* Используется только первая запись каждого типа, кроме `triggerable`, который совпадает по клавише.

## Левые и правые суффиксы
Если вы добавите `_left` или `_right`, Punchy использует руку, которая инициировала действие.
Если вы не добавите суффиксы, он использует `name` как есть.
Если выбранный клип имеет `dual_handed`, он воспроизводится обеими руками.

## Активируемые клавиши (Triggerable keys)
Примеры допустимых клавиш
* `G`, `H`, `1`, `0`
* `F1` до `F25`
* `INSERT`, `HOME`, `PAGEUP`, `PAGEDOWN`, `END`
* `NUMPAD5`, `KP5`, `KEY.KEYPAD.5`

Если существует несколько активируемых записей, Punchy использует первую, которая совпадает с клавишей.

## Удержание на последнем кадре
Вы можете установить `loop` в `hold_on_last_frame`, чтобы заморозить на последней позе.

Пример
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

## Эффекты и временная шкала
Punchy читает эффекты из `effects`, `effect`, `events`, `event` и `timeline`.
Вы можете использовать строку, массив или объект. Используйте точки с запятой для разделения нескольких эффектов в одной строке.

Общие эффекты
* `dual_handed`
* `disable_tuning`
* `disable_arm_tuning`
* `start_mesh_animation`, `loadstart`, `load_start`
* `left_switch_item_<id>` и `right_switch_item_<id>`
* `hide_left_switch_item` и `hide_right_switch_item`
* `hide_item`

Пример временной шкалы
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

## Звуковые эффекты
Вы можете добавить `sound_effects` в JSON анимации.

Пример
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

Правила звука
* Punchy читает `assets/punchy/sounds/animationssounds/<name>.ogg`.
* Если вы добавляете новые имена звуков, включите `assets/punchy/sounds.json`.
