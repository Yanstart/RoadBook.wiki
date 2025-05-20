# Authentification

L'API utilise l'authentification JWT (JSON Web Tokens). Un jeton d'accès est fourni lors de la connexion et doit être inclus dans les en-têtes pour les endpoints protégés.

## Créer un compte utilisateur

```
POST /api/auth/register
```

Crée un nouveau compte utilisateur.

**Corps de la requête :**

```json
{
  "email": "utilisateur@exemple.com",
  "password": "MotDePasse123!",
  "firstName": "Prénom",
  "lastName": "Nom",
  "role": "apprentice" // Peut être "apprentice", "guide", "instructor" ou "admin"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_id",
      "email": "utilisateur@exemple.com",
      "firstName": "Prénom",
      "lastName": "Nom",
      "role": "apprentice"
    }
  },
  "message": "Compte utilisateur créé avec succès"
}
```

## Se connecter

```
POST /api/auth/login
```

Authentifie un utilisateur et renvoie des jetons d'accès et de rafraîchissement.

**Corps de la requête :**

```json
{
  "email": "utilisateur@exemple.com",
  "password": "MotDePasse123!"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "user_id",
      "email": "utilisateur@exemple.com",
      "firstName": "Prénom",
      "lastName": "Nom",
      "role": "apprentice"
    }
  },
  "message": "Connexion réussie"
}
```

## Se déconnecter

```
POST /api/auth/logout
```

Déconnecte l'utilisateur et invalide les jetons.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "message": "Déconnexion réussie"
}
```

## Rafraîchir le jeton

```
POST /api/auth/refresh-token
```

Génère un nouveau jeton d'accès à partir d'un jeton de rafraîchissement valide.

**Corps de la requête :**

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "message": "Jeton rafraîchi avec succès"
}
```

## Vérifier la validité du jeton

```
GET /api/auth/verify
```

Vérifie si le jeton d'accès est valide.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "valid": true,
    "user": {
      "id": "user_id",
      "email": "utilisateur@exemple.com",
      "role": "apprentice"
    }
  },
  "message": "Jeton valide"
}
```