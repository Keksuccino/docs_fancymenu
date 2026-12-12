---
title: Scripts d’action
description: >-
  Donnez une fonction aux boutons et aux menus grâce aux scripts d’action, et
  découvrez toutes les actions de FancyMenu.
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# Scripts d’action

Un script d’action est une liste d’actions que FancyMenu exécute lorsqu’un événement se produit, par exemple quand on clique sur un bouton ou qu’un menu s’ouvre. Chaque élément est une action : ouvrir un menu, rejoindre un serveur, afficher un message, jouer un son, et bien plus encore. Des instructions comme IF et WHILE déterminent quelles actions sont exécutées et à quelle fréquence.

> [!CAUTION]
> Les scripts d’action peuvent modifier des fichiers, contacter des serveurs, ouvrir des liens et exécuter des commandes. N’utilisez que des scripts provenant de dispositions auxquelles vous faites confiance.

<img width="800" alt="Le script d’action d’un bouton est créé dans l’éditeur de disposition : Modifier le script d’action, le sélecteur d’action avec Afficher une notification, puis le titre et le message de la notification" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# Créer un script d’action

1. Dans l’éditeur de disposition, faites un clic droit sur un bouton, puis cliquez sur **Modifier le script d’action**.
2. Appuyez sur `A` pour ouvrir le sélecteur d’action.
3. Recherchez l’action, cliquez dessus, puis sur **Étape suivante**.
4. Configurez l’action dans sa fenêtre et cliquez sur **Terminé**. Pour les actions sans paramètres, il suffit de cliquer sur **Terminé** dans le sélecteur.
5. Cliquez sur **Terminé** dans l’éditeur de script, puis enregistrez la disposition.

En dehors de l’éditeur, le bouton exécute son script lorsque l’on clique dessus :

<img width="800" alt="Cliquer sur le bouton Quoi de neuf ? de l’écran titre affiche une notification avec le titre et le message de mise à jour" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> Faites un clic droit dans la zone du script et ouvrez **Ajouter une action** pour afficher la liste de toutes les actions. Faites un clic droit sur une action de la liste pour l’ajouter à vos favoris : elle apparaîtra alors en haut.

# Où utiliser les scripts d’action

