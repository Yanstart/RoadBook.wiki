# RoadBook API Documentation - Partie 5 : Compétences

Endpoints pour gérer les compétences de conduite.

## Lister toutes les compétences

```
GET /api/competencies
```

Récupère toutes les compétences disponibles dans le système.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 50)
- `phase` (optionnel) - Filtrer par phase (1-5)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "competencies": [
      {
        "id": "competency_id",
        "name": "Contrôler l'environnement externe de la voiture",
        "description": "Vérification des obstacles, de l'état des pneus, etc.",
        "phase": 1,
        "category": "safety-check"
      },
      {
        "id": "competency_id2",
        "name": "Maîtriser le démarrage en côte",
        "description": "Capacité à démarrer en pente sans reculer",
        "phase": 2,
        "category": "basic-maneuvers"
      },
      // Plus de compétences...
    ],
    "pagination": {
      "total": 50,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Compétences récupérées avec succès"
}
```

## Obtenir une compétence spécifique

```
GET /api/competencies/:id
```

Récupère les détails d'une compétence spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de la compétence à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "competency": {
      "id": "competency_id",
      "name": "Contrôler l'environnement externe de la voiture",
      "description": "Vérification des obstacles, de l'état des pneus, etc.",
      "phase": 1,
      "category": "safety-check",
      "criteria": [
        "Vérifier l'absence d'obstacles autour du véhicule",
        "Contrôler l'état et la pression des pneus",
        "Vérifier la propreté des vitres et des feux"
      ],
      "tips": "Prendre l'habitude de faire le tour du véhicule avant chaque départ"
    }
  },
  "message": "Compétence récupérée avec succès"
}
```

## Obtenir les compétences par phase

```
GET /api/competencies/phases/:phase
```

Récupère toutes les compétences d'une phase spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `phase` - Numéro de la phase (1-5)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "competencies": [
      {
        "id": "competency_id",
        "name": "Contrôler l'environnement externe de la voiture",
        "description": "Vérification des obstacles, de l'état des pneus, etc.",
        "phase": 1,
        "category": "safety-check"
      },
      {
        "id": "competency_id2",
        "name": "Régler ses rétroviseurs",
        "description": "Ajuster correctement les rétroviseurs intérieurs et extérieurs",
        "phase": 1,
        "category": "preparation"
      },
      // Plus de compétences de la phase 1...
    ]
  },
  "message": "Compétences de la phase 1 récupérées avec succès"
}
```

## Obtenir la progression des compétences pour un roadbook

```
GET /api/roadbooks/:roadbookId/competencies
```

Récupère la progression des compétences pour un roadbook spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `roadbookId` - ID du roadbook dont la progression des compétences doit être récupérée

**Paramètres de requête :**
- `phase` (optionnel) - Filtrer par phase (1-5)
- `status` (optionnel) - Filtrer par statut ('validated', 'in_progress', 'not_started')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "progress": {
      "summary": {
        "total": 50,
        "validated": 22,
        "inProgress": 8,
        "notStarted": 20
      },
      "byPhase": [
        {
          "phase": 1,
          "total": 10,
          "validated": 10,
          "progress": 100
        },
        {
          "phase": 2,
          "total": 10,
          "validated": 8,
          "progress": 80
        },
        // Plus de phases...
      ],
      "competencies": [
        {
          "id": "competency_id",
          "name": "Contrôler l'environnement externe de la voiture",
          "phase": 1,
          "status": "validated",
          "validatedAt": "2023-05-15T14:30:00Z",
          "validatedBy": "guide_id",
          "validatorName": "Martin Durand"
        },
        {
          "id": "competency_id2",
          "name": "Maîtriser le démarrage en côte",
          "phase": 2,
          "status": "in_progress",
          "lastPracticed": "2023-06-10T14:00:00Z"
        },
        // Plus de compétences...
      ]
    }
  },
  "message": "Progression des compétences récupérée avec succès"
}
```

## Mettre à jour le statut d'une compétence

```
PUT /api/roadbooks/:roadbookId/competencies/:competencyId
```

Met à jour le statut d'une compétence pour un roadbook spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `roadbookId` - ID du roadbook
- `competencyId` - ID de la compétence à mettre à jour

**Corps de la requête :**

```json
{
  "status": "validated",
  "notes": "Compétence maîtrisée après plusieurs sessions d'entraînement"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "competency": {
      "id": "competency_id",
      "name": "Maîtriser le démarrage en côte",
      "status": "validated",
      "validatedAt": "2023-06-15T17:30:00Z",
      "validatedBy": "guide_id",
      "notes": "Compétence maîtrisée après plusieurs sessions d'entraînement"
    }
  },
  "message": "Statut de la compétence mis à jour avec succès"
}
```

