# Module 2

Abstraction

## Table des matières

- [Pouquoi abstraire?](#pouquoi-abstraire)

## Pouquoi abstraire?

On peut se poser la question: pourquoi abstraire quoi que ce soit? On utilise des abstractions pour ajouter de la stabilité dans un système. Il est utile d'ajouter une abstraction quand on veut fixer le contrat, imposé par l'appelant(le demandeur de service), d'une classe. Il ne faut pas, par contre, introduire d'abstraction pour tous les objets, ni lorsque deux ou plusieurs classes sont dites intimes; même cycle de vie et même probabilité de changement.

Un module devrait toujours dépendre de quelque chose de plus stable que lui-même: une abstraction (classe abstraite ou interface, ou classe concrète).

En génie logiciel, dire qu’une **abstraction** (une interface, une classe abstraite ou un contrat) est plus **stable** qu’une **implémentation** repose sur deux aspects fondamentaux : le **rythme de changement** et la **dépendance du code**.

### 1. La fréquence des changements (Le "Pourquoi")

Une abstraction répond à la question **« Quoi ? »** (Quels services ou comportements le système offre-t-il ?), tandis qu'une implémentation répond à la question **« Comment ? »** (De quelle manière est-ce réalisé techniquement ?).

* **L'abstraction change quand le besoin métier change.** Les règles ou fonctionnalités de haut niveau d'un domaine évoluent relativement lentement.
* **L'implémentation change quand la technique évolue.** Les bibliothèques, les bases de données, les algorithmes, les optimisations de performance ou les corrections de bugs changent continuellement.

Par exemple, le besoin d'un service de paiement (« *traiter un paiement par carte* ») est une règle métier stable. En revanche, le choix de la solution technique (*passer de Stripe à Paypal, mettre à jour la version du SDK, optimiser les requêtes réseau*) évolue fréquemment.

### 2. Le coût d'impact des dépendances (Le principe d'inversion des dépendances)

Selon le **Principle of Stable Abstractions** (énoncé notamment par Robert C. Martin dans les principes SOLID) :

$$\text{Stabilité d'un composant} \propto \frac{1}{\text{Facilité de modification}}$$

Un élément est dit **stable** si beaucoup d'autres composants dépendent de lui. Plus un composant a de dépendants, plus il est coûteux et dangereux de le modifier, car toute modification risque de casser ce qui se trouve au-dessus.

```txt
       [ Client A ]      [ Client B ]      [ Client C ]
            \                 |                 /
             \                |                /
              v               v               v
            +-----------------------------------+
            |     INTERFACE (Abstraction)       |  <-- TRÈS STABLE
            |     "IPaymentProcessor"           |      (Beaucoup de dépendants)
            +-----------------------------------+
                              ^
                              | (implémente)
            +-----------------------------------+
            |    IMPLÉMENTATION CONCRÈTE        |  <-- PEUT CHANGER SOUVENT
            |    "StripePaymentProcessor"       |      (Aucun composant n'en dépend directement)
            +-----------------------------------+

```

1. **Si vos modules de haut niveau dépendent directement d'une classe concrète :**
Chaque fois que l'implémentation change ou est remplacée, tout le code appelant risque de devoir être modifié ou réarrangé.
2. **Si vos modules dépendent d'une interface :**
L'interface agit comme un **contrat**. Vous pouvez modifier, réécrire ou remplacer intégralement l'implémentation sans impacter ni recompiler les modules clients, tant que la signature des méthodes reste inchangée.

---

## Résumé

Une abstraction est plus stable parce qu'elle isole l'intention métier des détails techniques. En faisant reposer les dépendances de votre application sur des contrats d'interface stables plutôt que sur des mécanismes d'exécution instables, vous minimisez la propagation des changements et réduisez la couplage dans votre architecture.