| Emplacement | S’exécute lorsque… | Où le modifier |
|---|---|---|
| [Bouton](/elements#button) | On clique sur le bouton. | Faites un clic droit sur le bouton -> **Modifier le script d’action** |
| [Curseur](/elements#slider) | La valeur du curseur change. `$$value` correspond à la nouvelle valeur. | Faites un clic droit sur le curseur -> **Modifier le script d’action** |
| [Case à cocher](/elements#checkbox) | On coche ou décoche la case. `$$value` indique son nouvel état : `true` ou `false`. | Faites un clic droit sur la case -> **Modifier le script d’action** |
| [Ticker](/elements#ticker) | Selon son **Mode de tick** : en continu, une fois par session de jeu ou une fois à l’ouverture du menu. | Faites un clic droit sur le ticker -> **Modifier le script d’action** |
| Ouverture d’un menu | Le menu de la disposition s’ouvre. | Faites un clic droit sur l’arrière-plan de l’éditeur -> **Modifier le script d’action « Ouvrir l’écran »** |
| Fermeture d’un menu | Le menu de la disposition se ferme. | Faites un clic droit sur l’arrière-plan de l’éditeur -> **Modifier le script d’action « Fermer l’écran »** |
| [Listeners](/listeners) | Leur événement se produit, par exemple une pression de touche ou la réception d’un message dans le chat. | **Barre de menus -> Personnalisation -> Gérer les listeners** |
| [Planificateurs](/schedulers) | À l’heure prévue, même si aucun menu n’est ouvert. | **Barre de menus -> Personnalisation -> Gérer les planificateurs** |

Les scripts d’ouverture et de fermeture se trouvent également dans le menu **Disposition -> Propriétés de la disposition** de l’éditeur.

# L’éditeur de script

- Les actions s’exécutent de haut en bas. Les entrées d’une instruction ou d’un dossier sont indentées sous celui-ci.
- Les nouvelles entrées sont ajoutées sous l’entrée sélectionnée. Si une instruction ou un dossier est sélectionné, elles sont ajoutées au début.
- Double-cliquez sur une valeur pour la modifier directement dans la liste. Les valeurs accompagnées d’un bref résumé ouvrent plutôt leur fenêtre de configuration.
- Faites glisser les entrées pour les déplacer. Les chaînes IF, les boucles et les dossiers peuvent être réduits à l’aide du petit bouton situé devant. Cela ne modifie que l’affichage.
- La barre à droite représente l’ensemble du script. Cliquez dessus pour accéder directement à une partie du script.
- Faites un clic droit dans la zone du script pour accéder aux autres options, comme l’ajout d’instructions et **Exporter le script d’action pour l’IA** (voir [Exporter pour l’IA](/export-for-ai)).
- Le bouton **Annuler** ou la fermeture de la fenêtre annule vos modifications. Si vous en avez apporté, l’éditeur vous demande d’abord confirmation.

## Raccourcis

Sur macOS, `Ctrl` correspond à `Cmd`.

| Raccourci | Fonction |
|---|---|
| `A` | Ouvre le sélecteur d’action. |
| `Enter` | Modifie l’entrée sélectionnée. |
| `Delete` | Supprime l’entrée sélectionnée. |
| `Up` / `Down` | Sélectionne l’entrée précédente ou suivante. |
| `Shift + Up` / `Shift + Down` | Déplace l’entrée sélectionnée vers le haut ou le bas. |
| `Ctrl + C` / `Ctrl + V` | Copie et colle une action. Les instructions et les blocs ne peuvent pas être copiés. |
| `Ctrl + Z` | Annule la dernière action. |
| `Ctrl + Y` ou `Ctrl + Shift + Z` | Rétablit la dernière action annulée. |
| `Ctrl + S` | Enregistre le script et ferme l’éditeur, comme le bouton **Terminé**. |

# Instructions

Les instructions déterminent quelles actions sont exécutées et à quelle fréquence. Ajoutez-en en faisant un clic droit dans la zone du script.

## If, Else-If et Else

**Ajouter une instruction IF** demande des [conditions requises](/conditions). Les actions à l’intérieur du IF ne s’exécutent que si ces conditions sont remplies.

Faites un clic droit sur un IF pour ajouter des instructions à sa chaîne :

- **Ajouter une instruction ELSE-IF** : vérifie ses propres conditions si le IF précédent ne s’est pas exécuté.
- **Ajouter une instruction ELSE** : s’exécute si aucune instruction précédente de la chaîne ne s’est exécutée.

Par exemple, un IF avec la condition **La disposition est activée** peut afficher une notification uniquement lorsque la disposition hivernale est activée, tandis qu’un ELSE joue un son dans le cas contraire.

## Boucle While

**Ajouter une boucle WHILE** répète ses actions tant que ses [conditions requises](/conditions) sont remplies.

Chaque exécution s’arrête au bout de 3 secondes : une boucle sans fin ne peut donc pas bloquer le jeu. Ce n’est pas un minuteur : pour exécuter des actions plus tard ou de façon répétée, utilisez [Exécuter plus tard](#execute-later), un [Ticker](/elements#ticker) ou un [planificateur](/schedulers).

## Boucle For Each

**Ajouter une boucle FOR EACH** exécute ses actions une fois pour chaque entrée d’une [variable de liste](/variables#text-and-list-variables), de la première à la dernière.

- `$$list_entry` correspond à l’entrée actuelle et `$$list_index` à son index. L’index de la première entrée est 0.
- Ces deux variables peuvent être utilisées dans les valeurs des actions et dans les conditions de la boucle.
- Saisissez le nom de la liste sans `$$`, par exemple `quest_log`. Les espaces réservés fonctionnent aussi dans le nom.
- La boucle lit la liste une seule fois au démarrage. Les actions qu’elle contient peuvent donc modifier la liste sans risque.
- Comme les boucles WHILE, chaque exécution s’arrête au bout de 3 secondes.

Consultez [Parcourir une liste](/variables#going-through-a-list) pour voir des exemples.

# Blocs

Les blocs modifient le moment où les actions s’exécutent ou permettent de garder votre script bien organisé. Ajoutez-en en faisant un clic droit dans la zone du script.

## Bloc Delay Gate

**Ajouter un bloc DELAY GATE** retarde l’exécution de ses actions d’une durée exprimée en millisecondes (`1000` correspond à une seconde).

- La première fois que le script atteint le bloc, le décompte démarre et les actions du bloc sont ignorées. Le reste du script s’exécute immédiatement.
- Chaque fois que le script atteint de nouveau le bloc avant la fin du décompte, ses actions sont encore ignorées.
- Une fois le délai écoulé, les actions du bloc s’exécutent chaque fois que le script l’atteint.
- Dans les scripts des éléments, le décompte redémarre lorsque le menu s’ouvre de nouveau ou qu’il est redimensionné.

Ce bloc est donc utile avec les [Tickers](/elements#ticker), par exemple pour n’afficher quelque chose qu’après quelques secondes d’ouverture du menu. Il ne lance jamais d’action de lui-même : utilisez **Exécuter plus tard** pour cela.

## Exécuter plus tard

**Ajouter un bloc EXECUTE LATER** exécute ses actions une seule fois après un délai exprimé en millisecondes. Le reste du script continue immédiatement.

Chaque fois que le script atteint le bloc, un nouveau décompte démarre. Cela convient aux scripts qui ne s’exécutent qu’une fois, comme un clic sur un bouton ou l’ouverture d’un menu.

## Dossier

**Ajouter un dossier** regroupe des actions sous un nom. Il exécute tout ce qu’il contient et sert uniquement à organiser les scripts longs. Double-cliquez sur son nom pour le renommer.

## Commentaire

**Ajouter un commentaire** ajoute une note à votre intention. Il ne fait rien. Double-cliquez dessus pour le modifier.

# Exécution des scripts

- Les actions s’exécutent de haut en bas. Si une action échoue, une erreur est écrite dans le journal du jeu, mais le reste du script continue de s’exécuter.
- Les espaces réservés des valeurs sont remplacés par leur valeur actuelle au moment où l’action s’exécute. Une action tient donc compte des modifications apportées par les actions précédentes.
- Les téléchargements, l’extraction de fichiers ZIP et les requêtes Web se terminent en arrière-plan. L’action suivante ne les attend pas. Pour exécuter des actions une fois ces opérations terminées, utilisez les listeners [**À la fin du téléchargement d’un fichier via une action**](/listeners#on-file-downloaded-via-action) et [**À la fin de l’extraction d’un ZIP via une action**](/listeners#on-zip-extracted-via-action), ou une variable de réponse de [**Envoyer une requête HTTP**](#send-http-request).

# Valeurs des actions

La plupart des actions nécessitent une valeur, par exemple l’adresse d’un serveur. Les valeurs simples sont du texte que vous saisissez. Les actions proposant davantage de paramètres ont leur propre fenêtre.

## Espaces réservés

Les valeurs peuvent contenir des [espaces réservés](/placeholders), comme le nom du joueur. Ils sont remplacés lorsque l’action s’exécute :

```
/say Bienvenue, {"placeholder":"playername"} !
```

## Variables $$

Saisissez `$$` suivi du nom d’une variable pour utiliser sa valeur dans une action ou une condition. Les majuscules et les minuscules sont prises en compte dans les noms. Cela fonctionne avec deux types de variables :

### Vos propres variables

Toutes les variables que vous créez dans **Barre de menus -> Personnalisation -> Gérer les variables** peuvent être utilisées avec `$$` suivi de leur nom. Une variable nommée `coins` s’écrit `$$coins` dans n’importe quel script. Par exemple, l’action **Afficher dans le chat [côté client]**, avec la valeur ci-dessous, indique au joueur combien de pièces il possède :

```
&6Vous avez $$coins pièces !
```

Consultez [Variables](/variables) pour apprendre à les créer et à les modifier.

### Variables du script

Certaines fonctionnalités fournissent leurs propres variables au script :

- Un [curseur](/elements#slider) fournit `$$value`, sa nouvelle valeur.
- Une [case à cocher](/elements#checkbox) fournit `$$value`, son nouvel état : `true` ou `false`.
- Une [boucle For Each](#for-each-loop) fournit `$$list_entry` et `$$list_index`.
- Chaque [listener](/listeners#listener-variables) répertorie les variables qu’il fournit, comme la touche qui a été pressée.

Ces variables n’existent que pendant l’exécution du script. Si l’une d’elles porte le même nom qu’une de vos variables, `$$name` désigne la variable du script.

# Toutes les actions

Voici toutes les actions disponibles dans FancyMenu, classées selon leur fonction.

## Écrans et menus

### Ouvrir un écran ou une interface personnalisée

**Identifiant :** `opengui`

Ouvre un menu du jeu, d’un mod ou une [interface personnalisée](/custom-guis).

**Valeur :** l’[identifiant d’écran](/screen-identifiers), par exemple `options_screen`

Les majuscules et les minuscules sont prises en compte. Certains menus de mods ne peuvent pas être ouverts de cette manière. Dans ce cas, utilisez [**Imiter un bouton Vanilla/de mod**](#mimic-vanillamod-button) sur un bouton qui ouvre ce menu.

### Fermer l’écran

**Identifiant :** `closegui`

Ferme le menu ouvert. En dehors d’un monde, l’écran titre s’ouvre.

**Valeur :** aucune

### Actualiser l’écran

**Identifiant :** `update_screen`

Reconstruit le menu ouvert, comme lors du redimensionnement de la fenêtre. Utile après avoir modifié l’échelle de l’interface ou d’autres options.

**Valeur :** aucune

### Revenir à l’écran précédent

**Identifiant :** `back_to_last_screen`

Revient au menu qui était ouvert auparavant. Pour une [interface personnalisée](/custom-guis), il s’agit du menu depuis lequel elle a été ouverte.

**Valeur :** aucune

### Afficher une notification

**Identifiant :** `show_toast`

Affiche une notification dans le coin supérieur droit. Configurez-la dans sa fenêtre :

- **Largeur de la notification** : de 120 à 320 pixels.
- **Durée (ms)** : temps d’affichage, de 1 seconde (`1000`) à 10 minutes.
- **Titre** et **Message** : texte avec des [codes de mise en forme](/text-formatting#minecraft-text-formatting) ou au format JSON de composant de texte Minecraft.
- **Source de la texture de l’icône** et **Source de la texture de l’arrière-plan** : [images](/resources) facultatives. Les icônes ont un meilleur rendu en 20 × 20 pixels ; les arrière-plans doivent faire 32 pixels de haut et avoir la même largeur que la notification.

### Imiter un bouton Vanilla/de mod

**Identifiant :** `mimicbutton`

Clique sur un bouton du jeu ou d’un mod, comme si le joueur avait cliqué dessus.

**Valeur :** le [sélecteur de widget](/widget-locators) du bouton, par exemple `title_screen:mc_titlescreen_options_button`

Pour le récupérer, faites un clic droit sur le bouton dans l’éditeur et cliquez sur **Copier le sélecteur de widget**.

## Dispositions et éléments

### Activer/désactiver une disposition

**Identifiant :** `toggle_layout`

Désactive une disposition si elle est activée, et l’active si elle est désactivée.

**Valeur :** nom de la disposition, sans `.txt`, par exemple `winter_title_screen`

### Activer une disposition

**Identifiant :** `enable_layout`

Active une disposition.

**Valeur :** nom de la disposition, sans `.txt`

### Désactiver une disposition

**Identifiant :** `disable_layout`

Désactive une disposition.

**Valeur :** nom de la disposition, sans `.txt`

Ces trois actions enregistrent la modification et actualisent immédiatement le menu ouvert. Les majuscules et les minuscules du nom sont prises en compte.

### Activer/désactiver l’animateur d’élément

**Identifiant :** `toggle_element_animator`

Active un [animateur d’élément](/element-animator) s’il est désactivé, et le désactive s’il est activé. L’animation reprend depuis le début. L’état est enregistré.

**Valeur :** identifiant de l’animateur d’élément

### Activer l’animateur d’élément

**Identifiant :** `enable_element_animator`

Active un [animateur d’élément](/element-animator). S’il était désactivé, son animation reprend depuis le début.

**Valeur :** identifiant de l’animateur d’élément

### Désactiver l’animateur d’élément

**Identifiant :** `disable_element_animator`

Désactive un [animateur d’élément](/element-animator) et réinitialise son animation.

**Valeur :** identifiant de l’animateur d’élément

### Réinitialiser l’animateur d’élément

**Identifiant :** `reset_element_animator`

Recommence l’animation d’un [animateur d’élément](/element-animator) depuis le début, sans l’activer ni le désactiver.

**Valeur :** identifiant de l’animateur d’élément

### Définir la valeur d’un champ de saisie de texte

**Identifiant :** `set_text_input_field_value`

Définit le texte d’un [champ de saisie de texte](/elements#text-input-field), qu’il provienne de FancyMenu ou du jeu.

**Valeur :** `element_identifier|||text|||force`

Si `force` est défini sur `true`, le texte change également lorsque le champ est désactivé (inactif).

### Faire défiler un élément

**Identifiant :** `scroll_scroll_area`

Fait défiler une [zone de défilement](/scrollable-areas) ou un élément [Texte](/elements#text). Configurez l’action dans sa fenêtre :

- **Identifiant de l’élément à faire défiler** : la zone ou l’élément Texte à faire défiler.
- **Faire défiler jusqu’à** :
  - **Début** ou **Fin**.
  - **Position** : les positions **Horizontale** et **Verticale**, en pixels. Laissez l’une d’elles vide pour la conserver.
  - **Élément** (zones uniquement) : fait défiler jusqu’à ce que l’élément dont l’**Identifiant de l’élément cible** est indiqué se trouve au début.
  - **Numéro de ligne** (éléments Texte uniquement) : la première ligne porte le numéro `1`.
  - **Ligne contenant le texte** (éléments Texte uniquement) : la première ligne contenant le **Texte de la ligne**. Les majuscules et les minuscules ne sont pas prises en compte.
- **Défilement animé** : fait défiler progressivement plutôt que de sauter directement à la position. Le défilement fluide doit être activé pour l’élément.

Ne fait rien si l’élément indiqué n’existe pas.

## Audio et vidéo

### Piste suivante

**Identifiant :** `audio_next_track`

Passe à la piste suivante d’un [élément Audio](/elements#audio).

**Valeur :** identifiant de l’élément Audio, par exemple `menu_music`

### Piste précédente

**Identifiant :** `audio_previous_track`

Revient à la piste précédente d’un [élément Audio](/elements#audio).

**Valeur :** identifiant de l’élément Audio

### Définir le volume de la piste

**Identifiant :** `set_audio_element_volume`

Définit le volume d’un [élément Audio](/elements#audio), de `0.0` (0 %) à `1.0` (100 %).

**Valeur :** `element_identifier:volume`, par exemple `menu_music:0.5`

### Lire/mettre en pause la piste

**Identifiant :** `audio_toggle_play`

Met en pause un [élément Audio](/elements#audio) en cours de lecture ou reprend la lecture d’un élément en pause.

**Valeur :** identifiant de l’élément Audio

### Lire un fichier audio

**Identifiant :** `play_audio`

Lit un fichier audio une fois. Configurez l’action dans sa fenêtre : **Source audio**, **Canal audio** et **Volume de base** (jusqu’à 100 %).

- FancyMenu attend jusqu’à dix secondes que l’audio se charge.
- Ne fonctionne pas dans un [Ticker](/elements#ticker) qui s’exécute en arrière-plan (de façon asynchrone). FancyMenu affiche alors une erreur.

[**Arrêter tous les sons des actions**](#stop-all-action-audios) arrête les sons lancés par cette action.

### Arrêter tous les sons des actions

**Identifiant :** `stop_all_action_audios`

Arrête tous les sons lancés par [**Lire un fichier audio**](#play-audio). La lecture des éléments Audio, des sons de menu et des sons de bouton continue.

**Valeur :** aucune

### Définir le volume d’un élément vidéo

**Identifiant :** `set_video_element_volume`

Définit le volume d’un [élément Vidéo](/video), de `0.0` (0 %) à `1.0` (100 %).

**Valeur :** `video_element_identifier:volume`

### Définir le temps de lecture d’un élément vidéo

**Identifiant :** `set_video_element_play_time`

Passe à un moment précis d’un [élément Vidéo](/video), en millisecondes.

**Valeur :** `video_element_identifier:time_in_ms`, par exemple `intro_video:30000`

### Lire/mettre en pause un élément vidéo

**Identifiant :** `toggle_video_element_pause_state`

Met en pause un [élément Vidéo](/video) en cours de lecture ou reprend la lecture d’un élément en pause.

**Valeur :** identifiant de l’élément Vidéo

### Définir le volume de l’arrière-plan vidéo

**Identifiant :** `set_video_menu_background_volume`

Définit le volume d’un [arrière-plan vidéo de menu](/video), de `0.0` (0 %) à `1.0` (100 %).

**Valeur :** `background_identifier:volume`

> [!NOTE]
> Pour obtenir l’identifiant d’un arrière-plan de menu, faites un clic droit sur l’arrière-plan de l’éditeur, puis cliquez sur **Copier l’identifiant de l’arrière-plan**.

### Définir le temps de lecture de l’arrière-plan vidéo

**Identifiant :** `set_video_menu_background_play_time`

Passe à un moment précis d’un [arrière-plan vidéo de menu](/video), en millisecondes.

**Valeur :** `background_identifier:time_in_ms`

### Lire/mettre en pause l’arrière-plan vidéo

**Identifiant :** `toggle_video_menu_background_pause_state`

Met en pause un [arrière-plan vidéo de menu](/video) en cours de lecture ou reprend sa lecture s’il est en pause.

**Valeur :** identifiant de l’arrière-plan de menu

## Mondes et serveurs

### Rejoindre un serveur

**Identifiant :** `joinserver`

Se connecte à un serveur Minecraft.

**Valeur :** `adresse` ou `adresse:port`, par exemple `play.example.net`

Si aucun port n’est indiqué, `25565` est utilisé. Si un monde ou un serveur est déjà chargé, une erreur s’affiche. Les serveurs qui ne figurent pas dans la liste des serveurs y sont ajoutés.

### Entrer dans un monde

**Identifiant :** `loadworld`

Charge un monde solo.

**Valeur :** nom du dossier du monde dans `saves`, par exemple `Survival Island`

Ne fait rien si le monde indiqué n’existe pas. Si un monde ou un serveur est déjà chargé, une erreur s’affiche.

### Entrer dans le dernier monde ou rejoindre le dernier serveur

**Identifiant :** `join_last_world`

Charge le monde ou rejoint le serveur auquel le joueur a joué ou s’est connecté en dernier.

**Valeur :** aucune

Si un monde ou un serveur est déjà chargé, une erreur s’affiche. Si le serveur ne figure pas dans la liste des serveurs, il y est ajouté.

### Quitter le monde ou le serveur

**Identifiant :** `disconnect_server_or_world`

Quitte le monde ou le serveur et ouvre un menu.

**Valeur :** l’[identifiant d’écran](/screen-identifiers) du menu à ouvrir, par exemple `title_screen`

Fonctionne uniquement lorsqu’un monde est chargé. Les [interfaces personnalisées](/custom-guis) fonctionnent également. Si le menu ne peut pas être ouvert, l’écran titre s’ouvre.

## Chat et commandes

### Envoyer un message dans le chat ou exécuter une commande

**Identifiant :** `sendmessage`

Envoie un message dans le chat ou exécute une commande, comme si le joueur l’avait saisie.

**Valeur :** le message ou une commande précédée de `/`, par exemple `/spawn`

### Exécuter une commande en tant que serveur intégré

**Identifiant :** `execute_command_as_integrated_server`

En solo, exécute une commande en tant que serveur, quels que soient les droits du joueur ou l’état des triches.

**Valeur :** la commande, par exemple `/give @p minecraft:diamond 1`

> [!WARNING]
> Fonctionne uniquement en solo lorsque le monde n’est pas ouvert au LAN. Dans tous les autres cas, cette action ne fait rien.

### Coller dans le chat

**Identifiant :** `paste_to_chat`

Insère du texte dans le champ de saisie du chat lorsqu’un monde est chargé. Si le chat n’est pas ouvert, il s’ouvre avec le texte.

**Valeur :** `true:text` ajoute le texte à celui qui est déjà saisi ; `false:text` le remplace

### Afficher dans le chat [côté client]

**Identifiant :** `display_in_chat_client_side`

Affiche un message dans le chat que seul ce joueur peut voir. Rien n’est envoyé au serveur.

**Valeur :** le texte, avec des [codes de mise en forme](/text-formatting#minecraft-text-formatting) ou au format JSON de composant de texte Minecraft, par exemple `&aBienvenue !`

Ne fait rien si aucun monde n’est chargé.

## Variables et listes

### Définir la valeur d’une variable (variable FM)

**Identifiant :** `set_variable`

Définit une [variable](/variables).

**Valeur :** `variable_name:value`, par exemple `coins:100`

- Seul le premier `:` sépare le nom de la valeur.
- Les [variables de liste](/variables#text-and-list-variables) restent des listes : un tableau JSON comme `["a","b"]` devient leurs entrées ; tout autre texte devient leur unique entrée ; un texte vide vide la liste.

### Supprimer une variable (variable FM)

**Identifiant :** `delete_variable`

Supprime complètement une [variable](/variables). Toutes les autres variables sont conservées. Pour simplement la vider, utilisez [**Définir la valeur d’une variable (variable FM)**](#set-variable-value-fm-variable).

**Valeur :** nom de la variable

### Effacer toutes les variables (variable FM)

**Identifiant :** `clear_variables`

Supprime toutes les [variables](/variables), textuelles et de liste.

**Valeur :** aucune

### Ajouter à une liste (variable FM)

**Identifiant :** `add_to_list`

Ajoute une entrée à une [variable de liste](/variables#list-actions).

- **Variable de liste** : nom de la liste. Si aucune variable ne porte encore ce nom, l’action crée la liste.
- **Nouvelle entrée** : texte de l’entrée.
- **Index (facultatif)** : emplacement de l’entrée. Si ce champ est vide, l’entrée est ajoutée à la fin. Les entrées suivantes sont décalées d’une place.
- **Ignorer si déjà dans la liste** : n’ajoute rien si la liste contient déjà une entrée avec le même texte. **Ignorer la casse** considère que `Apple` et `apple` sont identiques.

### Définir une entrée de liste (variable FM)

**Identifiant :** `set_list_entry`

Remplace l’entrée à l’**Index** indiqué d’une [variable de liste](/variables#list-actions) par une **Nouvelle valeur**. Ne fait rien si la liste ne contient aucune entrée à cet index.

### Supprimer de la liste (variable FM)

**Identifiant :** `remove_from_list`

Supprime des entrées d’une [variable de liste](/variables#list-actions). **Supprimer** permet de choisir lesquelles :

- **Entrée à l’index** : l’entrée située à un index donné.
- **Première correspondance** : la première entrée correspondant exactement à la **Valeur à supprimer**.
- **Toutes les correspondances** : toutes les entrées correspondantes.

**Ignorer la casse** considère que `Apple` et `apple` sont identiques.

### Vider une liste (variable FM)

**Identifiant :** `clear_list`

Supprime toutes les entrées d’une [variable de liste](/variables#list-actions). La liste vide est conservée.

### Définir une liste (variable FM)

**Identifiant :** `set_list`

Remplace toutes les entrées d’une [variable de liste](/variables#list-actions). **Récupérer les entrées depuis** permet de choisir leur source :

- **Découper le texte** : divise le **Texte à découper** au niveau du **Séparateur**, par exemple `,`. Un séparateur vide découpe le texte à chaque retour à la ligne. **Supprimer les espaces superflus** retire les espaces au début et à la fin de chaque entrée ; **Ignorer les entrées vides** exclut les entrées vides.
- **Tableau JSON** : récupère les entrées d’un tableau comme `["Diamonds","Emeralds"]`, ou utilise `$$other_list` pour copier une autre liste. Tout autre texte devient l’unique entrée, et un texte vide vide la liste.

La fenêtre affiche un aperçu des entrées.

### Organiser une liste (variable FM)

**Identifiant :** `arrange_list`

Modifie l’ordre des entrées d’une [variable de liste](/variables#list-actions). **Ordre** :

- **Trier de A à Z** et **Trier de Z à A** : tri alphabétique.
- **Nombres, du plus petit au plus grand** et **Nombres, du plus grand au plus petit** : tri numérique. Les entrées qui ne sont pas des nombres sont déplacées à la fin.
- **Inverser l’ordre** : la dernière entrée devient la première.
- **Mélanger** : ordre aléatoire.
- **Supprimer les doublons** : ne conserve que la première occurrence de chaque valeur.

Pour toutes les actions sur les listes, l’index de la première entrée est `0` et `-1` correspond à la dernière. Le nom de la liste peut contenir des espaces réservés ; précédé de `$$`, il utilise la valeur de cette variable comme nom de liste. Les variables textuelles qui ont une valeur restent inchangées, et un avertissement est écrit dans le journal du jeu.

## Web et réseau

### Ouvrir une URL dans le navigateur

**Identifiant :** `openlink`

Ouvre un site Web dans le navigateur par défaut ou un nouveau courriel dans l’application de messagerie par défaut, sans demander de confirmation.

**Valeur :** le lien, par exemple `https://discord.gg/example`

- Les liens vers des sites Web commencent par `https://` ou `http://`.
- Les liens vers des courriels commencent par `mailto:` et peuvent renseigner les champs `to`, `cc`, `bcc`, `subject` et `body`, par exemple `mailto:feedback@example.com?subject=Modpack%20Feedback`. `%20` représente un espace.

N’utilisez que des liens auxquels vous faites confiance.

### Envoyer une requête HTTP

**Identifiant :** `send_http_request`

Envoie une requête Web en arrière-plan. La réponse peut être écrite dans le journal du jeu ou stockée dans une variable.

| Paramètre | Fonction |
|---|---|
| URL | Adresse HTTP ou HTTPS. |
| Méthode | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` ou `OPTIONS`. |
| Corps | Données à envoyer. Non envoyé avec les méthodes `GET` et `HEAD`. |
| Type de contenu | Valeur `Content-Type` du corps, par exemple `application/json`. |
| Délai d’expiration | Nombre de secondes à attendre pour la connexion et la réponse. |
| Consigner la réponse | Écrit la réponse dans le journal du jeu. |
| Variable de réponse | Stocke la réponse dans cette variable à sa réception. |
| Réponse sur une seule ligne | Supprime les retours à la ligne de la réponse avant de la stocker. |
| Authentification | Aucune, Basic, Bearer ou clé API. |
| En-têtes | En-têtes de requête supplémentaires. |

L’action suivante n’attend pas la réponse. Les réponses d’erreur sont également consignées et stockées. Ne mettez pas de mots de passe ni de jetons d’accès dans l’action : toute personne ayant accès à la disposition peut les lire.

### Envoyer des données FM au serveur

**Identifiant :** `send_fm_data_to_server`

Envoie des [données FM](/fm-data) au serveur, qui doit lui aussi disposer de FancyMenu.

**Valeur :** `data_identifier||data`

### Se connecter à un serveur distant

**Identifiant :** `connect_to_remote_server`

Se connecte à un serveur distant ou utilise la connexion déjà ouverte.

**Valeur :** adresse du serveur, par exemple `wss://example.com/ws`

Consultez [Communication avec un serveur distant](/remote-server-communication#url-modes) pour connaître les adresses compatibles.

### Envoyer des données à un serveur distant

**Identifiant :** `send_data_to_remote_server`

Envoie du texte à un serveur distant et établit d’abord une connexion si nécessaire.

**Valeur :** `server_address||data`

### Fermer la connexion à un serveur distant

**Identifiant :** `close_remote_server_connection`

Ferme une connexion à un serveur distant.

**Valeur :** son identifiant de requête, généralement `$$request_id` fourni par [**À la connexion au serveur distant**](/listeners#on-remote-server-connected)

### Fermer toutes les connexions aux serveurs distants

**Identifiant :** `close_all_remote_server_connections`

Ferme toutes les connexions aux serveurs distants ouvertes par FancyMenu.

**Valeur :** aucune

## Fichiers

Les actions sur les fichiers ne fonctionnent que dans le dossier du jeu (dossier de l’instance). Les chemins commençant par `.minecraft/` utilisent plutôt le dossier `.minecraft` par défaut, qui peut être différent.

Pour protéger l’ordinateur des joueurs :

- Les actions sur les fichiers ne peuvent créer que des fichiers de données, comme des fichiers de configuration, des images, des fichiers audio et des fichiers texte.
- Dans le dossier `mods`, elles ne peuvent que renommer les fichiers.
- Les fichiers du lanceur et de l’installation Minecraft elle-même peuvent être lus, mais pas modifiés.
- Certains dossiers du lanceur et du chargeur de mods sont interdits d’accès.

Lorsque FancyMenu bloque une opération, il affiche au joueur un avertissement indiquant ce qui a été bloqué et pourquoi.

### Créer un fichier dans le dossier du jeu

**Identifiant :** `create_file_in_game_dir`

Crée un fichier vide. Les dossiers manquants sont également créés. Un fichier existant reste inchangé.

**Valeur :** chemin du fichier, par exemple `config/mymodpack/first_start.txt`

### Supprimer un fichier ou un dossier du dossier du jeu

**Identifiant :** `delete_file_in_game_dir`

Supprime un fichier ou un dossier avec tout son contenu.

**Valeur :** chemin, par exemple `config/mymodpack/cache.txt`

Avec `*` à la fin, par exemple `config/downloads/*`, l’action supprime tous les fichiers directement dans le dossier, mais conserve le dossier et les sous-dossiers qu’il contient.

### Copier un fichier ou un dossier dans le dossier du jeu

**Identifiant :** `copy_file_in_game_dir`

Copie un fichier ou un dossier avec tout son contenu.

**Valeur :** `source||destination`, par exemple `config/presets/default.json||config/mymod/settings.json`

- Si la source se termine par `*`, par exemple `config/presets/*||config/mymod/`, tous les fichiers directement dans ce dossier sont copiés, mais pas les sous-dossiers. La destination doit alors être un dossier, qui sera créé si nécessaire.
- Aucun fichier n’est écrasé : si la destination existe déjà, l’action échoue.

### Déplacer un fichier ou un dossier dans le dossier du jeu

**Identifiant :** `move_file_in_game_dir`

Déplace un fichier ou un dossier avec tout son contenu.

**Valeur :** `source||destination`

Le `*` à la fin de la source fonctionne comme dans [**Copier un fichier ou un dossier dans le dossier du jeu**](#copy-filefolder-in-game-directory). Aucun fichier n’est écrasé.

### Renommer un fichier ou un dossier dans le dossier du jeu

**Identifiant :** `rename_file_in_game_dir`

Renomme un fichier ou un dossier. L’action échoue si un élément portant déjà le nouveau nom existe.

**Valeur :** `path||new_name`, par exemple `config/mymod/old_name.txt||new_name.txt`

Pour désactiver un mod, ajoutez `.disabled` à la fin du nom de son fichier :

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### Télécharger un fichier dans le dossier du jeu

**Identifiant :** `download_file_to_game_dir`

Télécharge un fichier dans un dossier, en arrière-plan.

**Valeur :** `url||target_folder`, par exemple `https://example.com/pack.zip||downloads`

- La deuxième partie doit être un dossier, et non un nom de fichier. FancyMenu récupère le nom depuis le téléchargement ou le lien.
- Un fichier portant le même nom est écrasé.
- Le listener [**À la fin du téléchargement d’un fichier via une action**](/listeners#on-file-downloaded-via-action) s’exécute une fois le téléchargement terminé ou en cas d’échec. En cas de succès, `$$target_file_path` contient le chemin du fichier enregistré.

### Extraire un fichier ZIP dans le dossier du jeu

**Identifiant :** `extract_zip_file_in_game_dir`

Extrait un fichier ZIP dans un dossier, en arrière-plan.

**Valeur :** `zip_path||target_folder`, par exemple `downloads/pack.zip||resourcepacks/MyPack`

Les fichiers portant le même nom sont remplacés et aucun dossier supplémentaire portant le nom du ZIP n’est créé. Le listener [**À la fin de l’extraction d’un ZIP via une action**](/listeners#on-zip-extracted-via-action) s’exécute lorsque l’opération est terminée. N’extrayez que des fichiers ZIP auxquels vous faites confiance.

### Ouvrir un fichier ou un dossier du dossier du jeu

**Identifiant :** `open_file_folder_in_game_dir`

Ouvre un dossier dans le gestionnaire de fichiers ou un fichier avec le programme associé par le système.

**Valeur :** chemin, par exemple `screenshots`

Cette action ouvre les dossiers et les types de fichiers suivants :

| Type | Extensions de fichier |
|---|---|
| Images | `png`, `apng`, `jpg`, `jpeg`, `jpe`, `jfif`, `gif`, `bmp`, `webp`, `tif`, `tiff`, `ico`, `avif`, `heic`, `heif`, `tga` |
| Audio | `mp3`, `ogg`, `oga`, `opus`, `wav`, `flac`, `m4a`, `aac`, `aif`, `aiff`, `mid`, `midi` |
| Vidéo | `mp4`, `m4v`, `webm`, `mkv`, `mov`, `avi`, `ogv`, `mpg`, `mpeg` |
| Texte et configurations | `txt`, `log`, `json`, `json5`, `jsonc`, `md`, `toml`, `yml`, `yaml`, `properties`, `cfg`, `conf`, `ini`, `mcmeta`, `lang`, `snbt`, `mcfunction`, `fsh`, `vsh`, `glsl` |

Pendant les 10 secondes qui suivent l’ouverture, les actions sur les fichiers ne peuvent ni modifier, ni déplacer, ni supprimer le fichier ouvert ou les dossiers qui le contiennent.

### Écrire dans un fichier du dossier du jeu

**Identifiant :** `write_file_in_game_dir`

Écrit du texte dans un fichier. Le fichier et ses dossiers sont créés si nécessaire.

**Valeur :** `path|||text|||append`, par exemple `config/mymodpack/log.txt|||Joined the server\n|||true`

`\n` commence une nouvelle ligne. Si `append` est défini sur `true`, le texte est ajouté à la fin du fichier ; s’il est défini sur `false`, le contenu est remplacé.

### Sélectionner un fichier sur le système

**Identifiant :** `select_file_to_game_dir`

Ouvre le sélecteur de fichiers du système et copie le fichier choisi dans le dossier du jeu.

**Valeur :** `target_path|||filter_name|||extensions|||overwrite`, par exemple `config/fancymenu/assets/background.png|||Images|||png;jpg|||true`

- `target_path` correspond au chemin complet de la copie, nom de fichier compris.
- Séparez les extensions par `;` ou `,`. Si aucune extension n’est indiquée, tous les fichiers peuvent être sélectionnés.
- Si `overwrite` est défini sur `false`, l’action échoue si le fichier existe déjà.

Le listener [**Après la sélection d’un fichier**](/listeners#on-file-selected) s’exécute lorsque le fichier est copié, que le sélecteur est fermé sans sélection ou qu’une erreur se produit.

## Jeu et FancyMenu

### Quitter Minecraft

**Identifiant :** `quitgame`

Ferme le jeu.

**Valeur :** aucune

### Définir une option Minecraft

**Identifiant :** `edit_minecraft_option`

Modifie une option Minecraft, comme la distance d’affichage ou l’échelle de l’interface.

**Valeur :** `option_name:value`, par exemple `renderDistance:12`

Consultez [Options Minecraft](/minecraft-options) pour connaître les noms des options.

### Imiter une touche

**Identifiant :** `mimic_keybind`

Appuie sur une touche de Minecraft, comme la touche pour sauter ou s’accroupir, et peut la maintenir enfoncée.

**Valeur :** `keybind|||hold|||duration_ms`, par exemple `key.jump|||false|||1000`

| Partie | Description |
|---|---|
| `keybind` | Identifiant de la touche, par exemple `key.jump` ou `key.sneak`. |
| `hold` | `true` maintient la touche enfoncée ; `false` appuie une fois dessus. |
| `duration_ms` | Durée pendant laquelle la touche est maintenue, en millisecondes. Valeur par défaut : `1000`. |

### Gérer un pack de ressources

**Identifiant :** `manage_resource_pack`

Active ou désactive un pack de ressources. Configurez l’action dans sa fenêtre :

- **Pack de ressources cible** : nom du pack tel qu’il apparaît dans l’écran des packs de ressources. Les majuscules et les minuscules ne sont pas prises en compte.
- **Mode d’action** : **Activer**, **Désactiver** ou **Basculer**.
- **Recharger les ressources** : recharge les packs de ressources immédiatement après la modification. Désactivez cette option pour les recharger plus tard, par exemple avec [**Recharger les packs de ressources**](#reload-resource-packs).

Les packs nécessaires au jeu ne peuvent pas être désactivés.

### Recharger les packs de ressources

**Identifiant :** `reload_resource_packs`

Recharge les packs de ressources, comme avec `F3 + T`. Pendant les cinq secondes qui suivent un rechargement, l’action ne fait rien afin d’éviter les rechargements répétés.

**Valeur :** aucune

### Recharger FancyMenu

**Identifiant :** `reloadmenu`

Recharge les dispositions, les [interfaces personnalisées](/custom-guis), les [panoramas](/panoramas), les [diaporamas](/slideshows), les paramètres et les fichiers de FancyMenu. Les packs de ressources ne sont pas rechargés.

**Valeur :** aucune

> [!WARNING]
> Le rechargement prend un instant. Utilisez cette action sur un bouton, jamais dans un [Ticker](/elements#ticker) ni dans un [listener](/listeners) qui s’exécute fréquemment.

### Démarrer un planificateur

**Identifiant :** `start_scheduler`

Démarre un [planificateur](/schedulers).

**Valeur :** identifiant du planificateur

### Arrêter un planificateur

**Identifiant :** `stop_scheduler`

Arrête un [planificateur](/schedulers).

**Valeur :** identifiant du planificateur

### Copier du texte dans le presse-papiers

**Identifiant :** `copytoclipboard`

Copie du texte dans le presse-papiers.

**Valeur :** le texte, par exemple `play.example.net`

### Écrire dans le journal du jeu

**Identifiant :** `print_to_log`

Écrit une ligne dans le journal du jeu. Utile pour vérifier ce que fait un script.

**Valeur :** le texte
