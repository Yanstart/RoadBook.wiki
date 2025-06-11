# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

## Méthodologie générale

Nous avons adopté une stratégie de testing en forme de pyramide afin de garantir la qualité et la fiabilité de l'application **RoadBook**. Cette approche repose sur plusieurs niveaux de tests complémentaires, chacun ciblant un aspect spécifique de l'application.

À la base de cette pyramide, on retrouve les tests unitaires, qui permettent de valider chaque fonction ou composant de manière isolée. Viennent ensuite les tests d'intégration, qui s'assurent que les différents modules communiquent correctement entre eux. Nous avons également mis en place des tests de performance pour vérifier que les fonctionnalités critiques respectent les attentes en matière de temps de réponse. Enfin, les tests end-to-end viennent compléter l’ensemble pour valider le bon fonctionnement de l’application dans des scénarios complets proches de l’utilisation réelle.

le répertoire de tests de l'application se trouvant ici:

- [lien vers le répertoire de test dans le github](https://github.com/Yanstart/RoadBook/tree/yanstart/features/profile/client/__tests__) 

## Types de tests et technologies utilisées

### Tests unitaires

Nous utilisons **Jest**, couplé à **React Testing Library** et **React Native Testing Library**. Ce choix s’explique par la robustesse de Jest, qui est le framework de référence pour les projets React et React Native. Il fournit un environnement de test complet avec des fonctionnalités intégrées telles que le mocking, les assertions et le calcul de la couverture de code. Grâce à React Testing Library, nous testons nos composants en nous rapprochant le plus possible du comportement réel de l’utilisateur.

### Tests d’intégration

Ces tests sont également réalisés avec **Jest**, en utilisant des outils de mock comme **Axios Mock Adapter** pour simuler les réponses d’API et un mock d’**AsyncStorage** pour émuler le stockage local. Cette approche nous permet de tester les interactions entre services sans avoir à dépendre d’infrastructures externes, tout en gardant un haut niveau de précision dans la simulation des comportements attendus.

### Tests de performance

Nous avons intégré des mesures de temps personnalisées dans notre suite de tests Jest. Cela nous permet de suivre les performances des opérations critiques (telles que les accès au cache ou les appels API) et de nous assurer qu’elles respectent les seuils définis. L’objectif est de maintenir une application fluide et réactive, même dans des scénarios de charge réalistes.

## Utilisation de la base de données dans les tests

L’usage de la base de données varie selon le type de test :

- Pour les **tests unitaires**, nous utilisons uniquement des mocks. Aucune base de données réelle n’est sollicitée, ce qui permet d’assurer une exécution rapide et isolée des tests.
- Dans le cadre des **tests d’intégration**, une base de données PostgreSQL dédiée est utilisée. Elle est entièrement isolée de la production afin de garantir la fiabilité des résultats et d’éviter tout impact sur les données réelles.
- Pour les **tests de performance**, les données sont également mockées. Cela nous permet d’avoir un environnement contrôlé, indispensable à la reproductibilité des mesures de performance.

## Pipeline DevOps et intégration continue

Le pipeline CI/CD est configuré pour exécuter des tests lors des pushes sur les branches `develop` et `main`, ainsi que lors des pull requests.

L'intégration continue fait partie intégrante de notre stratégie de testing. Nous avons mis en place un pipeline GitHub Actions qui s'exécute automatiquement à chaque push sur les branches `develop` et `main`, ainsi qu'à chaque pull request.

Notre pipeline comprend deux jobs principaux qui s'exécutent en parallèle. Le premier job se charge de l'analyse statique du code avec ESLint, générant un rapport HTML détaillé qui est automatiquement uploadé comme artefact GitHub. Ce rapport nous permet de maintenir la qualité du code et de détecter les problèmes potentiels avant qu'ils n'atteignent la production.

Le second job exécute l'ensemble de notre suite de tests avec génération automatique du rapport de couverture. Même si les seuils de couverture ne sont pas encore atteints (nous avons volontairement configuré des seuils à 0% pour éviter de bloquer le développement), le pipeline continue de fonctionner tout en nous alertant sur les zones qui nécessitent plus de tests.

Cette approche nous permet de détecter rapidement les régressions et de maintenir un niveau de qualité constant tout au long du développement. Les rapports générés sont conservés pendant 90 jours et peuvent être consultés directement depuis l'interface GitHub Actions.

### Artefacts accessible ici (attention lien de télèchargement) :

[ici](https://github.com/Ajkll/RoadBook/actions/runs/15580386426/artifacts/3303668273)


Le rapport de couverture global de l'application est généré automatiquement à chaque exécution des tests et accessible via une interface web claire et détaillée avec des métriques précises par fichier et par dossier.

## Commandes de Test

Les tests sont intégrés directement dans le pipeline CI/CD. Vous pouvez exécuter certains tests localement en utilisant les commandes suivantes :



### Tests Unitaires
```bash
npm test -- --t "Unitaire"
```

### Tests d'Intégration
```bash
npm test -- --t "Integration"
```

### Tests de Performance
```bash
npm test -- --t "Performance"
```

### Tests de Sécurité
```bash
npm test -- --t "Security"
```

### Exécution de tous les tests
```bash
npm test
```


### Image du rendue (globale) :

![image](https://github.com/user-attachments/assets/a831628f-2e91-4fbe-b5f3-1a5b6a22f77c)

---

Ce cadre de testing nous permet de détecter les bugs tôt dans le cycle de développement, de valider les comportements attendus et de garantir une expérience utilisateur fluide et cohérente tout au long de l’utilisation de l’application.


# 2. Tests effectués

# 2.1 Tests unitaires : Outils et Bilan

**Outil de test :** Jest v29.7.0 avec React Testing Library  
**Configuration :**
- **Preset :** `jest-expo` pour compatibilité React Native
- **Setup :** Mock d'AsyncStorage et suppression des logs en mode test
- **Coverage :** Rapports HTML et LCOV générés

### Résultats tests unitaires

__tests__\uniTest\DistanceChart.test.tsx
__tests__\uniTest\profileService.test.ts
  Profile Service - Unit Tests
    Profile Avatar Update
      ✓ should create proper FormData for image upload
      ✓ should detect correct MIME type from file extension
      ✓ should update user state with new profile picture
__tests__\uniTest\roadsStats.test.js
__tests__\uniTest\weatherService.test.ts
  Weather Service - Tests Complets
    Error Handling
      ✓ should log error when cleanCache fails
      ✓ should log error when findInCache fails
      ✓ should log error when addToCache fails
  Weather Service - Tests Complets
    Cache Management
      ✓ should clean cache by removing expired items
      ✓ should handle empty cache keys gracefully
      ✓ should log error when a cache key references a non-existent item
      ✓ should log error when cache key references missing item in findInCache     
      ✓ should find valid cache item matching criteria
      ✓ should not find cache item when distance is too far
      ✓ should not find cache item when time difference is too large
      ✓ should not find expired cache item
      ✓ should add new item to cache and update keys
      ✓ should handle full cache by keeping only MAX_CACHE_ITEMS most recent items 
      ✓ should handle corrupted cache data gracefully
  Weather Service - Tests Complets
    getWeather Function - Validation
      ✓ should return null for invalid latitude
      ✓ should return null for invalid longitude
      ✓ should return null for invalid timestamp
      ✓ should handle valid inputs with debug logging
  Weather Service - Tests Complets
    getWeather Function - Cache Behavior
      ✓ should return cached data when available
      ✓ should return null when offline and no cache
  Weather Service - Tests Complets
    getWeather Function - API Calls
      ✓ should handle API timeout error
      ✓ should handle 5xx server errors with retries
      ✓ should handle API response error with status
      ✓ should handle network error without response
      ✓ should cache API response successfully
      ✓ should handle empty API response
      ✓ should handle missing weather data in API response
      ✓ should handle missing historical hour data
  Weather Service - Tests Complets
    Custom Options
      ✓ should use custom time and distance precision options

**Méthodologie pour le choix des valeurs d'input :**
- Boundary testing (valeurs limites)
- Null/undefined handling
- Edge cases (données vides, malformées)
- Happy path scenarios

**Liens vers les tests :**
- Weather Service : `__tests__/uniTest/weatherService.test.ts`
- Profile Service : `__tests__/uniTest/profileService.test.ts`
- Road Stats : `__tests__/uniTest/roadsStats.test.js`
- etc ... `__tests__/uniTest/xxx.yy`

---

# 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

**Outil de test :** Jest avec mocks Axios pour simulation API  
**Nombre de tests :** 8 tests d'intégration répartis sur les services météo et profil

**Méthodologie :**
- Tests des flux complets client-serveur
- Simulation de différents états réseau (connecté/déconnecté)
- Validation des transformations de données
- Gestion des cas d'erreur API

**Tableaux input/output utilisés :**
- Scenarios de cache (hit/miss/expired)
- États réseau variés
- Réponses API simulées (succès/erreur)

**Scripts de test API :**
- `test-api.js` : Tests de connectivité basique
- `test-api-responses.ts` : Tests des réponses complètes



---

# 2.3 Tests end-to-end : Bilan

[SECTION À IMPLÉMENTER - actuellement aucun test E2E en place]  
**Note :** Cette section sera complétée après implémentation des tests E2E.

---

# 3. Rapport de test et interprétation

**Commande d'exécution :** `npm run test:coverage`  
![Rapport détaillé coverage](./detailed-coverage-report.png)

**Interprétation des métriques :**
- **Statements :** Pourcentage d'instructions exécutées
- **Branches :** Couverture des conditions (if/else, ternaires)
- **Functions :** Fonctions appelées au moins une fois
- **Lines :** Lignes de code exécutées

**Seuils de couverture actuels :**  
Rappel : définis à **0% temporairement** pour phase de développement, à ajuster vers des standards plus élevés (**80%+ recommandé**).

```js
// Configuration Jest
coverageThreshold: {
  global: {
    statements: 0,  // À augmenter progressivement
    branches: 0,    // Objectif : 80%+
    functions: 0,   // Objectif : 85%+
    lines: 0,       // Objectif : 80%+
  },
}

nos résutat globaux sont donc en chiffres :

| Fichier      | % Statements | % Branches | % Fonctions | % Lignes | Lignes non couvertes |
|--------------|--------------|------------|-------------|----------|------------------------|
| Tous les fichiers | 2.31%        | 1.80%      | 1.14%       | 2.64%    | -                      |

Cette application est donc encore aux stades de proof off concepts ici dans le cas d'une application réellement déstinée à la production nous viserion au minimume 85% de coverage cohérents et bien réaliser (coverage globale).

```



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_


## Maxime Bongartz
Je vais réaliser une batterie de tests unitaires pour tester ma page [`app/(tabs)/my-routes/stats.tsx`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/app/(tabs)/my-routes/stats.tsx). Pour cela, j'ai d'abord répertorié tous les cas d'utilisation dans un tableau avec le cas et son résultat attendu.

### Tableau useCase :

Catégorie | Description | Input (mockRoads et autres mocks) | Résultat attendu
-- | -- | -- | --
Rendu initial | Données vides | { roads: [] } | 0 min, 0 km, progress-bar visible, textes “Heures totales” et “Distance totale” visibles.
  | Données undefined | { roads: undefined } | 0 min, 0 km visibles.
  | Données null | { roads: null } | 0 min, 0 km visibles.
Calcul des statistiques | Données valides | [{ duration: 30, distance: 10 }, { duration: 45, distance: 15 }, { duration: 90, distance: 25 }] | Durée totale : 2h 45min (165 min), Distance : 50 km, progress-bar avec Progression: 50km.
  | Données avec valeurs manquantes | [{ duration: 30, distance: 10 }, { duration: null, distance: undefined }, { distance: 15 }, { duration: 45 }] | Durée totale : 1h 15min (30 + 45), Distance : 25 km (10 + 15).
  | Objets vides | [{}, {}, {}] | 0 min, 0 km.
Formatage de la durée | Minutes seulement | [{ duration: 45, distance: 10 }] | 45 min.
  | Heures exactes | [{ duration: 120, distance: 10 }] | 2h.
  | Heures + minutes | [{ duration: 150, distance: 10 }] | 2h 30min.
  | Durée zéro | [{ duration: 0, distance: 10 }] | 0 min.
Intégration des hooks | useTheme appelé | { roads: [] } | useTheme a été appelé.
  | useRouter appelé | { roads: [] } | useRouter a été appelé.
  | usePathname appelé | { roads: [] } | usePathname a été appelé.
  | useRoads appelé | { roads: [] } | useRoads a été appelé.
Gestion du swipe | Swipe gauche depuis /stats | Route actuelle : /my-routes/stats, translationX: -60 | Navigation vers /my-roads.
  | Swipe droite depuis /my-roads | Route actuelle : /my-routes/my-roads, translationX: 60 | Navigation vers /stats.
  | Swipe trop faible | Route actuelle : /my-routes/stats, translationX: 30 | Aucune navigation (push non appelé).

### Implémentation 
Ensuite, j'ai implémenté les tests sous forme de tests unitaires. Voici le lien direct vers ces tests : [`__tests__/uniTest/roadsStats.test.js`](https://github.com/Yanstart/RoadBook/blob/yanstart/features/profile/client/__tests__/uniTest/roadsStats.test.js).

### Bilan des tests
Ensuite, j'ai lancé les tests et voici les résultats :
```
__tests__\uniTest\roadsStats.test.js
  MyRoutes
    Rendu initial
      ✓ devrait rendre le composant correctement avec des données vides
      ✓ devrait rendre correctement avec des données undefined
      ✓ devrait rendre correctement avec des données null
  MyRoutes
    Calcul des statistiques
      ✓ devrait calculer correctement les totaux avec des données valides
      ✓ devrait gérer les valeurs manquantes dans les données
      ✓ devrait calculer correctement avec des objets vides
  MyRoutes
    Formatage de la durée
      ✓ devrait formater correctement les durées en minutes seulement
      ✓ devrait formater correctement les heures exactes
      ✓ devrait formater correctement les heures avec minutes
      ✓ devrait gérer la durée zéro
  MyRoutes
    Intégration des hooks
      ✓ devrait appeler useTheme pour récupérer les couleurs
      ✓ devrait appeler useRouter pour la navigation
      ✓ devrait appeler usePathname pour connaître la route actuelle
      ✓ devrait appeler useRoads pour récupérer les données
  MyRoutes
    Gestion du swipe
      ✓ devrait naviguer vers /my-roads en swipe gauche depuis /stats
      ✓ devrait naviguer vers /stats en swipe droite depuis /my-roads
      ✓ ne devrait pas naviguer si le swipe est trop faible
__tests__\uniTest\weatherService.test.ts
  Weather Service - Unit Tests
    Error Handling
      ✓ should log error when cleanCache fails
      ✓ should log error when findInCache fails
      ✓ should log error when addToCache fails
  Weather Service - Unit Tests
    Cache Management
      ✓ should clean cache by removing expired items
      ✓ should log error when a cache key references a non-existent item
      ✓ should log error when cache key references missing item in findInCache
      ✓ should find valid cache item matching criteria
      ✓ should not find cache item when distance is too far
      ✓ should add new item to cache and update keys
```
- Le code coverage pour mon fichier :

![image](https://github.com/user-attachments/assets/a215ccbb-0d26-4731-8559-039620c72905)

| File       | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s |
|------------|---------|----------|---------|---------|-------------------|
| stats.tsx  | 100     | 100      | 100     | 100     |                   |

- % Stmts : représente le % d'instructions qui ont été testées
- % Branch : représente le % de branches conditionnelles (if/else, switch, opérateurs ternaires, etc.) qui ont été testées
- % Funcs : représente le % de fonctions définies dans le fichier qui ont été appelées/exécutées pendant les tests
- % Lines : représente le % de lignes de code qui ont été exécutées au moins une fois pendant les tests

### Conclusion
On peut voir que le fichier `stats.tsx` a été testé à 100 %, autant au niveau des instructions, des branches conditionnelles, des fonctions testées que de la proportion des lignes testées. Dans la section `Uncovered Line #s` on peut voir qu'aucune ligne n’a été oubliée.


## 4.2 Etudiant 2: Noël Junior Yando Fotso
# Stratégie de testing du module Profil

## Types de tests mis en place

### Tests unitaires
Les tests unitaires sont utilisés pour tester des fonctions et composants isolés, sans dépendances externes. Pour les fonctionnalités liées au profil, nous avons mis en place des tests unitaires pour vérifier :
- La création correcte des données pour l'upload d'image
- La détection des types MIME en fonction de l'extension de fichier
- La mise à jour de l'état utilisateur après changement de photo de profil

**Exemple** : `client/__tests__/uniTest/profileService.test.ts`

### Tests d'intégration
Les tests d'intégration vérifient que différents modules fonctionnent correctement ensemble. Pour le profil, nous testons l'intégration entre le service de profil côté client et l'API backend :
- La mise à jour de l'avatar de profil via l'API
- La gestion des erreurs API (taille d'image trop grande)
- La gestion des erreurs de connexion

**Exemple** : `client/__tests__/integration/profileService.integration.test.ts`

### Tests de performance
Nous avons également mis en place des tests de performance pour garantir que les opérations liées au profil s'exécutent dans un délai acceptable :
- Mise à jour de l'avatar du profil en moins de 500ms
- Mise à jour des informations du profil en moins de 300ms
- Gestion efficace des opérations concurrentes

**Exemple** : `client/__tests__/performance/profilePerformance.test.ts`

## Choix des outils de test

### Jest
Nous utilisons Jest comme framework de test principal pour tous nos types de tests. Jest offre un environnement de test complet avec des fonctionnalités de mocking puissantes, ce qui est essentiel pour isoler les composants lors des tests unitaires.

### React Testing Library
Pour les tests de composants UI liés au profil, nous utilisons React Testing Library en complément de Jest, permettant de tester les composants React d'une manière qui reflète l'utilisation réelle par les utilisateurs.

### Axios Mock Adapter
Pour simuler les appels API dans nos tests d'intégration, nous utilisons des mocks d'Axios qui nous permettent de contrôler les réponses simulées du serveur sans effectuer de véritables requêtes réseau.

## Base de données pour les tests

Pour nos tests, nous utilisons une base de données dédiée aux tests, distincte de l'environnement de production :

### Base de données de test
- **Type** : Base de données PostgreSQL dédiée aux tests
- **Configuration** : Définie dans les fichiers de configuration spécifiques aux tests
- **Initialisation** : La base de données de test est initialisée avec des données de test avant l'exécution des tests et nettoyée après

### TestContainers (pour les tests serveur)
Pour certains tests serveur qui nécessitent une base de données complète, nous utilisons TestContainers qui permet de créer dynamiquement des instances Docker de bases de données PostgreSQL isolées pour les tests.

## Pourquoi ces types de tests ?

1. **Tests unitaires** : Essentiels pour vérifier que chaque fonction ou composant fait exactement ce qu'il est censé faire de manière isolée.

2. **Tests d'intégration** : Nécessaires pour s'assurer que les différentes parties de l'application (frontend, API, backend) fonctionnent correctement ensemble, particulièrement important pour les fonctionnalités de profil qui impliquent des interactions avec le backend.

3. **Tests de performance** : Critiques pour l'expérience utilisateur, surtout pour les opérations comme le téléchargement de photos de profil qui peuvent être gourmandes en ressources.

Cette stratégie de test à plusieurs niveaux nous permet de détecter les problèmes à différentes étapes du développement et d'assurer la fiabilité des fonctionnalités liées au profil utilisateur.

## 4.3 – Alexis Jacobs

### Objectif des tests

Je vais réaliser une batterie complète de tests pour le **service météo** de l'application. Ces tests couvriront les aspects unitaires, d'intégration et de performance. Le service météo est chargé de récupérer les données météorologiques, tout en utilisant un système de cache intelligent pour optimiser les performances et limiter les appels à l'API.

### Cas d'usage pour les tests unitaires

Le tableau suivant présente les différents cas d'usage que je couvre dans les tests unitaires, en me concentrant sur la gestion des erreurs et la logique du cache :

| Catégorie             | Description                                     | Input (mocks et paramètres)                             | Résultat attendu                                                                 |
|----------------------|-------------------------------------------------|----------------------------------------------------------|----------------------------------------------------------------------------------|
| Gestion des erreurs  | Erreur lors du nettoyage du cache               | `AsyncStorage.getItem` rejette avec `Error('Storage error')` | `logger.error` est appelé avec un message d'erreur approprié                   |
|                      | Erreur lors de la recherche en cache            | `AsyncStorage.getItem` rejette avec `Error('Storage error')` | Retourne `null`, `logger.error` est appelé                                    |
|                      | Erreur lors de l'ajout au cache                 | `AsyncStorage.setItem` rejette avec `Error('Storage error')` | `logger.error` est appelé avec un message d'erreur approprié                   |
| Gestion du cache     | Nettoyage des éléments expirés                  | Cache avec un élément frais (1000ms) et un expiré (30j+1ms) | Seul l'élément frais est conservé, l'autre supprimé                            |
|                      | Clé référencée mais élément inexistant          | Clés `['@WEATHER_CACHE_1', '@WEATHER_CACHE_2']`, le premier est `null` | `logger.error` est appelé, seule la clé valide est conservée                 |
|                      | Recherche d'élément manquant                    | Clés présentes mais `item` nul                           | `logger.error` est appelé, retourne `null`                                     |
|                      | Recherche d'élément valide                      | Cache contenant un élément correspondant                 | L'élément est retourné                                                         |
|                      | Distance trop grande                            | `haversineDistance` retourne 2 km, seuil fixé à 1 km     | Retourne `null` car l'élément est trop éloigné                                 |
|                      | Différence de temps trop importante             | Élément avec timestamp de 3 heures, précision de 1 heure | Retourne `null` car l'élément est trop ancien                                  |
|                      | Élément expiré dans le cache                    | Élément créé il y a 31 jours (limite 30 jours)          | Retourne `null` car l'élément est expiré                                       |
|                      | Ajout d'un nouvel élément                       | Nouvel élément, cache vide                              | Deux appels à `AsyncStorage.setItem` (élément + mise à jour des clés)         |
|                      | Gestion du cache plein                          | Cache dépassant MAX_CACHE_ITEMS (50 éléments)           | Seuls les 50 éléments les plus récents sont conservés                          |
|                      | Données corrompues dans le cache                | JSON invalide retourné par `AsyncStorage`               | Retourne `null` et gère l'erreur gracieusement                                 |
| Validation des entrées | Latitude invalide                              | `latitude: NaN`                                          | Retourne `null`, `logger.error` est appelé                                     |
|                      | Longitude invalide                              | `longitude: NaN`                                         | Retourne `null`, `logger.error` est appelé                                     |
|                      | Timestamp invalide                              | `timestamp: -1`                                          | Retourne `null`, `logger.error` est appelé                                     |
|                      | Entrées valides avec debug                      | Paramètres valides                                       | `logger.debug` est appelé avec les paramètres                                  |
| Comportement du cache | Retour des données en cache                     | Cache valide disponible                                  | Retourne les données du cache, `logger.debug` confirme la source               |
|                      | Mode hors ligne sans cache                      | `isConnected: false`, pas de cache                      | Retourne `null`, `logger.info` indique l'absence de connexion                  |
| Appels API           | Timeout de l'API                                | `axios` rejette avec code `ECONNABORTED`                | Retourne `null`, `logger.error` indique le timeout                             |
|                      | Erreurs serveur 5xx avec retry                  | Premier appel échoue (500), retry réussit               | Retourne les données après retry, `logger.warn` pour les échecs                |
|                      | Erreur API avec statut                          | Erreur 400 avec message                                 | Retourne `null`, `logger.error` avec détails de l'erreur                       |
|                      | Erreur réseau sans réponse                      | Erreur réseau générique                                 | Retourne `null`, `logger.error` indique un problème réseau                     |
|                      | Mise en cache de la réponse API                 | Réponse API valide                                      | Données sauvegardées en cache, `logger.debug` confirme la sauvegarde           |
|                      | Réponse API vide                                | `response.data` est `null`                              | Retourne `null`, `logger.warn` indique une réponse vide                        |
|                      | Données météo manquantes                        | Réponse sans `currentConditions`                        | Retourne `null`, `logger.warn` indique l'absence de données météo              |
|                      | Données historiques manquantes                  | Réponse sans données d'heure pour timestamp historique  | Retourne `null`, `logger.warn` indique l'absence de données                    |
| Options personnalisées | Précision temps/distance personnalisée        | `timePrecisionHours: 3`, `distancePrecisionMeters: 2000` | Utilise les paramètres personnalisés pour la recherche en cache                |

---

### Organisation des fichiers de tests

Les tests sont organisés dans trois fichiers distincts, chacun ciblant une facette du service :

- `__tests__/uniTest/weatherService.test.ts` pour les tests unitaires
- `__tests__/integration/weatherService.integration.test.ts` pour les tests d'intégration
- `__tests__/performance/weatherPerformance.test.ts` pour les tests de performance

---

### Architecture des tests

#### Tests unitaires

Ces tests valident les fonctions `cleanCache`, `findInCache` et `addToCache` de manière isolée. Toutes les dépendances sont mockées (AsyncStorage, logger, haversineDistance), ce qui permet de se concentrer uniquement sur la logique métier. Les scénarios testés couvrent à la fois la gestion des erreurs, le traitement du cache et la validation des données.

#### Tests d'intégration

L'objectif ici est de valider l'interaction entre le service météo, l'API distante et le système de cache. Les tests simulent différents contextes (connexion réseau active ou non, présence ou absence de données en cache). Ils permettent d'évaluer le bon déroulement des flux de récupération de données dans des conditions proches de l'utilisation réelle.

#### Tests de performance

Ces tests mesurent les performances du service météo, en particulier l'impact du cache sur les temps de réponse. Ils simulent des requêtes dans différents scénarios, y compris des accès concurrents, pour s'assurer que les performances restent satisfaisantes même en situation de charge.

---

### Résultats des tests

#### Tests unitaires
```
Weather Service - Tests Complets
  Error Handling
    ✓ should log error when cleanCache fails
    ✓ should log error when findInCache fails
    ✓ should log error when addToCache fails
  Cache Management
    ✓ should clean cache by removing expired items
    ✓ should handle empty cache keys gracefully
    ✓ should log error when a cache key references a non-existent item
    ✓ should log error when cache key references missing item in findInCache     
    ✓ should find valid cache item matching criteria
    ✓ should not find cache item when distance is too far
    ✓ should not find cache item when time difference is too large
    ✓ should not find expired cache item
    ✓ should add new item to cache and update keys
    ✓ should handle full cache by keeping only MAX_CACHE_ITEMS most recent items 
    ✓ should handle corrupted cache data gracefully
  getWeather Function - Validation
    ✓ should return null for invalid latitude
    ✓ should return null for invalid longitude
    ✓ should return null for invalid timestamp
    ✓ should handle valid inputs with debug logging
  getWeather Function - Cache Behavior
    ✓ should return cached data when available
    ✓ should return null when offline and no cache
  getWeather Function - API Calls
    ✓ should handle API timeout error
    ✓ should handle 5xx server errors with retries
    ✓ should handle API response error with status
    ✓ should handle network error without response
    ✓ should cache API response successfully
    ✓ should handle empty API response
    ✓ should handle missing weather data in API response
    ✓ should handle missing historical hour data
  Custom Options
    ✓ should use custom time and distance precision options
```

#### Tests d'intégration
```
Weather Service - Real Integration Tests
  ✓ should fetch fresh data from API when no cache exists
  ✓ should return cached data when valid cache exists
  ✓ should return null when offline and no cache
  Edge Cases
    ✓ should handle empty cache keys in findInCache
    ✓ should return null when API returns no data
    ✓ should handle API errors gracefully
  ✓ should fetch fresh data when cache is expired
```

#### Tests de performance
```
Weather Service Performance Tests
  ✓ should respond under 300ms for cached requests
  ✓ should cache improve response time significantly
  ✓ should handle concurrent requests efficiently
```

---

### Couverture de code

![image](https://github.com/user-attachments/assets/053743c9-f068-472e-b1ed-c195c1eb81b3)

Couverture détaillée par fichier :

| Fichier              | % Stmts | % Branch | % Funcs | % Lines | Lignes non couvertes |
|----------------------|---------|----------|---------|---------|----------------------|
| weather.ts           | 94.53   | 87.35    | 88.88   | 94.26   | 191,313,324-331      |

Lien vers l'artefact complet : [Rapport de couverture](https://github.com/Ajkll/RoadBook/actions/runs/15580386426/artifacts/3303668273)

---

### Métriques de performance

- **Requêtes avec cache** : Temps de réponse inférieur à 300 ms
- **Gain via le cache** : Réduction significative du temps d'accès aux données météo
- **Requêtes concurrentes** : 5 requêtes simultanées traitées en moins de 1000 ms

---

### Outils utilisés

Les tests reposent sur les outils suivants :

- **Jest** pour l'ensemble des tests
- **AsyncStorage Mock** pour simuler le stockage local
- **Axios Mock** pour simuler les appels API
- **Performance Monitoring personnalisé** pour mesurer avec précision les temps d'exécution

---

### Conclusion

La couverture des tests est exhaustive :

- **28 tests unitaires** : assurent la robustesse interne du service
- **7 tests d'intégration** : vérifient les interactions externes
- **3 tests de performance** : évaluent les performances dans des contextes réalistes

Cette approche garantit la stabilité et la performance du service météo, tout en couvrant les scénarios critiques de gestion d'erreurs, de cache, et d'optimisation. Ici le resultat s'approcherais a 1 ou 2% prés de 100% si nous testions également les lignes du logger sentry de l'application , ces lignes ne sont cependant pas testés volontairement dans ce fichiez et devrait etre exclut à termes du coverage des autre fichier que le fichier propre aux log de l'application à l'exception de test d'integration ou end to end ... , ici elles sont gardé pour indiquez clairement aux membres que cette fonctonnalité n'est pas encore proprement testé par manque de temps aux vue des contraintes du projets .

## 4.4 Etudiant 4


# Note supplémentairement des information plus orienté pratique sont disponible dans notre readme et dans les note technique des fichier md. repartie dans le code.

- [readme Global](https://github.com/Yanstart/RoadBook/blob/main/README.md)
- [readme Server](https://github.com/Yanstart/RoadBook/blob/main/server/README.md)
- voir également les guide.me , help.me ;
