---
title: "Contrôles"
parent: Concepts
since:
  studio: 1.10.0
---

{% include table_of_content.html %}

# Contrôles

Le panneau **Contrôles** liste ce que Synapps Studio détecte pendant que vous construisez votre projet, principalement des problèmes : un script qui échoue, une scène introuvable, un chemin de requêteur inexistant, un enregistrement qui n'a pas abouti…

Pour chaque contrôle, il indique son type, l'endroit où il se trouve et un message qui le décrit. Un clic suffit pour ouvrir la scène, le composite ou le style concerné et sélectionner l'acteur en cause.

![Panneau Contrôles ouvert sous la prévisualisation](../assets/concepts/checks/panel.png)

{: .info }
> Les contrôles des acteurs sont détectés lors de leur affichage dans la prévisualisation. Les contrôles d'une scène, d'un composite ou d'un style n'apparaissent donc qu'après son ouverture dans le designer. Ils restent listés après la fermeture de son onglet, jusqu'à la fermeture du projet.
>
> Les contrôles ne sont pas enregistrés dans le projet : à sa prochaine ouverture, la liste repart de zéro.

# Ouvrir le panneau

Dans le designer d'une scène, d'un composite ou d'un style, le pied de page affiche le nombre de contrôles de chaque type. Une icône prend la couleur de son type dès qu'au moins un contrôle de ce type est présent.

- Survoler ce bouton affiche le détail des nombres par type.
- Cliquer dessus ouvre le panneau **Contrôles** sous la prévisualisation.
- Cliquer à nouveau le ferme.

Pour donner plus ou moins de place au panneau, faites glisser la séparation entre la prévisualisation et le panneau.

![Bouton des contrôles dans le pied de page, avec son infobulle](../assets/concepts/checks/footer-button.png)

# Lire un contrôle

Chaque ligne du panneau présente un contrôle :

```
[Erreur]  dans  Accueil > Menu > btnValider    Erreur dans l'événement « onClick » : ...    ⧉
```

1. **Le type**, entre crochets et en couleur.
2. **Le chemin** : les scènes et composites traversés, depuis la scène, le composite ou le style ouvert dans le designer jusqu'à l'acteur concerné.
3. **Le message**, qui décrit le contrôle.
4. **Le bouton de copie**, qui copie le message dans le presse-papiers, par exemple pour le transmettre au support.

## Types de contrôles

| Type | Couleur | Signification |
| ------- | ------- | ------------- |
| **Erreur** | Rouge | Un élément ne fonctionne pas : un script a échoué, une scène est introuvable, un enregistrement n'a pas abouti. |
| **Avertissement** | Orange | Un élément fonctionne en mode dégradé ou risque de ne pas donner le résultat attendu : un chemin de requêteur introuvable, un style manquant. |
| **Info** | Blanc | Une information utile, sans conséquence sur le fonctionnement. |

Les contrôles sont triés par type : les erreurs d'abord, puis les avertissements, puis les informations.

## Messages longs

Lorsqu'un message est trop long pour la largeur du panneau, il est coupé. Survolez-le pour le lire en entier dans une infobulle.

## Chemins longs

Lorsque le chemin est trop long, seuls le premier et le dernier élément restent visibles, séparés par `...`. Cliquez sur `...` pour afficher la liste des scènes et composites masqués.

## Problème présent à plusieurs endroits

Une même scène ou un même composite peut être affiché à plusieurs endroits : un composite placé dans plusieurs scènes, ou une scène affichée par un acteur *Écran*.

Si l'un de ses acteurs rencontre un problème, celui-ci n'apparaît qu'une seule fois dans la liste. Le chemin indiqué est celui qui passe par le moins de scènes et de composites.

Par exemple, le composite *Menu* est placé directement dans la scène *Accueil*, et dans la scène *Réglages* à l'intérieur du composite *Panneau*. Un problème sur son bouton *btnValider* apparaît une seule fois, avec le chemin `Accueil > Menu > btnValider`.

Corriger la scène ou le composite qui contient l'acteur corrige le problème partout.

# Aller à l'origine d'un problème

Les noms du chemin sont cliquables :

- **un nom de scène, de composite ou de style** ouvre son onglet dans le designer ;
- **le nom de l'acteur** ouvre la scène ou le composite qui le contient et sélectionne l'acteur : ses propriétés s'affichent dans l'inspecteur.

{: .info }
> Une fois le problème corrigé, le contrôle disparaît de lui-même de la liste. Vous n'avez rien à supprimer à la main.

# Filtrer les contrôles

## Par type

À droite du titre du panneau, un bouton par type indique le nombre de contrôles de ce type. Tous les boutons sont actifs à l'ouverture du panneau.

- Cliquer sur un bouton actif masque les contrôles de ce type.
- Cliquer à nouveau les affiche.

Au moins un type reste toujours affiché : le dernier bouton actif ne peut pas être désactivé.

## Par scène, composite ou style

La liste déroulante à côté des boutons propose :

- **Tous** (par défaut) : les contrôles de tout le projet ;
- le nom de chaque scène, composite ou style où des contrôles ont été détectés : seuls ses contrôles sont affichés.

Les nombres affichés sur les boutons de type suivent l'élément choisi.

# Repérer les nouveaux contrôles

Lorsque de nouveaux contrôles apparaissent, par exemple après une modification ou à l'ouverture d'une scène, ils sont signalés par une **pastille blanche** et placés en haut de la liste.

Si un nouveau contrôle est masqué par le filtre de type, la pastille apparaît sur le bouton de ce type. Cliquez sur le bouton pour afficher le contrôle.

Les pastilles disparaissent à votre modification suivante dans le designer, ou lorsque vous annulez une modification (`Ctrl+Z`). Celles des boutons de type restent tant que les contrôles qu'elles signalent sont masqués.

{: .info }
> Un problème corrigé puis réapparu plus tard est de nouveau signalé comme nouveau.

# Exemples de contrôles

| Message | Type | Que faire ? |
| ------- | ------- | ----------- |
| Erreur dans l'événement « … » : … | Erreur | Ouvrir le script de l'événement indiqué sur l'acteur et corriger l'erreur décrite après les deux-points. |
| La scène « … » est introuvable. | Erreur | Vérifier la scène choisie dans l'acteur *Écran* : elle a peut-être été renommée ou supprimée. |
| Le chargement de la scène « … » a échoué : … | Erreur | Ouvrir la scène indiquée pour y rechercher l'erreur. |
| L'initialisation de l'acteur a échoué : … | Erreur | Vérifier les propriétés de l'acteur, en particulier celles citées dans le message. |
| L'enregistrement de « … » a échoué : … | Erreur | Le [fichier inclus](./project/includes.md) indiqué n'a pas été enregistré. Vérifier que le dossier du projet est accessible en écriture, puis enregistrer à nouveau. |
| Chemin du requêteur introuvable : « … » | Avertissement | Vérifier le chemin du requêteur : il n'existe pas sur l'hôte connecté. |
| Reflet introuvable : « … » | Avertissement ou erreur | Vérifier le chemin du reflet dans la liaison de l'acteur. En avertissement, il n'existe pas dans les données du requêteur ; en erreur, l'acteur est autonome et le reflet n'existe pas sur le REDY. |
| Le style « … » est introuvable. | Avertissement | L'acteur s'affiche avec le style par défaut. Choisir un style existant pour l'acteur, ou recréer le style. |
| Impossible de se connecter à l'hôte : … | Avertissement | Vérifier l'[hôte](./project/hosts.md) du projet et sa connexion. La prévisualisation fonctionne en mode dégradé tant que l'hôte est injoignable. |
