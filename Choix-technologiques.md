# Résumé coaching 2c
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**Technologies choisies : Node.js avec Express.js**

## 1.1 Justification du choix

Node.js avec Express.js a été choisi pour sa rapidité, sa scalabilité et son écosystème riche. Il permet une gestion efficace des requêtes simultanées et est bien adapté aux applications nécessitant des interactions en temps réel.

### Comparaison avec des technologies concurrentes :

| Technologie | Avantages | Inconvénients |
|------------|-----------|--------------|
| Django (Python) | Sécurité robuste, batteries incluses | Moins performant en temps réel |
| Spring Boot (Java) | Haute performance, stable | Verbeux, configuration complexe |

# 2. Backend : Base de données

**Technologie choisie : PostgreSQL**

## 2.1 Justification du choix

PostgreSQL est une base de données relationnelle robuste qui garantit la conformité ACID et prend en charge des requêtes complexes tout en étant scalable.

### Comparaison avec des technologies concurrentes :

| Technologie | Avantages | Inconvénients |
|------------|-----------|--------------|
| MySQL | Rapide en lecture, facile à configurer | Moins performant pour les requêtes complexes |
| MongoDB | Flexible, performant en NoSQL | Moins adapté aux relations complexes |

# 3. Frontend

**Technologie choisie : React Native**

## 3.1 Justification du choix

React Native permet un développement cross-platform avec une seule codebase, garantissant une bonne performance et une compatibilité avec iOS et Android.

### Comparaison avec des technologies concurrentes :

| Technologie | Avantages | Inconvénients |
|------------|-----------|--------------|
| Flutter | Interface fluide, haute performance | Nécessite l'apprentissage de Dart |
| Kotlin Multiplatform | Intégration native Android | Moins optimisé pour iOS |

# 4. Autres choix

- **Firebase** : Utilisé pour les notifications push et certaines fonctionnalités en temps réel.
- **Docker** : Assure une portabilité et une isolation des services backend.
- **Gestion des états** : Redux sera utilisé pour la scalabilité du frontend.
