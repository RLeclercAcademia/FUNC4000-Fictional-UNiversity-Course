# Module 2
Paradigme OO, l'inversion de dépendances, l'injection de dépendance, l'abstraction, DTO, Assembler, les doublures et Mockito

# Table des matières
- [Le paradigme OO](#le-paradigme-oo)
- [Inversion des dépendances](#inversion-des-dépendances)
- [Injection de dépendances](#injection-de-dépendances)
- [Pouquoi abstraire?](#pouquoi-abstraire)
- [Data Transfer Objects(DTO)  ](#data-transfer-objectsdto)
- [Assembler](#assembler)
- [Tests: les doublures et Mockito](#tests-les-doublures-et-mockito)
- [Ressources supplémentaires](#ressources-supplémentaires)


# Table des matières

# Le paradigme OO

- Vous avez appris lors de votre cursus des langage OO​

- Vous devez comprendre la philosophie OO​

- Les nouveautés de l’OO​:

    - Gestion des dépendances​:
        - Polymorphisme​
        - Changement du sens de la flèche​
        - A n’a pas besoin de B pour compiler​
        - Seulement besoin de la déclaration de l’interface​

```mermaid
flowchart LR
    A[Classe A] --> I[Interface]
    B[Classe B] --> I[Interface]

```
Comme vous le savez, en programmation OO, une classe n'a pas besoin de connaître l'implémentation pour compiler. Il suffit de la déclaration de ladite classe pour que la compilation se fasse. 

Rappel: une déclaration introduit un nom et un type, ou les propriétés, au compilateur. C'est la signature. Une définition(ou implémentation) incorpore tous les détails et une allocation d'espace est fournie pour l'entité. Une déclaration peut donc exister sans une définition, mais l'inverse n'est pas vrai.

# Inversion des dépendances

L'idée sous-jacente est donc de se protéger en inversant le sens de la dépendance. Ainsi, le changement se propage dans le sens inverse de la dépendance.

- Sens de la dépendance(flèches normales)
- Sens de la propagation du changement(**flèches en gras**)

```mermaid
flowchart LR
    A[Classe A] --> B[Classe B] --> C[Classe C]
    C[Classe C] ==> B[Classe B] ==> A[Classe A]
```

Limiter la propagation des changements, aussi appelée "ripple effects" ou "effets avalanche", dans le code source, est la principale préoccupation en architecture logicielle. On entend par cela un effet domino: un changement dans un classe impacte une autre classe, qui impacte une autre classe...

On vise donc à se protéger en **inversant le sens de cette dépendance**:

- On **circonscrit** l'impact du changement en déterminant où le changement est fait et en limitant sa propagation;

- On "inverse la flèche de dépendance" avec l'OO pour limiter les "effets avalanche"/"ripple effects"

Concrètement, l'inversion de la flèche de dépendance est l'idée d'ajouter une couche d'abstraction grâce une un interface, ou une classe abstraite, devant être déclaré(mais pas forcément défini/implémenté). Les classes dépendantes ne sont pas impactées par un changement d'implémentation, en autant que l'abstraction respecte son contrat vis-à-vis ses dépendants.

# Pouquoi abstraire?

On peut se poser la question: pourquoi abstraire quoi que ce soit? On utilise des abstractions pour ajouter de la stabilité dans un système. Il est utile d'ajouter une abstraction quand on veut fixer le contrat, imposé par l'appelant(le demandeur de service), d'une classe. Il ne faut pas, par contre, introduire d'abstraction pour tous les objets, ni lorsque deux ou plusieurs classes sont dites intimes; même cycle de vie et même probabilité de changement.

Un module devrait toujours dépendre de quelque chose de plus stable que lui-même: une abstraction (classe abstraite ou interface, ou classe concrète).


# Injection de dépendances

L'injection de dépendances, ou Dependency Injection(DI), est un mécanisme permettant d'implémenter l'inversion de contrôle en ajoutant(injectant) des dépendances dynamiquement (runtime). Les avantages incluent: facilite la réalisation de tests unitaires en permettant d'ajouter à un constructeur des doublures; facilite la tâche de découpage et l'isolation de tests.


# Data Transfer Objects(DTO)  

Lorem ipsum...

# Assembler

Lorem ipsum...

# Tests: les doublures et Mockito    

Une doublure est un mécanisme par lequel on cherche à isoler un test de toute dépendance externe. Par exemple, si nous effectuons un test pour la classe A, et que celle-ci a une dépendance avec la classe B, alors nous ferons une doublure (un fake) de la classe B, afin de circonscrire notre test. Les doublures ne sont pas requises dans tous les cas. Trop de doublures augmente la fragilité des tests, et l'inverse est aussi vrai.

Trois raisons d'utiliser des doublures:

1. Isoler: pour isoler le comportement testé de quelconques dépendances externes;
2. Vérifier: vérifier les interactions;
3. Piloter: piloter ou contextualiser diverses situations;

Quatre types de doublures:

1. Dummy: besoin d'un objet pour que la compilation réussisse, mais on n'utilise pas l'objet autrement (ex: un objet passé dans un constructeur);

2. Stub: un fournisseur de données (appel de méthode sur un objet);

3. Mock: pour le design d'interactions, simuler une dépendance que l'on doit exclure du test, et définir les comportements attendus;

3. Fake: objet servant à simuler la logique

# Ressources supplémentaires
