---
title: "Taux de performance"
parent: "Applications"
grand_parent: "REDY"
api_type: redy/performance-rate
nav_order: 4
---

# Taux de performance

L'acteur *Taux de performance* affiche le dernier Taux de Performance calculé par le REDY, dans une demi-jauge : orange sous 80 %, vert à partir de 80 %. Le titre au-dessus de la jauge est celui du REDY, dans la langue de la synapp.

Le taux est chargé à l'affichage de l'acteur. Tant qu'aucun calcul n'a été fait sur le REDY, la jauge reste vide et affiche « - ». La propriété _Afficher la date du dernier calcul_ ajoute la date du calcul sous la jauge.

{: .info }
Sur un REDY qui n'a pas la fonction Taux de Performance, la jauge reste vide et le titre n'est pas affiché.

{% include table_of_content.html %}

{% include script_api/legend.md %}

# Propriétés
{: #proprietes }

{% include script_api/properties.md type=page.api_type %}

# Informations
{: #informations }

Accessibles par script, via `this` dans un script de l'acteur ou `context.getActor('clé')` depuis un autre acteur.

{% include script_api/fields.md type=page.api_type %}

# Hérite de
{: #herite-de }

{% include script_api/inherits.md type=page.api_type %}