## Obtenir les détails d'une compétence pour un roadbook

```
GET /api/roadbooks/:roadbookId/competencies/:competencyId/detail
```

Récupère les détails détaillés d'une compétence pour un roadbook spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `roadbookId` - ID du roadbook
- `competencyId` - ID de la compétence dont les détails doivent être récupérés

**Réponse :**

```json
{
  "success": true,
  "data": {
    "competency": {
      "id": "competency_id",
      "name": "Maîtriser le démarrage en côte",
      "description": "Capacité à démarrer en pente sans reculer",
      "phase": 2,
      "category": "basic-maneuvers",
      "status": "validated",
      "validatedAt": "2023-06-15T17:30:00Z",
      "validatedBy": "guide_id",
      "validatorName": "Martin Durand",
      "notes": "Compétence maîtrisée après plusieurs sessions d'entraînement",
      "criteria": [
        "Démarrer sans reculer",
        "Maintenir le frein à main jusqu'au point de patinage",
        "Accélérer progressivement"
      ],
      "sessionsPracticed": [
        {
          "id": "session_id",
          "date": "2023-06-10T14:00:00Z",
          "guideName": "Martin Durand",
          "notes": "Première approche du démarrage en côte"
        },
        {
          "id": "session_id2",
          "date": "2023-06-15T14:00:00Z",
          "guideName": "Martin Durand",
          "notes": "Maîtrise confirmée du démarrage en côte"
        }
      ]
    }
  },
  "message": "Détails de la compétence récupérés avec succès"
}
```

## Obtenir les validations de compétences pour une session

```
GET /api/sessions/:sessionId/competencies
```

Récupère les validations de compétences pour une session spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `sessionId` - ID de la session dont les validations de compétences doivent être récupérées

**Réponse :**

```json
{
  "success": true,
  "data": {
    "validations": [
      {
        "id": "validation_id",
        "competencyId": "competency_id",
        "competencyName": "Maîtriser le démarrage en côte",
        "phase": 2,
        "status": "validated",
        "validatedAt": "2023-06-15T17:30:00Z",
        "notes": "Compétence maîtrisée lors de cette session"
      },
      // Plus de validations...
    ]
  },
  "message": "Validations de compétences récupérées avec succès"
}
```

## Valider des compétences dans une session

```
POST /api/sessions/:sessionId/competencies/validate
```

Valide une ou plusieurs compétences dans une session spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `sessionId` - ID de la session dans laquelle valider les compétences

**Corps de la requête :**

```json
{
  "competencies": [
    {
      "id": "competency_id",
      "status": "validated",
      "notes": "Maîtrise excellente"
    },
    {
      "id": "competency_id2",
      "status": "in_progress",
      "notes": "Besoin de plus de pratique dans les situations complexes"
    }
  ]
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "validations": [
      {
        "competencyId": "competency_id",
        "competencyName": "Maîtriser le démarrage en côte",
        "status": "validated",
        "validatedAt": "2023-06-15T17:45:30Z"
      },
      {
        "competencyId": "competency_id2",
        "competencyName": "Conduire sur autoroute",
        "status": "in_progress"
      }
    ]
  },
  "message": "Compétences validées avec succès"
}
```

## Obtenir les statistiques de compétences d'un apprenti

```
GET /api/users/:apprenticeId/competencies/stats
```

Récupère les statistiques de compétences pour un apprenti spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `apprenticeId` - ID de l'apprenti dont les statistiques de compétences doivent être récupérées

**Réponse :**

```json
{
  "success": true,
  "data": {
    "stats": {
      "overall": {
        "total": 50,
        "validated": 25,
        "inProgress": 10,
        "notStarted": 15,
        "progressPercentage": 50
      },
      "byPhase": [
        {
          "phase": 1,
          "total": 10,
          "validated": 10,
          "inProgress": 0,
          "notStarted": 0,
          "progressPercentage": 100
        },
        {
          "phase": 2,
          "total": 10,
          "validated": 8,
          "inProgress": 2,
          "notStarted": 0,
          "progressPercentage": 80
        },
        // Plus de phases...
      ],
      "lastValidated": [
        {
          "id": "competency_id",
          "name": "Maîtriser le démarrage en côte",
          "phase": 2,
          "validatedAt": "2023-06-15T17:30:00Z"
        },
        // Plus de compétences récemment validées...
      ],
      "needsImprovement": [
        {
          "id": "competency_id2",
          "name": "Conduire sur autoroute",
          "phase": 4,
          "status": "in_progress",
          "lastPracticed": "2023-06-10T14:00:00Z"
        },
        // Plus de compétences nécessitant amélioration...
      ]
    }
  },
  "message": "Statistiques de compétences récupérées avec succès"
}
```