# RoadBook API Documentation - Partie 9 : Marketplace

Endpoints pour gérer la marketplace (vente de produits et services).

## Lister tous les produits de la marketplace

```
GET /api/marketplace
```

Récupère tous les produits/services disponibles dans la marketplace.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `category` (optionnel) - Filtrer par catégorie ('course', 'equipment', 'service', etc.)
- `minPrice` (optionnel) - Prix minimum
- `maxPrice` (optionnel) - Prix maximum
- `sortBy` (optionnel) - Champ de tri (défaut: 'createdAt')
- `sortOrder` (optionnel) - Ordre de tri ('asc' ou 'desc', défaut: 'desc')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listings": [
      {
        "id": "listing_id",
        "title": "Cours de perfectionnement - Conduite défensive",
        "description": "Session de 2h pour apprendre les techniques de conduite défensive",
        "price": 75.00,
        "category": "course",
        "tags": ["perfectionnement", "securite", "defensif"],
        "images": ["https://exemple.com/cours-defensif.jpg"],
        "sellerId": "seller_id",
        "sellerName": "Auto-École Pro",
        "status": "active",
        "createdAt": "2023-06-15T10:30:00Z"
      },
      {
        "id": "listing_id2",
        "title": "Kit L pour débutant",
        "description": "Kit complet avec plaques L magnétiques et guide d'apprentissage",
        "price": 29.95,
        "category": "equipment",
        "tags": ["debutant", "accessoire"],
        "images": ["https://exemple.com/kit-l.jpg"],
        "sellerId": "seller_id2",
        "sellerName": "BelgAccessoires",
        "status": "active",
        "createdAt": "2023-06-14T14:45:30Z"
      },
      // Plus de produits...
    ],
    "pagination": {
      "total": 45,
      "pages": 3,
      "currentPage": 1,
      "hasNext": true,
      "hasPrev": false
    }
  },
  "message": "Produits récupérés avec succès"
}
```

## Rechercher des produits dans la marketplace

```
GET /api/marketplace/search
```

Recherche des produits/services dans la marketplace.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `query` - Terme de recherche
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `category` (optionnel) - Filtrer par catégorie ('course', 'equipment', 'service', etc.)

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listings": [
      {
        "id": "listing_id",
        "title": "Cours de perfectionnement - Conduite défensive",
        "description": "Session de 2h pour apprendre les techniques de conduite défensive",
        "price": 75.00,
        "category": "course",
        "tags": ["perfectionnement", "securite", "defensif"],
        "images": ["https://exemple.com/cours-defensif.jpg"],
        "sellerId": "seller_id",
        "sellerName": "Auto-École Pro"
      },
      // Plus de produits correspondant à la recherche...
    ],
    "pagination": {
      "total": 3,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Résultats de recherche récupérés avec succès"
}
```

## Obtenir les produits d'un vendeur

```
GET /api/marketplace/seller
```

Récupère tous les produits/services du vendeur authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `status` (optionnel) - Filtrer par statut ('active', 'inactive', 'draft', 'sold_out')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listings": [
      {
        "id": "listing_id",
        "title": "Cours de perfectionnement - Conduite défensive",
        "description": "Session de 2h pour apprendre les techniques de conduite défensive",
        "price": 75.00,
        "category": "course",
        "status": "active",
        "salesCount": 12,
        "createdAt": "2023-06-15T10:30:00Z"
      },
      // Plus de produits du vendeur...
    ],
    "pagination": {
      "total": 8,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Produits du vendeur récupérés avec succès"
}
```

## Obtenir l'historique d'achats

```
GET /api/marketplace/purchases
```

Récupère l'historique d'achats de l'utilisateur authentifié.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `sortBy` (optionnel) - Champ de tri (défaut: 'purchasedAt')
- `sortOrder` (optionnel) - Ordre de tri ('asc' ou 'desc', défaut: 'desc')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "purchases": [
      {
        "id": "purchase_id",
        "listingId": "listing_id",
        "title": "Cours de perfectionnement - Conduite défensive",
        "price": 75.00,
        "status": "completed",
        "sellerName": "Auto-École Pro",
        "purchasedAt": "2023-06-16T15:30:00Z"
      },
      {
        "id": "purchase_id2",
        "listingId": "listing_id2",
        "title": "Kit L pour débutant",
        "price": 29.95,
        "status": "completed",
        "sellerName": "BelgAccessoires",
        "purchasedAt": "2023-06-15T14:45:30Z"
      },
      // Plus d'achats...
    ],
    "pagination": {
      "total": 5,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Historique d'achats récupéré avec succès"
}
```

