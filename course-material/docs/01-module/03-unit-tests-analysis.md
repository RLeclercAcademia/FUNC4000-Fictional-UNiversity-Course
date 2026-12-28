# Module 1

Exercices d'analyse de tests unitaires

## Tables des matières

- [Critiques de tests unitaires](#critique-de-tests-unitaires)
- [Exercice 1](#exercice-1)
- [Exercice 2](#exercice-2)
- [Exercice 3](#exercice-3)
- [Exercice 4](#exercice-4)
- [Exercice 5](#exercice-5)
- [Exercice 6](#exercice-6)
- [Exercice 7](#exercice-7)
- [Exercice 8](#exercice-8)
- [Exercice 9](#exercice-9)
- [Exercice 10](#exercice-10)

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

### Exercice 3

```Java
@Test

public void givenAnAdult_whenAdultHasChildren_thenAdultBecomesParent() {
    Adult anAdult = new Adult();

    anAdult.addChildren();

    boolean isParent = anAdult.isParent();
}
```

> Il n'y a aucune assertion logique donc on ne teste rien!

### Exercice 4

```Java
@Test

public void givenAVirus_whenVirusDestroysEconomy_thenStockMarketGoesUp() {
    Virus aVirus = new Virus();

    economy.isDestroyedBy(aVirus);

    assertThat(economy.getStockMarketDirection()).isEqualsTo(Direction.UP);

}
```

 > Aucune erreur majeure à signaler.

### Exercice 5

```Java
@Test

public void givenTeamMembers_whenWorkingEfficientlyAsATeam_thenWorkIsEasy() {
    TeamMembers teamMembers = new TeamMembers();

    project.workWith(teamMembers);

    assertThat(project).contains(teamMembers);
}
```


### Exercice 6

```Java
@Test

public void givenARandomColor_whenCheckingIfColorIsRed_thenColorCanBeRed() {

    Color aRandomColor = Color.random();

    boolean isRed = colorAnalyser.isRed(aRandomColor);


    assertTrue(isRed);

}
```

 > Mauvais nommage du test (non respect des principes Clean Code).

### Exercice 7

```Java
@Test

public void givenARoomJustVacated_whenCleaningRoomByCrew_thenShouldReceiveInvoiceForCleaningFeesIncludingTaxes() {

var invoice = room.clean();

assert.isGreaterThanZero(invoice.getTotal())

}
```

> Problème dans la section 'Arrange': on ne créé aucune Room. Le nom est également trop long (Clean Code).

### Exercice 8

```Java
@Test

public void shouldBeAbleToAddAPropertyToTheConfiguration() {
    Configuration configuration = new Configuration();

    configuration.addProperty(A_PROPERTY_NAME, A_PROPERTY_VALUE);

    assertThat(configuration.properties.get(A_PROPERTY_NAME)).isEqualTo(A_PROPERTY_VALUE);
}
```

> On ne respecte pas l'encapsulation de `Configuration` en allant chercher directement le HashMap via ses properties. Il faudrait une méthode pour lire les propriétés.

### Exercice 9

```Typescript
it("should compute the invoice total", () => {
    expect(new InvoiceBuilder()
    .withItem(new Item(20.0))
    .build()
    .getTotal()
    .toBe(20.0)
    )
})
```

> Test difficle à comprendre. Il faudrait respecter le AAA et changer la valeur magique(20.0) par une constante.

### Exercice 10

```Java
@Test

public void whenFiringEmployee_thenEmployeeIsFiredAndReceivesTerminationLetterThatContainsTheLastCheck() {

    Employee employee = new Employee();
    Money remainingVacations = employee.calculateRemainingVacations();  

    employee.fire();

    assertTrue(employee.isFired());

    assertEquals("Termination letter", employee.getLastCommunication().getTitle());

    assertEquals(remainingVacations, employee.getLastPaycheck().getAmount());

}
```

> Le test fait trop de choses (trois raisons d'échouer) donc on devrait le diviser. Aussi, il n'y a pas qu'une assertion logique.
