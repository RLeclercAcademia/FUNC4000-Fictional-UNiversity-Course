# Module 1

Les tests unitaires

## Table des matières

- [Qu'est-ce qu'un test unitaire?](#quest-ce-quun-test-unitaire)
- [Les objectifs des tests unitaires](#les-objectifs-des-tests-unitaires)
- [Les critères d'un bon test unitaire](#les-critères-dun-bon-test-unitaire)
- [Convention de nommage](#convention-de-nommage)
- [Pattern Given-When-Then](#pattern-given-when-then)

## Qu'est-ce qu'un test unitaire?

Un test unitaire est une méthode de tester une unité de code en isolation, c'est-à-dire la plus petite composante logicielle qu'on peut tester de manière indépendante. Généralement, ce sera une méthode de classe. Avec les tests unitaires, on veut tester chaque unité composant notre programme. Les tests ne doivent pas avoir dépendances entre eux.​

## Les objectifs des tests unitaires

On doit se poser une question bien simple: à quoi sert un test unitaire dans le contexte de notre objectif de qualité logicielle? Que veut-on tester et pour répondre à quel besoin?​ Un test unitaire vise:

- À valider le comportement;​

- À trouver et comprendre rapidement ce qui est en erreur (points de défaillances);​

- À documenter clairement le comportement d’une classe, c-à-d la manière d'utiliser le contrat offert par ladite classe; c'est ici que le nom donné au test importe en étant explicite et révélateur.​

## Les critères d'un bon test unitaire

Un test unitaire doit respecter certains critères:​

- Être indépendant (pas de couplage);​

- Très rapide (ms) et ce sur l'ensemble de la pyramide de tests;​

- Réalisé en boîte noire, sans connaître l'état ou le comportement d'une autre classe (on se fie juste au contrat de la classe testée).​

- Avoir une seule raison d'échouer : le comportement testé(l'assertion logique)​

## Convention de nommage

Comment nomme-t-on un test? Il y a 3 sections au nom d’un test:​

- Les valeurs d’entrées ou bien l’état initial;​

- L’unité que nous allons tester (ex: le nom d’une méthode);​

- Le résultat attendu.​

- Exemple: `func initialStateInputs _operation_shouldDoSomething();​`

## Pattern Given-When-Then

Une pattern populaire pour le nommage des tests, initialement suggéré par Daniel Terhorst-North et Chris Matts en 2006 dans la méthodologie de Behavior-Driven Development(BDD),  est de nommer nos tests en fonction du groupe de clauses Given-When-Then. Given décrit une pré-condition, ou état initial, avant le test. When décrit une action effectuée. Then décrit la résultante de l'action prise dans la clause When. Ainsi, la signature d'un test fictif pourrait prendre la forme suivante:

```Java
@Test
public void givenAValidPassword_whenVerifyPassword_thenReturnsTrue() { ... };
```
