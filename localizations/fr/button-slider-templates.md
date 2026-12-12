---
title: Modèles de boutons et de curseurs
description: >-
  Appliquez à tous les boutons ou curseurs d’un écran les textures, les sons et
  le style de libellé d’un bouton modèle.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Modèles de boutons et de curseurs

Un modèle est un [élément Bouton](/elements#button) qui transmet son apparence à tous les autres boutons ou curseurs de l’écran, qu’ils soient d’origine ou personnalisés. Modifiez le modèle : ils seront tous modifiés en conséquence.

> [!TIP]
> Pour obtenir la même apparence dans tous les menus du jeu, utilisez plutôt les [Personnalisations globales](/global-customizations). Les modèles s’appliquent à un seul écran ou à tous les écrans chargés par une [mise en page universelle](/universal-layouts).

# Créer un modèle

1. Ajoutez un élément Bouton à la mise en page.
2. Faites un clic droit dessus, ouvrez **Paramètres du modèle** et activez **Mode modèle**.
3. Pour **Partager les paramètres avec**, choisissez **Boutons** ou **Curseurs**.
4. Attribuez au modèle les textures, les sons et les paramètres de libellé souhaités, comme pour n’importe quel autre bouton. Si vous choisissez **Curseurs**, les paramètres de texture sont ceux des curseurs.

Le modèle n’apparaît pas en dehors de l’éditeur : placez-le donc où il ne gênera pas. Dans l’éditeur, un modèle destiné aux curseurs ressemble à un curseur.

# Paramètres partagés par les modèles

## Toujours

- Ses textures de bouton (ou de curseur), avec leurs paramètres de [découpage en neuf](/nine-slicing-and-tiling).
- Ses sons de survol, de fin de survol et de clic.

Tant qu’un modèle est actif, les boutons utilisent ses textures et ses sons au lieu des leurs. Si le modèle n’a pas de textures, les boutons n’utilisent pas non plus leurs propres textures.

## À activer

Activez ces options dans les **Paramètres du modèle** du modèle :

| Paramètre | Ce que les boutons récupèrent du modèle |
|---|---|
| **Partager le libellé en mode modèle** | Son **Libellé** et son **Libellé au survol**, ainsi que l’ensemble de son style de libellé : **Alignement du libellé**, **Échelle du libellé**, **Couleur de base du libellé**, **Couleur du libellé au survol**, **Ombre du libellé** et **Souligner le libellé au survol**. |
| **Partager la position X en mode modèle** et **Partager la position Y en mode modèle** | Sa position. Les boutons d’origine ne se déplacent que si leur **Point d’ancrage** est différent de **Vanilla (Original)**. |
| **Partager l’opacité en mode modèle** | Son opacité. |
| **Partager la visibilité en mode modèle** | Sa visibilité. Les boutons s’affichent et se masquent en même temps que le modèle, et leurs propres paramètres de visibilité, comme les **Conditions de chargement**, sont ignorés. Le texte de copyright de l’écran titre reste toujours visible. |

## Alignement du libellé de tous les boutons

Avec l’option **Partager le libellé en mode modèle**, tous les boutons récupèrent aussi le texte du modèle. Cette option est donc destinée aux écrans où tous les boutons doivent afficher le même texte.

Pour aligner uniquement les libellés tout en conservant leur texte :

- Pour un seul écran, sélectionnez les boutons en cliquant dessus tout en maintenant `Ctrl` (voir [Sélection](/layout-editor#selecting)), faites un clic droit sur l’un d’eux et définissez une fois l’**Alignement du libellé** pour tous.
- Pour tous les menus, utilisez **Alignement du libellé** dans les [Personnalisations globales](/global-customizations#labels).

# Bon à savoir

- Seuls les éléments Bouton peuvent servir de modèles, mais ils fonctionnent avec les boutons et curseurs d’origine comme avec les éléments personnalisés.
- Un écran peut avoir en même temps un modèle pour les boutons et un autre pour les curseurs. S’il y a plusieurs modèles du même type, un seul est actif.
- Un modèle fonctionne uniquement lorsqu’il est visible. En ajoutant des [conditions](/element-visibility) au modèle, vous pouvez l’activer et le désactiver.
- Un modèle utilisant **Partager la visibilité en mode modèle** reste actif même lorsqu’il est masqué, afin que les boutons se masquent avec lui. En ajoutant des conditions à ce type de modèle, vous pouvez masquer tous les boutons de l’écran à la fois.
