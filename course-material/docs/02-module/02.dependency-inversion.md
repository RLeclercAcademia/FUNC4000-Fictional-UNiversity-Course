# Module 2

Inversion des dépendances

## Table des matières

- [Inversion des dépendances](#inversion-des-dépendances)

## Inversion des dépendances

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
