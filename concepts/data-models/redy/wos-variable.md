---
title: "Variable WOS"
parent: "Modèles REDY"
grand_parent: "Modèles de données"
api_model: redy/WosVariable
nav_order: 1
---

# Variable WOS

Objet qui représente une *variable WOS* d'un REDY : c'est ce qu'un [fournisseur de variable]({{ site.baseurl }}/concepts/actor-types/redy/wos-variable-source.html) place dans sa donnée (`data`) quand aucun champ n'est choisi, et ce que renvoie le magasin de données REDY.

{% include script_api/legend.md %}

# Champs

{% include script_api/model_fields.md model=page.api_model %}

# Enfants (`children`)
{: #children }

`children` n'est pas un champ de l'objet : c'est une valeur de la propriété *Champ* (`fieldName`), libellée *Enfants* dans Studio, d'un [fournisseur de variable]({{ site.baseurl }}/concepts/actor-types/redy/wos-variable-source.html), d'un [fournisseur de variable relative]({{ site.baseurl }}/concepts/actor-types/redy/wos-relative-variable-source.html) ou d'une [liaison de type fournisseur de variable]({{ site.baseurl }}/concepts/binding.html#la-liaison-de-type-de-source-fournisseur-de-variable).

Avec cette valeur, le fournisseur charge les descendants de la variable (sur 3 niveaux), puis place dans sa donnée (`data`) un tableau des variables WOS enfants directes. Chaque élément est une variable WOS, avec les champs décrits plus haut. À chaque rafraîchissement, les enfants sont rechargés.

- La donnée vaut `null` si la variable n'est pas trouvée.
- La donnée est un tableau vide si la variable n'a pas d'enfant.
- Le nombre d'enfants est donné par `childrenSize` (*Nb. d'enfant*).

Par script, sans fournisseur, le [magasin REDY]({{ site.baseurl }}/concepts/scripts/reference/data-store.html) donne le même résultat :

```js
const redy = context.dataStores.redy;
const variable = await redy.loadWosVariableChildren(':easy.RESS');
const children = redy.childrenOfVariable(variable);
```
