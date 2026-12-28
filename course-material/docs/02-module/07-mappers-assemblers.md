# Module 2

Les convertisseurs/assembleurs(ou mappers/assemblers).

## Table des matières

- [Mappers](#mappers)
- [Assembly Mappers](#assembly-mappers)
- [Exception Mappers](#exception-mappers)

## Mappers

L'idée fondamentale avec les "mappers/convertisseurs" est le transfert de données pertinentes, en fonction de la couche concernée. Un objet peut être utilisé de diverses manières d'une couche à l'autre. Ses données (son état) ne sont pas forcément utilisées de la même manière dans la couche de présentation (API) vs celle de persistence, par exemple.

C'est dans ce contexte que l'usage de Data Transfer Object (DTO) est utile. Un DTO, comme le dit son nom, a comme unique raison d'être le transfert de données(échange/message) inter-couches. Ceci est préférable à l'usage des classes du domaine, car on peut faire un meilleur découpage de notre logique de domaine et celle de présentation. On expose **uniquement** ce que chaque couche a vraiment besoin, respectant ainsi l'encapsulation.

Par exemple, on peut imaginer un client (front-end) qui envoie des données JSON à notre API, selon un standard préétabli. Notre API prend ces données JSON, et construit un DTO avec celles-ci. L'API transmet ensuite ce DTO à la couche App/Domaine, qui pourra faire les transformations de données requises dans la logique métier. La couche Domaine peut ensuite retourner des données à la couche API, via un autre DTO, et cette dernière peut la transmettre d'une manière standardisée (le contenu JSON et son formattage est un contrat entre API et ses clients) au client, normalement en JSON.

Pour **relier(faire le pont) l'API à la couche logique domaine**, on utilise donc des **mappers**. Ils sont un genre d'**interface/middleware** entre la couche de présentation et la couche logique. Le service qu'un mapper offre est simplement de faire la conversion entre ce qui provient de la présentation vers le domaine, et vice-versa, comme détaillé dans l'exemple ci-dessus. 

Donc, un mapper:

- transforme les objets API (ex: *CreateProductRequest, ProductResponse*) en objets logiques (ex: *Product, Seller*) du domaine, et **vice-versa**.
- L'objectif est **d'éviter que l'API expose directement les objets du domaine**, ou que la logique dépende de classes de présentation (API/Jersey).
  - les objets API ne doivent pas traverser la couche domaine : encapsulation/isolement/segmentation/restriction à la couche de présentation
- On a donc des **classes ''mappers'' distinctes** qui servent à **convertir** un objet en un autre. Ex: convertir un objet Request(API) en un objet correspondant du domaine.

## Assembly Mappers

Idée sous-jaçente: utiliser une classe de type mapper pour faire la conversion entre des instances provenant de l'API vers des instances homologues dans le domaine. On fait un "assemblage", d'où le nom "Assembly Mapper" ou simplement "Assembler." Dans l'exemple ci-dessous, on a une classe `ProductResponse`de la couche API (output voulu), et une classe `ProductDTO` de la couche domaine (input passé).

```Java
public class ProductAssembler {
  public List<ProductResponse> toProductResponse(List<ProductDTO> products) {
    return products.stream()
    .map(this::createProductResponse)
    .collect(Collector.toList());
  }
  private ProductResponse createProductResponse(ProductDTO product) {
    return new ProductResponse(
    product.getProductID(),
    product.getTitle(),
    product.getDescription(),
    product.getPrice(),
    product.getCategory());
  }
}
```

## Exception Mappers

Une alternative à la gestion d'erreurs par try-catch. Les classes du genre "Exception Mappers" ajoutent, au niveau de la couche API, un genre de filet permettant d'attraper les exceptions levées selon leur type. Elles permettent aussi d'alléger le code de nos ressources API en évitant les blocs try-catch. Les exceptions sont ainsi attrapées au niveau de l'API directement.

Par exemple, une classe `ExceptionMapper` fait la conversion entre un objet de type `Exception` et un objet de type `Response`. **L'exception provient du domaine, et il faut la convertir en objet gérable par la couche API**(ex un objet JSON suite à un HTTP 400) via les mappers d'exceptions.

Pour garder les ressources simples et cohérentes, notre gestion d'erreurs est centralisée grâce à ces Exception Mappers.

- les exceptions sont converties en réponses HTTP via ceux-ci;
- on évite la gestion d'erreurs par try-catch dans les ressources API (sauf si vraiment requis);
-les réponses d'erreurs sont cohérentes au niveau de l'API (information standardisée retournée au client ) avec les codes HTTP et des messages d'erreurs clairs.

Les éléments clés dans une classe Exception Mapper sont:

- l'implémentation de l'interface avec le type générique de l'exception (ex une classe RuntimeException qu'on implémente à notre manière);
- le type de retour et la signature (un objet Response);
- le code d'erreur (status code HTTP) correspondant au type de l'exception;
- le pattern "builder" d'objets Response

Exemples:

```Java
public class RuntimeException implements ExceptionMapper<RuntimeException> {
  @Override
  public Response toResponse(RuntimeException exception) {
    return Response.status(400).entity(String.format("error...", exception.getMessage()).build();
  }
}
```

```Java
@Provider
public class BadRequestExceptionMapper implements ExceptionMapper<BadRequestException) {
  @Override
  public Response toResponse(BadRequestException exception) {
    return Response.status(Response.Status.BAD_REQUEST)
    .type(MediaType.APPLICATION_JSON)
    .entity(new ErrorResponseDTO("INVALID_PARAMETER", exception.getMessage()))
    .build();
  }
}
```
