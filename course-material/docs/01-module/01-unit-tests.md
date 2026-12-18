# Module 1

Les tests unitaires

## Table des matières

- [Les tests unitaires](#les-tests-unitaires)
  - [Qu'est-ce qu'un test unitaire?](#quest-ce-quun-test-unitaire)
  - [Les objetifs des tests unitaires](#les-objetifs-des-tests-unitaires)
  - [Comment réaliser un test unitaire?](#comment-réaliser-un-test-unitaire-en-test-driven-development)
  - [Les critères d'un test unitaire](#les-critères-dun-test-unitaire)
  - [Conventions Given-When-Then et Arrange-Act-Assert](#conventions-given-when-then-et-arrange-act-assert)

## Les tests unitaires

Abordons les tests unitaires.

### Qu'est-ce qu'un test unitaire?

Un test unitaire est une méthode de tester une unité de code en isolation, c'est-à-dire la plus petite chose qu'on peut tester ne boîte noire, soit une classe (parfois une méthode). On veut tester chaque unité de manière indépendante; les tests n'ont pas de dépendances entre eux.​

### Les objetifs des tests unitaires

On doit se poser une question bien simple: à quoi sert un test unitaire dans le contexte de notre objectif de qualité logicielle? Que veut-on tester et pour répondre à quel besoin?​ Un test unitaire vise:

- À valider le comportement;​

- À trouver et comprendre rapidement ce qui est en erreur (points de défaillances);​

- À documenter clairement le comportement d’une classe, c-à-d la manière d'utiliser le contrat offert par ladite classe; c'est ici que le nom donné au test importe en étant explicite et révélateur.​

### Comment réaliser un test unitaire en Test-Driven Development?

Est-ce qu'on réalise un test unitaire avant d'écrire le code principal ou après? Lorsqu'on écrit les tests unitaires avant le code principal, on fait ce qu'on nomme du Test Driven Development (TDD) (développement piloté par test). Le TDD est considéré comme une discipline qui utilise les tests comme outil de design.​
​
Semble contre-intuitif, mais fait plus de sens dans un contexte d'agilité. En effet, lorsqu'on élabore les stories, c'est le moment de définir les critères de succès et les cas d'essais. Ces cas d'essais nous servent de base pour nos tests et c'est ceux-ci qui nous servent à valider nos critères de succès.​

Le processus mental typique d’un développeur:​

- Réfléchir, tout d’abord, au changement que l’on doit apporter au code pour implémenter une nouvelle fonctionnalité;​

- Lorsque la fonctionnalité est terminée, généralement on écrit un test pour valider que ce qui a été programmé fonctionne correctement.​

Avec le TDD, c’est complètement l’inverse du processus mental typique. Cela peut sembler de prime abord contre-intuitif mais l’objectif est:​

- De réfléchir à des morceaux de test ou à des validations que nous devons effectuer avant d’écrire le code;​

- De toujours avoir une idée de ce que le code doit faire, il est donc possible de valider son comportement;​

- D’écrire le code.​

Ainsi, le TDD nous impose un cycle de trois étapes typiques:​

1. On écrit un test qui échoue, ceci est la phase rouge! Le test pourrait ne pas être terminé (ex: erreur de compilation) et c'est ok à cette phase.​

2. On écrit le minimum de code pour faire passer le test, ceci est la phase verte!​

3. On réusine le code, ceci est la phase bleue! On met le code plus propre et on améliore le design du test.​​

Finalement, on itère à travers ces 3 étapes jusqu’à ce que la tâche soit terminée.​

### Les critères d'un test unitaire

Un test unitaire doit respecter certains critères:​

- Être indépendant (pas de couplage);​

- Très rapide (ms) et ce sur l'ensemble de la pyramide de tests;​

- Réalisé en boîte noire, sans connaître l'état ou le comportement d'une autre classe (on se fie juste au contrat de la classe testée).​

- Avoir une seule raison d'échouer : le comportement testé(l'assertion logique)​

Comment nomme-t-on un test? Il y a 3 sections au nom d’un test:​

- Les valeurs d’entrées ou bien l’état initial;​

- L’unité que nous allons tester (ex: le nom d’une méthode);​

- Le résultat attendu.​

- Exemple: `func initialStateInputs _operation_shouldDoSomething();​`

### Conventions Given-When-Then et Arrange-Act-Assert

Une convention populaire pour le nommage des tests, initialement suggéré par Daniel Terhorst-North et Chris Matts en 2006 dans la méthodologie de Behavior-Driven Development(BDD),  est de nommer nos tests en fonction du groupe de clauses Given-When-Then. Given décrit une pré-condition, ou état initial, avant le test. When décrit une action effectuée. Then décrit la résultante de l'action prise dans la clause When. Ainsi, la signature d'un test fictif pourrait prendre la forme suivante:

```Java
@Test
public void givenAValidPassword_whenVerifyPassword_thenReturnsTrue() { ... };
```
