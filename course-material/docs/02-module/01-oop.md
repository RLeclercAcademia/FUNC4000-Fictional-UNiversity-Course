# Module 2

Paradigme OO

## Table des matières

- [Le paradigme OO](#le-paradigme-oo)

## Le paradigme OO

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
