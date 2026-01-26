<a name="idtop"></a>
<table align="center"><tr><!-- NAVIGATION BAR -->
        <td align="center"><!-- PREVIOUS PAGE -->
                <a href="Punchy!-Resource-Pack-Compatibility-Guide-FR-FR">
                <img height="30px" src="https://psop.uk/wi-l" alt="Previous page" title="Previous page"></a></td>
        <td align="center"><!-- HOME -->
                <a href="../Home">
                <img height="30px" src="https://psop.uk/wi-h" alt="Home" title="Home"></a></td>
        <td align="center"><!-- NEXT PAGE -->
                <a href="Specific-Animation-&-More-Tuning-System-FR-FR">
                <img height="30px" src="https://psop.uk/wi-r" alt="Next page" title="Next page"></a></td>
</tr></table>
<br>
# Guide de position de débogage et de réglage Punchy

Cette page montre comment activer la position de débogage et comment ajuster les objets et les bras en jeu.

## 1. Activer la position de débogage
Exécutez cette commande dans le chat :
```
/punchy debugposition
```
Si la position de débogage est désactivée, les touches de réglage ne font rien.

## 2. Ce que vous pouvez éditer
Vous pouvez éditer trois contextes :
* Transformations d'objet (Item transforms)
* Transformations de bras (Arm transforms)
* Transformations de maillage de bras (Arm mesh transforms)

Vous pouvez aussi choisir la spécificité :
* Groupe par ToolKind
* ID d'objet spécifique
* Valeurs globales

Le texte à l'écran montre la cible actuelle, la main, le mode et l'axe.

## 3. Raccourcis clavier par défaut
Vous pouvez les changer dans les Contrôles sous Punchy Tuning.

Navigation
* Basculer le contexte : `INSERT`
* Basculer la spécificité : `PAGE UP` (Page Précédente)
* Faire défiler le type ou le groupe : `HOME` (Début)
* Basculer la main : `PAGE DOWN` (Page Suivante)

Mode d'ajustement
* Faire défiler le mode : `DELETE` (Suppr)
* Faire défiler l'axe : `END` (Fin)
* Définir l'axe directement : `NUMPAD 4`, `NUMPAD 5`, `NUMPAD 6`

Appliquer les changements
* Augmenter la valeur : `UP ARROW` (Flèche Haut)
* Diminuer la valeur : `DOWN ARROW` (Flèche Bas)
* Maintenir `Sprint` pour un pas de 5x
* Maintenir `Shift` pour un pas de 0.2x

Sauvegarder et réinitialiser
* Sauvegarder le réglage : `F6`
* Réinitialiser la cible actuelle : `R`
* Miroir de la cible actuelle : `F8`

## 4. Comment fonctionnent les contextes
* ITEM déplace l'objet.
* ARM déplace le bras et l'objet suit.
* ARM MESH déplace uniquement le maillage du bras de Punchy et ne déplace pas l'objet.

## 5. Comment fonctionne la spécificité
* GROUP s'applique à un ToolKind entier ou à un groupe personnalisé.
* SPECIFIC s'applique uniquement à l'objet que vous tenez.
* GLOBAL s'applique à tout.

En mode ARM SPECIFIC, appuyer sur `HOME` change le `armKind` pour l'objet tenu.

## 6. Sauvegarder et exporter
Appuyez sur `F6` pour sauvegarder dans :
`config/punchy/punchy_tuning.json`

Punchy crée aussi :
`config/punchy/creator_tuning_helper.json`

Ce fichier d'aide inclut uniquement les changements `item` et `itemSpecific`. Vous pouvez le coller dans un fichier de compatibilité de pack de ressources.

Si vous avez édité le maillage de bras (arm mesh), copiez ces parties depuis `punchy_tuning.json`.

## 7. Astuces
* Utilisez `F3 + T` pour recharger les packs de ressources après avoir édité le JSON.
* Le mode pivot affecte uniquement les transformations d'objet.
* Le texte à l'écran est le meilleur moyen de confirmer ce que vous éditez.
