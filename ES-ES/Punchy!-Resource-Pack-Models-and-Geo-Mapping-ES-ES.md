<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Model-Parts-Guide-ES-ES">⬅️</a></td>
<td align="center"><a href="Bucket-Creatures-Physics-Wiki-Model-Parts-ES-ES">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Modelos de paquetes de recursos y mapeo geográfico.

Esta página cubre únicamente el mapeo geográfico. Para piezas de modelo, utilice la guía de piezas de modelo.

## ¿Qué hace esto?
Punchy puede asignar elementos a modelos geográficos de Bedrock desde su paquete para que puedan renderizarse y animarse.

## Archivos y carpetas
Coloque archivos como este:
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
* El archivo de mapa puede tener cualquier nombre que termine en `rp_geo_map.json`.
*El archivo debe estar dentro de `assets/<namespace>/punchy/`.

## Formato de mapeo
Utilice `geo` dentro de `mappings`.

Formato de destino
*`namespace:item/<item_id>`
* Ejemplo `minecraft:item/diamond_sword`

Formato geográfico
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
Puedes cambiar el modelo geográfico cuando el objeto tiene un encantamiento.
Utilice `require_enchant` con la identificación completa.

El orden importa. Coloque primero la entrada más específica.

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
Utilice `customAnimation` en compatibilidad JSON para elegir ataques, minería, uso y clips inactivos.
Los nombres de los huesos en el modelo deben coincidir con los huesos del clip.