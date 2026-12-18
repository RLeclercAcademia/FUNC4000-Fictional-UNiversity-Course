# Module 1

Exercices d'analyse de tests unitaires

## Tables des matières

- [Critiques de tests unitaires](#critique-de-tests-unitaires)
- [Exercice 1](#exercice-1)
- [Exercice 2](#exercice-2)

## Critique de tests unitaires

Il est important d'être capable d'analyser et de critiquer les tests unitaires. C'est une revue de code qui est essentielle à la qualité logicielle et la formation continue d'un développeur.​

### Exercice 1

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

### Exercice 2

```Java
@Test

public void givenARandomColor_whenCheckingIfColorIsRed_thenColorCanBeRed() {

    Color aRandomColor = Color.random();

    boolean isRed = colorAnalyser.isRed(aRandomColor);


    assertTrue(isRed);

}
```

> Un teste unitaire doit être stable et déterministique (une seule raison d'échouer), or la présence de valeurs aléatoires ne respectent pas cela. Le test va peut-être réussir, ou non.