## Obtenir les détails d'un achat

```
GET /api/marketplace/purchases/:id
```

Récupère les détails d'un achat spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID de l'achat à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "purchase": {
      "id": "purchase_id",
      "listingId": "listing_id",
      "title": "Cours de perfectionnement - Conduite défensive",
      "description": "Session de 2h pour apprendre les techniques de conduite défensive",
      "price": 75.00,
      "status": "completed",
      "sellerId": "seller_id",
      "sellerName": "Auto-École Pro",
      "buyerId": "buyer_id",
      "paymentMethod": "card",
      "paymentReference": "pay_ref_123456",
      "purchasedAt": "2023-06-16T15:30:00Z",
      "deliveryInfo": {
        "type": "digital",
        "details": "Code d'accès pour réserver votre session: ABC123"
      }
    }
  },
  "message": "Détails de l'achat récupérés avec succès"
}
```

## Obtenir un produit spécifique

```
GET /api/marketplace/:id
```

Récupère les détails d'un produit/service spécifique.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du produit à récupérer

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listing": {
      "id": "listing_id",
      "title": "Cours de perfectionnement - Conduite défensive",
      "description": "Session de 2h pour apprendre les techniques de conduite défensive",
      "price": 75.00,
      "category": "course",
      "tags": ["perfectionnement", "securite", "defensif"],
      "images": ["https://exemple.com/cours-defensif.jpg"],
      "sellerId": "seller_id",
      "sellerName": "Auto-École Pro",
      "sellerRating": 4.8,
      "status": "active",
      "availableQuantity": 5,
      "location": "Bruxelles",
      "features": [
        "Session individuelle",
        "Certificat fourni",
        "Piste d'entraînement privée"
      ],
      "createdAt": "2023-06-15T10:30:00Z",
      "updatedAt": "2023-06-15T10:30:00Z"
    }
  },
  "message": "Produit récupéré avec succès"
}
```

## Obtenir les achats pour un produit spécifique

```
GET /api/marketplace/:id/purchases
```

Récupère tous les achats pour un produit/service spécifique (réservé au vendeur du produit).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du produit dont les achats doivent être récupérés

**Paramètres de requête :**
- `page` (optionnel) - Numéro de page pour la pagination (défaut: 1)
- `limit` (optionnel) - Nombre d'éléments par page (défaut: 20)
- `status` (optionnel) - Filtrer par statut ('completed', 'pending', 'cancelled')

**Réponse :**

```json
{
  "success": true,
  "data": {
    "purchases": [
      {
        "id": "purchase_id",
        "buyerId": "buyer_id",
        "buyerName": "Prénom Nom",
        "price": 75.00,
        "status": "completed",
        "purchasedAt": "2023-06-16T15:30:00Z"
      },
      // Plus d'achats...
    ],
    "pagination": {
      "total": 12,
      "pages": 1,
      "currentPage": 1,
      "hasNext": false,
      "hasPrev": false
    }
  },
  "message": "Achats du produit récupérés avec succès"
}
```

## Créer un nouveau produit

```
POST /api/marketplace
```

