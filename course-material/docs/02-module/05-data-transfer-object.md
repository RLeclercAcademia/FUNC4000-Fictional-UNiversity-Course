# Module 2

Data Transfer Object(DTO)

## Table des matières

- [Data Transfer Object(DTO)](#data-transfer-objectdto)

## Data Transfer Object(DTO)

A Data Transfer Object (DTO) is an object that is used to **encapsulate data**, and send it from one subsystem of an app to another.

```mermaid
flowchart LR
    A[UI] --> B[DTO] --> C[API] --> D[DTO] --> E[Application]
    E[Application] --> D[DTO] --> C[API] --> B[DTO] --> A[UI]
    
```

The API calls the domain and returns information to the UI to present the information. Let' say the domain does some logic and sends back data according to a model; maybe we don't want to expose to the user certain information. So, when the API gets the results from the domain, we can use a DTO to map the data we need and return it to the UI, but it's encapsulated now.

DTOs are usually created as POJOs (Plain Old Java Object). They are **flat data structure that contain no business logic**. They should only contain storage, accessors, and eventually methods related to serialization or parsing. There are no setters. A Java Record is one example of a typical DTO.

The data is mapped from the domain models to the DTO.