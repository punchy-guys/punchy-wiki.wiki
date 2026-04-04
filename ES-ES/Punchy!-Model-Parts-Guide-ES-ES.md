<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-ES-ES">⬅️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-ES-ES">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Guía de piezas del modelo.

Las piezas del modelo son modelos JSON de elementos normales que Punchy representa cuando sostienes un elemento. Puedes animarlos si los nombres de los huesos coinciden con tus clips de animación.

## Configuración rápida
### 1. Cree un archivo de mapeo
Crea un archivo JSON que termine con `rp_geo_map.json` dentro:
 ```
assets/<namespace>/punchy/
```

### 2. Asigne el elemento a un modelo
Utilice `model` en la entrada de asignación.

Formato de destino
*`namespace:item/<item_id>`
* Ejemplo `minecraft:item/end_crystal`

Formato del modelo
* Identificación completa `mymod:models/item/end_crystal.json`
* Identificación corta `mymod:item/end_crystal`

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

### 3. Cree el archivo del modelo
Pon el modelo aquí:
 ```
assets/<namespace>/models/item/<model_name>.json
```

### 4. Añade texturas
Las texturas utilizan el atlas de elementos. Ponlos aquí:
 ```
assets/<namespace>/textures/item/
```

### 5. Recargar
Presiona `F3 + T` en el juego.

## Reglas modelo
* El modelo debe incluir `elements` o se ignora.
*`groups` se convierten en huesos. Si no utiliza grupos, los nombres de los elementos se convierten en huesos.
* `texture_size` es compatible con texturas que no sean de 16x16.
* Utiliza el atlas de elementos estándar.

## Opciones de iluminación
Agréguelos según `element` en el modelo JSON.

### emisión_de_luz
Rango de 0 a 17. Cuanto más alto es más brillante.

### luz_mundial
Si es verdadero, el elemento contribuye a la iluminación manual para los sombreadores.
Esto no crea luz en el mundo real.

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

## Notas del sombreador
* La luz de mano depende del iris y de una opción de sombreado como Dynamic Handlight.
* Si los sombreadores están desactivados, `world_light` no tiene ningún efecto.
* `light_emission` todavía afecta el brillo.

## Solución de problemas
*El modelo no se muestra. Verifique la ubicación del archivo del mapa y la identificación del modelo.
* Sin animación. Los nombres de los huesos deben coincidir con sus clips de animación.
* Sin luz de mano. Asegúrese de que al menos un elemento tenga `world_light: true` y los sombreadores estén habilitados.