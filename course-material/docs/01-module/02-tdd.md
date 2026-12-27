# Module 1

Le Test Driven Development(TDD)

## Table des matières

- [Qu'est-ce que le TDD?](#quest-ce-que-le-tdd)
- [Comment réaliser un test unitaire en TDD?](#comment-réaliser-un-test-unitaire-en-tdd)
- [Pattern Arrange-Act-Assert](#pattern-arrange-act-assert)
- [Exemple de TDD avec une pile](#exemple-de-tdd-avec-une-pile)

## Qu'est-ce que le TDD?

Le TDD est considéré comme une discipline qui utilise les tests comme outil de design.​

## Comment réaliser un test unitaire en TDD?

Est-ce qu'on réalise un test unitaire avant d'écrire le code principal ou après? Lorsqu'on écrit les tests unitaires avant le code principal, on fait ce qu'on nomme du Test Driven Development (TDD) (développement piloté par test).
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

1. On écrit un test qui échoue, ceci est la phase rouge. Le test pourrait ne pas être terminé (ex: erreur de compilation) et c'est ok à cette phase.​

2. On écrit le minimum de code pour faire passer le test, ceci est la phase verte.

3. On réusine le code, ceci est la phase bleue! On met le code plus propre et on améliore le design du test.​​

Finalement, on itère à travers ces 3 étapes jusqu’à ce que la tâche soit terminée.​

![Phases TDD](./assets/phases_tdd.png)

## Pattern Arrange-Act-Assert

Pour ce qui est d'écrire un test à proprement parler, un pattern populaire est celui du Arrange-Act-Assert(AAA), initialement suggéré par Bill Wake en 2001, puis repris dans le livre populaire de Kent Beck, *Test Driven Development By Exemple*, en 2002. Essentiellement, le pattern suggère de structurer nos tests en suivant trois phases distinctes:

1. **Arrange**: on prépare le code à tester(autrement dit une ou plusieurs pré-conditions, ou l'état initial). Généralement, il s'agit de créer des instances de classes, initialiser des variables, configurer un doublon(mock), etc.

2. **Act**: on effectue l'action que l'on veut tester, Généralement, il s'agit de l'appel d'une méthode de classe, préparée dans la phase précédente. Le but est d'exécuter l'action qui produira le résultat désiré à la prochaine phase.

3. **Assert**: on vérifie que le résultat correspond à nos attentes(l'assertion logique). Généralement, on utilise des méthodes d'assertions pour comparer le résultat attendu au résultat réel. Ainsi,on parle de vérifier une valeur de retour, de valider que l'état d'un objet a changé, de valider qu'une exception fut levée, etc.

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

## Exemple de TDD avec une pile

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
