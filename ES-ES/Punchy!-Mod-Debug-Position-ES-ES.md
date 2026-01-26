<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-ES-ES">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-ES-ES">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
[🇺🇸 English](Punchy!-Mod-Debug-Position-EN-US.md) | [🇧🇷 Português](Punchy!-Mod-Debug-Position-PT-BR.md) | [🇪🇸 Español](Punchy!-Mod-Debug-Position-ES-ES.md)

# Tutorial de posición de depuración y ajuste

Esta guía explica cómo activar la "posición de depuración" (debug position) y cómo usar las combinaciones de teclas de ajuste para editar ítems y brazos dentro del juego.

## 1. Habilitar la posición de depuración

Usa el siguiente comando para alternar el modo.
`/punchy debugposition`

Cuando la posición de depuración está desactivada, las teclas de ajuste no hacen nada.

## 2. Qué puedes editar

El sistema de ajuste tiene un contexto y una especificidad.

Objetivos de contexto:
* Transformaciones de ítem
* Transformaciones de brazo
* Transformaciones de malla de brazo (Arm mesh)
* Transformaciones proxy para cofre (chest), fluido (fluid) y partículas de encantamiento (enchant particle)

Objetivos de especificidad:
* Grupo por `ToolKind`
* ID de ítem específico
* Valores globales

La superposición en pantalla muestra el objetivo actual, selección, mano, modo y eje.

## 3. Combinaciones de teclas predeterminadas

Estas son las asignaciones predeterminadas en la categoría Punchy Tuning. Puedes reasignarlas en los controles de Minecraft.

Navegación:
* Alternar contexto: `INSERT`
* Alternar especificidad: `PAGE UP` (Re Pág)
* Ciclar tipo o grupo: `HOME` (Inicio)
* Alternar mano: `PAGE DOWN` (Av Pág)

Modo de ajuste:
* Ciclar modo: `DELETE` (Supr)
* Ciclar eje: `END` (Fin)
* Establecer eje directamente: `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Aplicar ajustes:
* Aumentar valor: `UP ARROW` (Flecha Arriba)
* Disminuir valor: `DOWN ARROW` (Flecha Abajo)
* Mantener `Sprint` (Correr) para pasos de 5x
* Mantener `Shift` para pasos de 0.2x

Guardar y restablecer:
* Guardar ajuste: `F6`
* Restablecer objetivo actual: `R`
* Reflejar (espejo) objetivo actual: `F8`

## 4. Detalles del comportamiento del contexto

* `ITEM`: edita las transformaciones del ítem.
* `ARM`: edita las transformaciones del brazo.
* `ARM MESH`: edita solo la malla del brazo de Punchy, no mueve el ítem.
* `CHEST PROXY`, `FLUID PROXY` y `ENCHANT PROXY`: editan los renders especiales en mano.

## 5. Comportamiento de especificidad

* `GROUP`: se aplica a todos los ítems de un `ToolKind`.
* `SPECIFIC`: se aplica al ítem exacto que estás sosteniendo.
* `GLOBAL`: se aplica a cada ítem o brazo.

En modo `ARM SPECIFIC`, presionar `HOME` cambia el `armKind` para el ítem sostenido. Esto permite que un ítem específico use una lógica de brazo diferente a la de su tipo de ítem.

## 6. Guardar y exportar

`F6` guarda tu ajuste en `config/punchy/punchy_tuning.json`.

También escribe `config/punchy/creator_tuning_helper.json`, que contiene solo los cambios de `item` e `itemSpecific` de esta sesión. Ese archivo está listo para pegarse en un archivo de compatibilidad de paquete de recursos.

Si ajustaste secciones de `arm mesh` o `proxy`, copia esos bloques de `punchy_tuning.json` a tu JSON de compatibilidad manualmente.

## 7. Consejos

* Usa `F3 + T` para recargar paquetes de recursos después de editar JSON de compatibilidad.
* Si el modo pivote está seleccionado, solo se aplica a las transformaciones de ítem, no a brazos o proxies.
* La notificación en el HUD es tu mejor referencia para saber qué estás editando.
