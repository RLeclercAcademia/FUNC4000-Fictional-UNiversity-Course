# Convention relative aux messages de commit Git

| Basée sur [Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/#summary)

## Format des messages de commit

Un message de commit se compose d'un **en-tête**, d'un **corps** et d'un **pied de page**. L'en-tête comprend un **type**, une **portée** et un **description**. Le message de commit doit être structuré comme suit :

```markdown
<type>(<portée>): <description>

<corps>

<pied-de-page>
```

La **portée**, le **corps** et le **pied de page** sont facultatifs.

## Type

Les types possibles sont :

| Type     | Description                                                           |
| -------- | --------------------------------------------------------------------- |
| build    | une modification qui affecte la compilation ou les dépendances        |
| chore    | une modification qui n'affecte pas les fichiers source ou de test     |
| ci       | une modification dans les fichiers de configuration ou les scripts CI |
| docs     | une modification dans la documentation                                |
| feat     | une nouvelle fonctionnalité                                           |
| fix      | une correction de bug                                                 |
| perf     | une modification dans le code pour améliorer les performances         |
| refactor | une modification dans le code (ni fonctionnalité ni correction)       |
| revert   | une annulation d'un commit précédent                                  |
| style    | une modification du format du code                                    |
| test     | un nouveau test ou une correction de test                             |

## Portée

La portée spécifie où la modification a été effectuée. Par exemple, un `bouton` de **composant** ou un **nom de fichier** `readme`.

## Description

La description contient une brève phrase impérative concernant le changement.

- Utilisez le présent de l'impératif, par exemple `modifie`, et non `modifié` ou `modifier`.
- Ne mettez pas de majuscule à la première lettre, par exemple `modifie`, et non `Modifie`.
- N'utilisez pas de point `.` à la fin.

## Corps

Le corps contient une explication impérative du changement. Il doit préciser **pourquoi** et **comment** le changement a été effectué.

## Pied de Page

Le pied de page contient toutes les informations relatives aux **modifications importantes** (**breaking change**) ou une référence à une **issue** ou **pull request** Github existante. Une modification importante doit commencer par `BREAKING CHANGE:` suivi de sa description.

## Exemples

Voir [exemples Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/#examples).
