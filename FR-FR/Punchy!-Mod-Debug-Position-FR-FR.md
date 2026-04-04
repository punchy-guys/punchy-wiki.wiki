<a name="idtop"></a>

<div align="center">
<table>
<tr>
<td align="center"><a href="Home">🏠</a></td>
<td align="center"><a href="#idtop">⬆️</a></td>
<td align="center"><a href="Punchy!-Resource-Pack-Compatibility-Guide-FR-FR">⬅️</a></td>
<td align="center"><a href="Specific-Animation-&-More-Tuning-System-FR-FR">➡️</a></td>
</tr>
</table>
</div>

<a name="idtop"> </a>
# Position de débogage du module

Cette page montre comment activer la position de débogage et comment ajuster les objets et les armes dans le jeu.

## 1. Activer la position de débogage
Exécutez cette commande dans le chat :
 ```
/punchy debugposition
```
Si la position de débogage est désactivée, les touches de réglage ne font rien.

## 2. Ce que vous pouvez modifier
Vous pouvez modifier trois contextes :
* L'objet se transforme
* Le bras se transforme
* Le maillage des bras se transforme

Vous pouvez également choisir la spécificité :
* Groupe par ToolKind
* Identifiant d'article spécifique
* Valeurs globales

Le texte à l'écran affiche la cible, la main, le mode et l'axe actuels.

## 3. Raccourcis clavier par défaut
Vous pouvez les modifier dans Contrôles sous Punchy Tuning.

Navigation
* Basculer le contexte : `INSERT`
* Basculer la spécificité : `PAGE UP`
* Genre ou type de cycle : `HOME`
* Basculer la main : `PAGE DOWN`

Mode de réglage
* Mode cycle : `DELETE`
* Axe cyclique : `END`
* Définir l'axe directement : `NUMPAD 4` , `NUMPAD 5` , `NUMPAD 6`

Appliquer les modifications
* Augmenter la valeur : `UP ARROW`
* Diminuer la valeur : `DOWN ARROW`
* Maintenez Sprint pendant 5x pas
* Maintenez Shift pendant un pas de 0,2x

Enregistrer et réinitialiser
* Enregistrer le réglage : `F6`
* Réinitialiser la cible actuelle : `R`
* Cible actuelle miroir : `F8`

## 4. Comment fonctionnent les contextes
* ITEM déplace l'élément.
* ARM déplace le bras et l'objet suit.
* ARM MESH déplace uniquement le maillage du bras Punchy et ne déplace pas l'élément.

## 5. Comment fonctionne la spécificité
* GROUP s'applique à l'ensemble d'un ToolKind ou à un groupe personnalisé.
* SPÉCIFIQUE s'applique uniquement à l'article que vous détenez.
*GLOBAL s'applique à tout.

En mode ARM SPECIFIC, appuyer sur `HOME` modifie le armKind pour l'élément détenu.

## 6. Enregistrer et exporter
Appuyez sur `F6` pour enregistrer dans :
 `config/punchy/punchy_tuning.json`

Punchy crée également :
 `config/punchy/creator_tuning_helper.json`

Ce fichier d'assistance inclut uniquement les modifications `item` et `itemSpecific`. Vous pouvez le coller dans un fichier de compatibilité du pack de ressources.

Si vous avez modifié le maillage des bras, copiez ces pièces depuis `punchy_tuning.json` .

## 7. Conseils
* Utilisez `F3 + T` pour recharger les packs de ressources après avoir modifié JSON.
* Le mode Pivot n'affecte que les transformations d'éléments.
* Le texte à l'écran est le meilleur moyen de confirmer ce que vous modifiez.