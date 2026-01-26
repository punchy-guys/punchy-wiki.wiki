<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Model-Parts-Guide-ES-ES">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Home">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Modelos de Paquetes de Recursos y Mapeo Geo

Esta página cubre solo el mapeo Geo. Para Model Parts, usa la guía de Model Parts.

## Qué hace esto
Punchy puede mapear ítems a modelos geo de Bedrock desde tu paquete para que puedan ser renderizados y animados.

## Archivos y carpetas
Coloca los archivos así:
```
your-resourcepack/
  assets/
    <namespace>/
      punchy/
        rp_geo_map.json
      geo/
        my_item.geo.json
```

Notas
* El archivo de mapa puede tener cualquier nombre que termine con `rp_geo_map.json`.
* El archivo debe estar dentro de `assets/<namespace>/punchy/`.

## Formato de mapeo
Usa `geo` dentro de `mappings`.

Formato de objetivo
* `namespace:item/<item_id>`
* Ejemplo `minecraft:item/diamond_sword`

Formato Geo
* Ejemplo `mymod:geo/diamond_sword.geo.json`

Ejemplo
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

## Mapeo condicional por encantamiento
Puedes cambiar el modelo geo cuando el ítem tiene un encantamiento.
Usa `require_enchant` con el id completo.

El orden importa. Pon la entrada más específica primero.

Ejemplo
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

## Consejo de animación
Usa `customAnimation` en el JSON de compatibilidad para elegir clips de ataque, minería, uso y reposo.
Los nombres de los huesos en el modelo deben coincidir con los huesos del clip.
