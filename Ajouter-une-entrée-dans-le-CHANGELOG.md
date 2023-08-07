# Introduction :

Le changelog permet d'identifier facilement les changements apporter par une nouvelle version.
Les règles édictées ici sont issue de ce qui se fait déjà sur `openfisca-france` et du standard [Common Changelog](https://common-changelog.org/).

# Description :

## 1 - le header
`## <version> - <date> ([#<numméro pr>](<url_pr>))`


## 2 - La notice (Optionel)

La notice est optionelle est vient remplir plusieurs fonctions.

Il arrive que la release en question necessite une lecture particulière, détaillée à un autre endroit (issues, conversations, poste de blog ou encore un fichier `UPGRADING.md` dont nous n'avons pas encore besoin).

La notice permet de renvoyer le lecteur vers ces informations essentielles.

Elle peut aussi permettre de clarifier une information essentielle, sans faire référence à un document externe.

Vous pouvez voir un exemple pour la version `6.0.0`.

**C'est un paragraphe d'une seule phrase, en _italique_**

C'est la même défition que la [La notice Common Changelog](https://common-changelog.org/#23-notice) 

## 3 - La qualification des changements

```
- Évolution du système socio-fiscal. | Amélioration technique. | Correction d'un crash. | Changement mineur.
- Périodes concernées : toutes. | jusqu'au JJ/MM/AAAA. | à partir du JJ/MM/AAAA.
- Zones impactées : `chemin/vers/le/fichier/contenant/les/variables/impactées`.
```

## 4 - Les changements 

On explicites les changements en **4 catégories** différentes:

```
- Changé.es - pour les changements apportés à des fonctionnalités existantes.
- Ajouté.es - Pour les ajouts de nouvelles fonctionnalités
- Retiré.es - Pour le retrait de fonctionnalités
- Corrigé.es - Pour la correction de problèmes
```

On présente les catégorie avec un titre Markdown de 3ième niveau, et on liste les modifications. Exemple :
```
### Changées

- Met à jour les valeurs du SMIC avec les valeurs de 2023
- ...
- ...
```

**Les modifications sont triées** : D'abord les **breaking changes** puis par ordre d'importance.

Ce sont les mêmes règles que celles des ([Change groups de common-changelog](https://common-changelog.org/#24-change-group))

# Détails :

## Les préfixes :

Comme dans le changelog de la version `6.0.0` proposée ici, on peut voir le préfixe **breaking** qui va mettre en avant un changement particulier, ici changement qui entraine une incompatibilité avec les versions antérieures.

On peut utiliser les [autre préfix common changelog](https://common-changelog.org/#244-prefixes)