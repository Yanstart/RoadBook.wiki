# Résumé coaching 5.a

```diff

+ Qu'avez vous comme données dans Firebase ? Quel est le format ?

+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?

+ Comment récupérez-vous les données ?

```
## 1. Données stockées dans Firebase

Notre projet utilise Firebase principalement pour stocker des données communautaires et des informations lourdes qui ne conviennent pas à notre base de données relationnelle PostgreSQL. Les données sont organisées en plusieurs collections Firestore.

La collection `community` contient tous les profils utilisateurs de la partie sociale de l'application. Chaque document inclut le pseudo, l'avatar (pdp), la bio, les publications, l'image de fond et le nombre de followers. Ces données sont stockées au format JSON avec les métadonnées utilisateur.

Pour le marketplace intégré, nous utilisons trois collections interconnectées. La collection `marketplace` stocke tous les articles mis en vente avec leur titre, description, prix, informations du vendeur, URL de l'image, date de création et statut (actif, vendu, supprimé). Les achats sont enregistrés dans la collection `purchases` qui contient l'ID de l'article, l'acheteur, le prix payé, et toutes les informations de l'article dupliquées pour éviter les requêtes multiples. Une collection `transactions` gère les aspects financiers avec les montants, statuts et références aux parties impliquées.

La collection `driveSessionsGPS` est particulièrement importante car elle stocke les coordonnées GPS des sessions de conduite. Comme ces données sont très volumineuses (parfois plusieurs centaines de points GPS par session), nous les séparons de notre base principale. Chaque document contient la référence vers la session dans PostgreSQL, le parcours complet avec toutes les coordonnées, les données météo, le type de véhicule et l'horodatage.

## 2. Enregistrement des données

L'enregistrement des données se fait exclusivement de manière automatique par l'application, sans intervention manuelle. Nous n'utilisons jamais l'interface Firebase pour ajouter des données manuellement.

Pour les sessions de conduite, l'enregistrement se déclenche automatiquement quand l'utilisateur termine sa session. La fonction `saveDriveSession()` dans `driveSession.ts` s'occupe de sauvegarder d'abord les métadonnées dans PostgreSQL, puis les coordonnées GPS lourdes dans Firebase avec `addDoc(collection(db, 'driveSessionsGPS'))`. Cette approche hybride nous permet d'optimiser les performances tout en gardant une cohérence des données.

Le marketplace fonctionne différemment avec des interactions utilisateur directes. Quand un utilisateur ajoute un article, `addMarketplaceItem()` upload d'abord l'image vers Firebase Storage avec `uploadBytes()`, récupère l'URL avec `getDownloadURL()`, puis sauvegarde toutes les métadonnées dans Firestore. Les achats sont gérés par `purchaseItem()` qui utilise des transactions batch pour garantir la cohérence entre la mise à jour de l'article et la création de l'enregistrement d'achat.

Tous les timestamps utilisent `serverTimestamp()` pour éviter les problèmes de synchronisation entre les appareils, et nous utilisons `writeBatch()` pour les opérations qui doivent être atomiques.

## 3. Récupération des données

La récupération des données se fait principalement via des requêtes Firestore standard. Pour la communauté, `getDocsFromCommunity()` récupère tous les profils avec `getDocs(collection(db, 'community'))` et mappe les données pour s'assurer que tous les champs optionnels ont des valeurs par défaut.

Le marketplace utilise des requêtes plus complexes avec `query()`, `where()` et `orderBy()` pour filtrer les articles actifs et les trier par date. Par exemple, `getMarketplaceItems()` récupère uniquement les articles qui ne sont ni vendus ni supprimés, triés du plus récent au plus ancien.

Pour les données utilisateur spécifiques comme les achats, nous utilisons des requêtes filtrées avec l'ID utilisateur. `getUserPurchases()` récupère l'historique d'achat complet avec tous les détails de l'article stockés directement dans l'enregistrement d'achat, évitant ainsi des requêtes supplémentaires vers la collection marketplace.

Toutes les fonctions de récupération incluent une gestion d'erreur robuste avec des try/catch qui retournent des tableaux vides en cas d'échec, garantissant que l'application reste fonctionnelle même si Firebase est temporairement indisponible.

## 4. Exemple d'objet json envoyée en db pour driveSession.

```
    //save les données GPS lourdes dans Firebase
    const firebaseData = {
      sessionId: createdSession.id, // Référence vers la session DB
      path: path, // Coordonnées GPS (lourdes)
      weather: weather,
      vehicle: vehicle,
      createdAt: Timestamp.now(),
      offline: offline || false,
      userId: userId
    };

```

## 5. Architecture hybride et justification

Notre choix d'utiliser Firebase en complément de PostgreSQL répond à des besoins spécifiques. PostgreSQL gère les données critiques et structurées comme les comptes utilisateur, les sessions de conduite et les relations entre entités. Firebase prend en charge les données communautaires, le système de marketplace et surtout les coordonnées GPS volumineuses.

Cette architecture hybride nous permet de tirer parti des avantages de chaque système. Firestore excelle pour les données dénormalisées et les requêtes flexibles nécessaires au marketplace et à la communauté. Firebase Storage gère efficacement les images avec des URLs optimisées et un CDN intégré. Pour les coordonnées GPS, la capacité de Firestore à stocker des documents JSON complexes est parfaite pour nos tableaux de points GPS.

Le système fonctionne avec des références croisées entre les deux bases de données, comme dans `driveSessionsGPS` où nous stockons l'ID de la session PostgreSQL pour maintenir la cohérence des données tout en séparant les préoccupations selon le type de données.