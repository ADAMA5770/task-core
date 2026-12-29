# task-core

Bibliothèque Java qui contient la logique métier d'une petite gestion de tâches : créer une tâche, lister les tâches, changer leur statut, compter celles qui sont terminées.

Projet d'étude de Licence 3 Génie Logiciel (Groupe ISI, Dakar). Le but était de publier une bibliothèque versionnée, de la 0.1.0 à la 0.3.0, dans un dépôt Nexus local.

## Technique

- Java, Spring Boot 3.2, Spring Data JPA, Lombok
- MySQL
- Maven, avec publication vers Nexus (`mvn deploy`)

## Configuration

Les accès à la base viennent de l'environnement :

| Variable | Valeur par défaut |
|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/taskdb?createDatabaseIfNotExist=true` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | vide |

## Installer dans le dépôt Maven local

```bash
./mvnw install
```

Voir aussi [task-api](https://github.com/ADAMA5770/task-api), l'API REST de gestion de tâches.
