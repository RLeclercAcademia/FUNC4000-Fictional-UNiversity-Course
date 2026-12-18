# Module 1
Les tests unitaires, le TDD, analyse de tests

# Table des matières
- [Les tests unitaires](#les-tests-unitaires)
	- [Qu'est-ce qu'un test unitaire?](#quest-ce-quun-test-unitaire)
	- [Les objetifs des tests unitaires](#les-objetifs-des-tests-unitaires)
	- [Comment réaliser un test unitaire?](#comment-réaliser-un-test-unitaire-en-test-driven-development)
	- [Les composantes d'un test unitaire](#les-composantes-dun-test-unitaire)
	- [Conventions Given-When-Then et Arrange-Act-Assert](#conventions-given-when-then-et-arrange-act-assert)
	- [Exemple de TDD avec une pile](#exemple-de-tdd-avec-une-pile)
- [Exercices d'analyse: critique de tests unitaires](#exercices-danalyse-critique-de-tests-unitaires)
    - [Exercice 1](#exercice-1)
- [Ressources supplémentaires](#ressources-supplémentaires)


# Les tests unitaires


## Qu'est-ce qu'un test unitaire?

Un test unitaire est une méthode de tester une unité de code en isolation, c'est-à-dire la plus petite chose qu'on peut tester ne boîte noire, soit une classe (parfois une méthode). On veut tester chaque unité de manière indépendante; les tests n'ont pas de dépendances entre eux.​

## Les objetifs des tests unitaires


## Comment réaliser un test unitaire en Test-Driven Development?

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

## Les composantes d'un test unitaire

On doit se poser une question bien simple: à quoi sert un test unitaire dans le contexte de notre objectif de qualité logicielle? Que veut-on tester et pour répondre à quel besoin?​ Un test unitaire vise:

- À valider le comportement;​

- À trouver et comprendre rapidement ce qui est en erreur (points de défaillances);​

- À documenter clairement le comportement d’une classe, c-à-d la manière d'utiliser le contrat offert par ladite classe; c'est ici que le nom donné au test importe en étant explicite et révélateur.​

De plus, un test unitaire doit respecter certains critères:​

- Être indépendant (pas de couplage);​

- Très rapide (ms) et ce sur l'ensemble de la pyramide de tests;​

- Réalisé en boîte noire, sans connaître l'état ou le comportement d'une autre classe (on se fie juste au contrat de la classe testée).​

- Avoir une seule raison d'échouer : le comportement testé(l'assertion logique)​

Comment nomme-t-on un test? Il y a 3 sections au nom d’un test:​

- Les valeurs d’entrées ou bien l’état initial;​

- L’unité que nous allons tester (ex: le nom d’une méthode);​

- Le résultat attendu.​

- Exemple: `func initialStateInputs _operation_shouldDoSomething();​`

## Conventions Given-When-Then et Arrange-Act-Assert

Une convention populaire pour le nommage des tests, initialement suggéré par Daniel Terhorst-North et Chris Matts en 2006 dans la méthodologie de Behavior-Driven Development(BDD),  est de nommer nos tests en fonction du groupe de clauses Given-When-Then. Given décrit une pré-condition, ou état initial, avant le test. When décrit une action effectuée. Then décrit la résultante de l'action prise dans la clause When. Ainsi, la signature d'un test fictif pourrait prendre la forme suivante:

```Java
@Test
public void givenAValidPassword_whenVerifyPassword_thenReturnsTrue() { ... };
```
Pour ce qui est du test à proprement parler, un pattern populaire est celui du Arrange-Act-Assert(AAA), initialement suggéré par Bill Wake en 2001, puis reprise dans le livre populaire de Kent Beck, Test Driven Development By Exemple, en 2002. Essentiellement, le pattern suggère de structurer nos tests en suivant trois phases distinctes:

1. Arrange: on prépare le code à tester(autrement dit une ou plusieurs pré-conditions, ou l'état initial). Généralement, il s'agit de créer des instances de classes, initialiser des variables, configurer un doublon(mock), etc.

2. Act: on effectue l'action que l'on veut tester, Généralement, il s'agit de l'appel d'une méthode de classe, préparée dans la phase précédente. Le but est d'exécuter l'action qui produira le résultat désiré à la prochaine phase.

3. Assert: on vérifie que le résultat correspond à nos attentes(l'assertion logique). Généralement, on utilise des méthodes d'assertions pour comparer le résultat attendu au résultat réel, donc on parle de vérifier une valeur de retour, de valider que l'état d'un objet a changé, de valider qu'une exception fut levée, etc.

Ce pattern améliore grandement la lisibilité et la maintenabilité de nos tests unitaires et complémente le Given-When-Then.

```Java
@Test
public void givenAValidPassword_whenVerifyPassword_thenReturnsTrue() {
    // Arrange
    Password password = new Password(VALID_PASSWORD);
    // Act
    boolean isPasswordValid = passwordValidator.isValid(password);
    // Assert
    assertTrue(isPasswordValid);
}



```

## Le Test-Driven Development(TDD)


# Exemple de TDD avec une pile

Exemple du processus TDD avec une pile.

```Java
// ** PHASE ROUGE **
public class StackTest {

    @Test
    public void stack_withNothing_shouldBeEmpty() {
        Stack stack = new Stack();
    }
}

// ** PHASE VERTE **
public class Stack {}

// ** PHASE BLEUE **
// Rien à faire à ce stade-ci

// ** PHASE ROUGE **
public class StackTest {

    @Test
    public void stack_withNothing_shouldBeEmpty() {
        Stack stack = new Stack();

        assertTrue(stack.isEmpty());
    }
}

// ** PHASE VERTE **
public class Stack {
    
    public boolean isEmpty() {
        return true;
    }
}

// ** PHASE BLEUE **
// Rien à faire à ce stade-ci

// ** PHASE ROUGE **
public class StackTest {

    @Test
    public void stack_withNothing_shouldBeEmpty() {
        Stack stack = new Stack();

        assertTrue(stack.isEmpty());
    }

    @Test
    public void stack_withOneElement_shouldNotBeEmpty() {
        Stack stack = new Stack();
        stack.push(1);
    }
}

// ** PHASE VERTE **
public class Stack {

    public boolean isEmpty() {
        return true;
    }

    public void push(int i) { 

    }
}

// ** PHASE BLEUE **
public class Stack {

    public boolean isEmpty() {
        return true;
    }

    public void push(int element) { 
        
    }
}

// ** PHASE ROUGE **
public class StackTest {

    @Test
    public void stack_withNothing_shouldBeEmpty() {
        Stack stack = new Stack();

        assertTrue(stack.isEmpty());
    }

    @Test
    public void stack_withOneElement_shouldNotBeEmpty() {
        Stack stack = new Stack();
        
        stack.push(1);

        assertFalse(stack.isEmpty());
    }
}

// ** PHASE VERTE **
public class Stack {

    private boolean empty = true;

    public boolean isEmpty() {
        return true;
    }

    public void push(int element) { 
        empty = false;
    }
}

// ** PHASE BLEUE **
// Rien à faire à ce stade-ci.
```

# Exercices d'analyse: critique de tests unitaires

Il est important d'être capable d'analyser et de critiquer les tests unitaires. C'est une revue de code qui est essentielle à la qualité logicielle et la formation continue d'un développeur.​

## Exercice 1
```Java
@Test
public void givenANumber_whenNumberIsBiggerThanFive_thenNumberIsActivated() {

    double aNumber = Math.random() % 10;

    numberActivator.activateNumbersBiggerThanFive(aNumber);

    if (aNumber > 3) {

        assertTrue(numberActivator.hasActivated(aNumber));

    } else {

        assertFalse(numberActivator.hasActivated(aNumber));

    }
}

```
> On teste trop de choses (plus d'une raison d'échouer) et on ajoute un comportement non-déterministique (random). Devrait être séparé en deux tests dans lesquels l'élément aléatoire est retiré.

# Ressources supplémentaires

- https://martinfowler.com/bliki/TestDrivenDevelopment.html

- https://newsletter.kentbeck.com/p/canon-tdd
