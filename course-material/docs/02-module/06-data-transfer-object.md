# Module 2

Data Transfer Object(DTO)

## Table des matières

- [Data Transfer Object(DTO)](#data-transfer-objectdto)

## Data Transfer Object(DTO)

Un Data Transfer Object (DTO) (objet de transfert de données) est un objet utilisé pour encapsuler des données et les transmettre d'un sous-système d'une application à un autre.

```mermaid
flowchart LR
    A[UI] --> B[DTO] --> C[API] --> D[DTO] --> E[Application]
    E[Application] --> D[DTO] --> C[API] --> B[DTO] --> A[UI]
    
```

L'API appelle le domaine et retourne de l'information à l'interface utilisateur (UI) pour l'afficher. Disons que le domaine exécute une certaine logique et renvoie des données selon un modèle ; il se peut que nous ne voulions pas exposer certaines informations à l'utilisateur. Ainsi, lorsque l'API reçoit les résultats du domaine, nous pouvons utiliser un DTO pour mapper les données dont nous avons besoin et les retourner à l'interface utilisateur, mais de manière encapsulée.

Les DTO sont généralement créés sous forme de POJO (Plain Old Java Object). Ce sont des structures de données "plates" qui ne contiennent aucune logique métier. Ils ne devraient contenir que le stockage, des accesseurs (getters) et éventuellement des méthodes liées à la sérialisation ou à l'analyse (parsing). Il n'y a pas de mutateurs (setters). Un record Java est un exemple typique de DTO.

Les données sont mappées des modèles du domaine vers le DTO.
