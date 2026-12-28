# Module 2

Les doublures et Mockito

## Table des matières

- [Tests unitaires: les doublures](#tests-unitaires-les-doublures)
- [Types de doublures](#types-de-doublures)
- [Les mocks](#les-mocks)
- [Exemples de doublures sans framework](#exemples-de-doublures-sans-framework)
- [Le framework Mockito](#le-framework-mockito)

## Tests unitaires: les doublures

Une doublure est un mécanisme par lequel on cherche à isoler un test de toute dépendance externe. Rappel: un test unitaire doit valider le comportement d'une unité de code en isolation.

Si nous effectuons un test pour la classe A, et que celle-ci a une dépendance avec la classe B, alors nous pouvons recourir à une doublure de la classe B pour circonscrire notre test. Ceci dit, il faut utiliser notre jugement, car les doublures ne sont pas requises dans tous les cas. Trop de doublures augmente la fragilité des tests, et l'inverse est aussi vrai.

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

## Les mocks

En programmation OO, les mocks sont des objets simulés reproduisant le comportement d'objets réels de manière controlée. On créé un mock dans le but de tester le comportement d'autres objets, réels, mais liés à un objet inaccessible ou non implémenté. Ce dernier est remplacé par un mock.

Dans un test unitaire, un mock peut simuler le comportement d'objets réels et complexes et est donc utile quand ces objets sont impossibles à utiliser. On peut citer le cas suivants:

- Remplacer un comportement non déterministe(ex: l'heure courante ou la température ambiante);
- Si l'objet a des états difficiles à reproduire(ex: un cas d'erreur réseau);
- Si l'initialisation de l'objet est fastidieuse(ex: création d'une base de données);
- Si l'objet n'existe pas ou si son comportement peut encore changer;
- S'il est requis d'inclure des attributs et des méthodes uniquement à des fins de test.

Par exemple, un programme d'alarme qui produira une sonnerie à une heure donnée. Pour le tester, le programme devra attendre l'heure prévue afin de vérifier que la sonnerie se produit. Si un mock est utilisé, celui-ci pourra être déréglé en vue de simuler l'heure de déclenchement de la sonnerie.

Du point de vue technique, un mock *a le même interface que l'objet simulé*, autorisant ainsi l'objet client à ignorer s'il interagit avec un objet réel ou un objet simulé(il n'y a aucune différence de son point de vue). Les valeurs retournées par le mock sont définies par le programmeur. Ainsi, le comportement d'un objet complexe, tel qu'un socket de réseau, peut être simulé par le mock, permettant au programming d'étudier le comportement de son objet dans une large variété d'états(tests) auxquels il peut être confronté.

## Exemples de doublures sans framework

```java
public class XTest {

    @Test
    public void XWithAccount_whenPayWithAmount_shouldDebit() throws Throwable {

        FakeAccount account = new FakeAccount();
        X x = new X(account);

        x.pay(amount);

        assertTrue(account.debitCalled);
        assertEquals(amount, account.amouunt);
    }

    public class FakeAccount extends Account {
        public boolean debitCalled = false;
        public Amount amount = null;

        @Override
        public void debit(Amount amount) throws Exception {

            debitCalled = true;
            this.amount = amount;
        }
    }
}
```

Que faudrait-il faire pour effectuer un test avec doublure lorsque certaines conditions sont requises pour arriver au "bout de code à tester"? Par exemple,  si nous voulons tester  que la méthode `pay()` résulte bien en un débit de `account`?

```java
public class X {
    private Account account;
    
    public X(Account account) {
        this.account = account;
    }

    public void pay(Amount amount) {
        /* Condition dans le chemin */
        if (!account.hasEnoughMoney()) {
            throw new NotEnoughMoneyException();
        }
        /* Ce qu'on veut tester */
        account.debit(amount);
    }
}
```

Il faudrait piloter nos tests et créer une doublure(un fake) pour chacune des conditions possibles; une doublure qui couvre le cas d'un compte qui n'a pas assez d'argent et une doublure qui couvre le cas inverse. La première servira à tester le cas du throw alors que le deuxième va tester qu'on a bien débité. En ayant deux doublures, on s'assure que chaque test est isolé.

## Le framework Mockito

Mockito est un framework permettant la création de doublures d'objets pour nos tests unitaires automatisés. Il permet de vérifier le comportement du System Under Test(SUT) sans prédéfinir des comportements attendus. Du point de vue des tests unitaires, le SUT représente l'ensemble des classes dans un test(excluant des mocks et stubs). En effet, une des critiques des mocks est qu'il y a un couplage important entre le code de tests et le SUT. Mockito vise à éliminer le pattern *expect-run-verify* en faisant abstraction de spécification de comportements attendus. Il permet aussi d'utiliser des annotations, réduisant grandement le boilerplate requis pour créer des mocks, tel que vu ci-dessus.
