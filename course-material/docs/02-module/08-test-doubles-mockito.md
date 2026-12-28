# Module 2

Les doublures et Mockito

## Table des matières

- [Tests: les doublures et Mockito](#tests-les-doublures-et-mockito)
- [Types de doublures](#types-de-doublures)

## Tests: les doublures et Mockito

Une doublure est un mécanisme par lequel on cherche à isoler un test de toute dépendance externe. Par exemple, si nous effectuons un test pour la classe A, et que celle-ci a une dépendance avec la classe B, alors nous ferons une doublure (un fake) de la classe B, afin de circonscrire notre test. Les doublures ne sont pas requises dans tous les cas. Trop de doublures augmente la fragilité des tests, et l'inverse est aussi vrai.

Trois raisons d'utiliser des doublures:

1. Isoler: pour isoler le comportement testé de quelconques dépendances externes;
2. Vérifier: vérifier les interactions;
3. Piloter: piloter ou contextualiser diverses situations;

## Types de doublures

Il y a quatre types de doublures:

1. Dummy: besoin d'un objet pour que la compilation réussisse, mais on n'utilise pas l'objet autrement (ex: un objet passé dans un constructeur);

2. Stub: un fournisseur de données (appel de méthode sur un objet);

3. Mock: pour le design d'interactions, simuler une dépendance que l'on doit exclure du test, et définir les comportements attendus;

4. Fake: objet servant à simuler la logique
