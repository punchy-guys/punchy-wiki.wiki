<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-ES-ES">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-ES-ES">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guía de Model Parts de Punchy

Las Model Parts (Partes del Modelo) son modelos JSON de ítems normales que Punchy renderiza cuando sostienes un ítem. Puedes animarlos si los nombres de los huesos coinciden con tus clips de animación.

## Configuración rápida
### 1. Crear un archivo de mapeo
Crea un archivo JSON que termine en `rp_geo_map.json` dentro de:
```
assets/<namespace>/punchy/
```

### 2. Mapear el ítem a un modelo
Usa `model` en la entrada de mapeo.

Formato de objetivo
* `namespace:item/<item_id>`
* Ejemplo `minecraft:item/end_crystal`

Formato de modelo
* Id completo `mymod:models/item/end_crystal.json`
* Id corto `mymod:item/end_crystal`

Ejemplo `rp_geo_map.json`:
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

### 3. Crear el archivo de modelo
Pon el modelo aquí:
```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Añadir texturas
Las texturas usan el atlas de ítems. Ponlas aquí:
```
assets/<namespace>/textures/item/
```

### 5. Recargar
Presiona `F3 + T` en el juego.

## Reglas de modelos
* El modelo debe incluir `elements` o será ignorado.
* `groups` se convierten en huesos. Si no usas grupos, los nombres de los elementos se convierten en huesos.
* `texture_size` es soportado para texturas que no sean de 16x16.
* Usa el atlas de ítems estándar.

## Opciones de iluminación
Añade esto por `element` en el JSON del modelo.

### light_emission
Rango 0 a 17. Más alto es más brillante.

### world_light
Si es verdadero (true), el elemento contribuye a la luz de la mano para los shaders.
Esto no crea luz real en el mundo.

Ejemplo
```json
{
  "from": [1, 1, 1],
  "to": [3, 3, 3],
  "light_emission": 12,
  "world_light": true,
  "faces": { }
}
```

## Notas de shaders
* La luz de mano depende de Iris y una opción de shader como Dynamic Handlight.
* Si los shaders están apagados, `world_light` no tiene efecto.
* `light_emission` todavía afecta el brillo.

## Solución de problemas
* El modelo no se muestra. Comprueba la ubicación del archivo de mapa y el id del modelo.
* Sin animación. Los nombres de los huesos deben coincidir con tus clips de animación.
* Sin luz de mano. Asegúrate de que al menos un elemento tenga `world_light: true` y los shaders estén habilitados.
