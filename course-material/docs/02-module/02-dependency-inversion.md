# Module 2

Inversion des dépendances

## Table des matières

- [Qu'est-ce que l'inversion des dépendances?](#quest-ce-que-linversion-des-dépendances)
- [Comment appliquer le principe](#comment-appliquer-le-principe)
- [Comparaison](#comparaison)

## Qu'est-ce que l'inversion des dépendances?

Limiter la propagation des changements, aussi appelée "ripple effects" ou "effets avalanche", dans le code source, est la principale préoccupation en architecture logicielle. On entend par cela un effet domino: un changement dans un classe impacte une autre classe, qui impacte une autre classe...

L'idée sous-jacente de l'inversion de dépendances est de se protéger en inversant le sens de cette relation. Ainsi, le changement se propage dans le *sens inverse de la dépendance*.

- On **circonscrit** l'impact du changement en déterminant où le changement est fait et en limitant sa propagation;

- On "inverse la flèche de dépendance" avec l'OO pour limiter les "effets avalanche"/"ripple effects"

```mermaid
flowchart LR
    A[Classe A] --> B[Classe B] --> C[Classe C]
    C[Classe C] ==> B[Classe B] ==> A[Classe A]
```

- *Sens de la dépendance(flèches normales)*
- *Sens de la propagation du changement*(***flèches en gras***)

## Comment appliquer le principe

Concrètement, l'inversion de la flèche de dépendance est l'idée *d'ajouter une couche d'abstraction* grâce une un interface, ou une classe abstraite, devant être déclaré(mais pas forcément défini/implémenté). On veut une abstraction **stable**, donc contenant pas trop de détails.

Une abstraction est une déclaration de capacité se traduisant par un contrat entre 2 composantes logicielles: l'appelant et les implémentations. On peut aussi penser en termes de client et de fournisseur(de services). Ce contrat peut être explicite ou implicite.

Les classes dépendantes ne sont pas impactées par un changement d'implémentation, en autant que l'abstraction respecte son contrat vis-à-vis ses dépendants.

## Comparaison

![Dependency Inversion diagram](assets/dependency_inversion_aes.png)

Dans le premier cas, si la classe `EncryptionAES` change, alors son dépendant, en l'occurence la classe `Courriel` sera impactée elle aussi. C'est le "ripple effect" qu'on cherche à éliminer avec le principe d'inversion de dépendances.

Dans le second cas, l'interface `AlgoEncryption` peut changer sans que `Courriel` ne soit impacté. En autant qu'on respecte le contrat, dans ce cas-ci l'implémentation de la méthode requise par `Courriel`, soit `encrypt(text)`.

Ensuite, l'implémentation de l'interface `AlgoEncryption`, soit `AES`, peut être substituée par une autre implémentation et ce sans que `Courriel` en ait connaissance. Si des changements sont apportés à l'interface, alors `AES` devra implémenter ces changements si ça le concerne. Autrement, il faudra faire attention de ne pas déstabiliser l'interface avec trop de modifications(nous verrons cela plus en détail avec les principes SOLID).
