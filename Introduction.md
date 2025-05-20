
## Introduction

L'API RoadBook est une interface RESTful qui permet de digitaliser le parcours d'apprentissage de la conduite automobile. Cette documentation vous aide à comprendre et à utiliser efficacement les différents endpoints de l'API.

### Structure des requêtes

- Toutes les requêtes doivent être faites à l'URL de base : `https://roadbook-backend.onrender.com/api`
- Les requêtes qui nécessitent une authentification doivent inclure un token JWT dans l'en-tête HTTP `Authorization: Bearer <token>`
- Les données sont envoyées et reçues au format JSON

### Structure des réponses

Les réponses suivent généralement cette structure :

```json
{
  "success": true,
  "data": { ... },
  "message": "Opération réussie"
}
```

En cas d'erreur :

```json
{
  "success": false,
  "error": "Description de l'erreur",
  "statusCode": 400
}
```

