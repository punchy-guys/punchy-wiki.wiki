<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Models-and-Geo-Mapping-FR-FR">⬅️</a></td>
<td align="center"><a href="Model-Parts-Bedrock-Items-System-API-FR-FR">➡️</a></td>
</tr>
</table>
</div>

Ce guide explique comment faire fonctionner correctement la physique pour les créatures du seau dans le pipeline Punchy actuel.

Statut actuel du code :
- Axolotl : utilise `BedrockAxolPhysicsStateMachine` et nécessite la détection du modèle axolotl.
- Pufferfish : utilise `BedrockPufferPhysicsStateMachine` et nécessite la détection du modèle puffer.
- Autres créatures : n'ont pas encore de machine à états dédiée (nécessite une implémentation).

## 1. Définitions (JSON)

Dans `model_parts_items/definitions/<your_model>.json` , définissez :

```json
{
  "physicsFeedback": true
}
```

Compatibilité clé acceptée par l'analyseur :
- `physicsFeedback` (recommandé)
- `fallingFeedBack` (hérité)
- `fallingFeedback` (hérité)

Remarque :
- Pour axolotl, `physicsFeedback: true` est requis pour appliquer la physique.
- Pour le poisson-globe, la détection est actuellement liée au modèle de puffer résolu, mais conservez `physicsFeedback: true` pour une cohérence future.

## 2. Structure osseuse - Axolotl

Noms attendus (sensibles à la casse) :
-`fish`
-`head`
-`top_gills`
-`left_gills`
-`right_gills`
-`body`
-`legs_front`
-`legs_rear`
-`leg1`
-`leg2`
-`leg4`
-`leg5`
-`tail`

Contrat important :
- `head` doit être le parent de la structure branchies/tête visuelle pour éviter la dérive.
- `body` doit être le parent de la structure principale du torse et des jambes.
- `leg1` / `leg2` / `leg4` / `leg5` sont les bras/jambes utilisés pour la pose relevée lors de chutes hautes.
- `tail` ne devrait pas recevoir de physique isolée agressive ; il doit suivre le corps à travers la hiérarchie.

## 3. Structure osseuse - Poisson-globe

Noms de base attendus pour la détection des puffers :
- `fish` (racine du corps du poisson)
-`body`
- `left_fin` ou `fin_left`
- `right_fin` ou `fin_right`

Recommandé :
- Utilisez `fish` comme racine du puffer (corps + palmes + pièces supplémentaires comme enfants).
- Gardez les nageoires dans des os séparés afin qu'elles puissent recevoir des commentaires de type « petit bras ».

## 4. Corriger la hiérarchie (éviter les « os lâches »)

Règle pratique :
- Tout ce qui doit « coller » doit être un enfant de l'os qui bouge.

Exemples :
- Axolotl : les branchies devraient être des enfants de `head` .
- Axolotl : les pattes et la queue doivent suivre `body` / la chaîne du corps.
- Pufferfish : les ailerons doivent être des enfants de la chaîne de poissons ( `fish` / `body` ) selon votre géo.

Si un enfant semble figé pendant que le parent bouge :
- vérifier le parent dans le `.geo.json`
- vérifiez si vous animez un os parallèle au lieu du vrai parent

## 5. Séparer la créature du seau

Le seau ne doit pas hériter de la physique de la créature.

Bonnes pratiques :
- Les os du seau doivent utiliser leurs propres noms ( `bucket` , `water` , `handle` , etc.).
- Les os des créatures doivent rester séparés ( `fish` , `head` , `body` , `legs` , etc.).
- Dans `bone_textures` , déclarez séparément les os de créature et les os de seau.

## 6. Liste de contrôle de débogage rapide

1. `definitions` a `physicsFeedback: true` .
2. L'élément correspond à cette définition (élément correct / CMD).
3. Les noms des os correspondent exactement à 100 % (la casse compte).
4. La hiérarchie est correcte (enfants rattachés au bon parent).
5. L'os que vous souhaitez déplacer comporte en fait des cubes ou des enfants avec des cubes rendus.
6. Il n'y a aucun conflit avec `disable_physics_bones` dans l'animation active.
7. Pour axolotl : confirmez que `head` / `body` / `legs` existent dans la géo actuelle.
8. Pour le poisson-globe : confirmez les `fish` + `body` + palmes détectables.

## 7. Comportement attendu par créature

Axolotl :
- Retour d'information saut/chute/atterrissage.
- Les bras se lèvent progressivement lors de chutes hautes.
- La réaction de la caméra et le comportement de marche sont intégrés dans la machine à états.

Poisson-globe :
- Plus de retours « gélatineux/rebondissants ».
- Les nageoires réagissent comme des membres.
- Les réactions de saut/chute/atterrissage et caméra/marche sont gérées dans la machine à états.