Crée un nouveau produit/service dans la marketplace.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "title": "Cours de perfectionnement - Stationnement parallèle",
  "description": "Session de 1h pour maîtriser parfaitement le stationnement parallèle",
  "price": 45.00,
  "category": "course",
  "tags": ["perfectionnement", "stationnement", "manoeuvre"],
  "images": ["https://exemple.com/stationnement.jpg"],
  "availableQuantity": 10,
  "location": "Bruxelles",
  "features": [
    "Session individuelle",
    "Exercices pratiques",
    "Conseils personnalisés"
  ]
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listing": {
      "id": "listing_id3",
      "title": "Cours de perfectionnement - Stationnement parallèle",
      "description": "Session de 1h pour maîtriser parfaitement le stationnement parallèle",
      "price": 45.00,
      "category": "course",
      "tags": ["perfectionnement", "stationnement", "manoeuvre"],
      "images": ["https://exemple.com/stationnement.jpg"],
      "sellerId": "seller_id",
      "sellerName": "Auto-École Pro",
      "status": "active",
      "availableQuantity": 10,
      "location": "Bruxelles",
      "features": [
        "Session individuelle",
        "Exercices pratiques",
        "Conseils personnalisés"
      ],
      "createdAt": "2023-06-16T17:30:00Z"
    }
  },
  "message": "Produit créé avec succès"
}
```

## Acheter un produit

```
POST /api/marketplace/purchase
```

Effectue l'achat d'un produit/service (transaction simulée).

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Corps de la requête :**

```json
{
  "listingId": "listing_id",
  "quantity": 1,
  "paymentMethod": "card",
  "paymentDetails": {
    "cardNumber": "XXXX-XXXX-XXXX-1234",
    "expiryDate": "12/24",
    "cvv": "XXX"
  }
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "purchase": {
      "id": "purchase_id3",
      "listingId": "listing_id",
      "title": "Cours de perfectionnement - Conduite défensive",
      "price": 75.00,
      "status": "completed",
      "paymentReference": "pay_ref_789012",
      "purchasedAt": "2023-06-16T18:15:30Z",
      "deliveryInfo": {
        "type": "digital",
        "details": "Code d'accès pour réserver votre session: XYZ789"
      }
    }
  },
  "message": "Achat effectué avec succès"
}
```

## Mettre à jour un produit

```
PUT /api/marketplace/:id
```

Met à jour un produit/service existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du produit à mettre à jour

**Corps de la requête :**

```json
{
  "title": "Cours de perfectionnement - Stationnement parallèle (Mise à jour)",
  "description": "Session de 1h30 pour maîtriser parfaitement le stationnement parallèle",
  "price": 55.00,
  "availableQuantity": 8
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listing": {
      "id": "listing_id3",
      "title": "Cours de perfectionnement - Stationnement parallèle (Mise à jour)",
      "description": "Session de 1h30 pour maîtriser parfaitement le stationnement parallèle",
      "price": 55.00,
      "availableQuantity": 8,
      "updatedAt": "2023-06-16T19:00:00Z"
    }
  },
  "message": "Produit mis à jour avec succès"
}
```

## Changer le statut d'un produit

```
PATCH /api/marketplace/:id/status
```

Change le statut d'un produit/service existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du produit dont le statut doit être changé

**Corps de la requête :**

```json
{
  "status": "inactive"
}
```

**Réponse :**

```json
{
  "success": true,
  "data": {
    "listing": {
      "id": "listing_id3",
      "status": "inactive",
      "updatedAt": "2023-06-16T19:30:00Z"
    }
  },
  "message": "Statut du produit mis à jour avec succès"
}
```

## Supprimer un produit

```
DELETE /api/marketplace/:id
```

Supprime un produit/service existant.

**En-têtes :**
```
Authorization: Bearer <accessToken>
```

**Paramètres URL :**
- `id` - ID du produit à supprimer

**Réponse :**

```json
{
  "success": true,
  "message": "Produit supprimé avec succès"
}
```