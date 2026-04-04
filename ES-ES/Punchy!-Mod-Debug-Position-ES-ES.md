<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Compatibility-Guide-ES-ES">⬅️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-ES-ES">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Posición de depuración de mod

Esta página muestra cómo habilitar la posición de depuración y cómo ajustar elementos y brazos en el juego.

## 1. Activar la posición de depuración
Ejecute este comando en el chat:
 ```
/punchy debugposition
```
Si la posición de depuración está desactivada, las teclas de sintonización no hacen nada.

## 2. Lo que puedes editar
Puede editar tres contextos:
* El artículo se transforma
* El brazo se transforma
* La malla del brazo se transforma

También puedes elegir la especificidad:
* Agrupar por tipo de herramienta
* ID de artículo específico
* Valores globales

El texto en pantalla muestra el objetivo, la mano, el modo y el eje actuales.

## 3. Combinaciones de teclas predeterminadas
Puede cambiarlos en Controles en Punchy Tuning.

Navegación
* Alternar contexto: `INSERT`
* Alternar especificidad: `PAGE UP`
* Clase o tipo de ciclo: `HOME`
* Alternar mano: `PAGE DOWN`

Modo de ajuste
* Modo ciclo: `DELETE`
* Eje de ciclo: `END`
* Establecer eje directamente: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Aplicar cambios
* Aumentar valor: `UP ARROW`
* Disminuir valor: `DOWN ARROW`
* Mantenga presionado Sprint para realizar 5 pasos
* Mantenga presionada la tecla Mayús para un paso de 0.2x

Guardar y restablecer
* Guardar ajuste: `F6`
* Restablecer objetivo actual: `R`
* Reflejar el objetivo actual: `F8`

## 4. Cómo funcionan los contextos
* ITEM mueve el artículo.
* ARM mueve el brazo y el objeto lo sigue.
* ARM MESH mueve solo la malla del brazo Punchy y no mueve el elemento.

## 5. Cómo funciona la especificidad
* GRUPO se aplica a un ToolKind completo o a un grupo personalizado.
*ESPECÍFICO se aplica solo al artículo que tienes.
*GLOBAL aplica para todo.

En el modo ARM SPECIFIC, al presionar `HOME` se cambia el tipo de brazo del elemento retenido.

## 6. Guardar y exportar
Presione `F6` para guardar en:
 `config/punchy/punchy_tuning.json`

Punchy también crea:
 `config/punchy/creator_tuning_helper.json`

Ese archivo auxiliar incluye solo cambios `item` y `itemSpecific`. Puede pegarlo en un archivo compatible del paquete de recursos.

Si editaste la malla del brazo, copia esas partes de `punchy_tuning.json`.

## 7. Consejos
* Utilice `F3 + T` para recargar paquetes de recursos después de editar JSON.
* El modo pivote sólo afecta a las transformaciones de elementos.
* El texto en pantalla es la mejor manera de confirmar lo que estás editando.