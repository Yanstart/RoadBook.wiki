# Résumé coaching 6.b
```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.
WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.
GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu
GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.
TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.
OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation
QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

# 1. Organisation du groupe

Nous avons organisé notre groupe principalement autour de Discord pour la communication quotidienne. Nous avons organisé des appels vocaux toutes les deux semaines environ, parfois plus fréquemment selon les besoins du projet. Ces réunions nous permettaient de faire le point sur l'avancement de chacun, d'expliquer les développements réalisés et de définir les prochains objectifs à atteindre.

Nous nous rendions disponibles sur Discord pour répondre aux questions et aider les autres membres du groupe. Cette organisation nous a permis de maintenir une bonne communication et de résoudre rapidement les problèmes techniques. Nous avons appliqué relativement correctement l'organisation décrite dans le wiki, notamment en ce qui concerne le workflow Git.

# 2. Ambiance dans le groupe

L'ambiance dans le groupe était basée sur l'entraide. Quand un membre n'arrivait pas à lancer l'application ou rencontrait des difficultés techniques, quelqu'un se rendait disponible pour l'aider et lui expliquer ce qu'il devait savoir. Tout le monde avait l'occasion de s'exprimer et chacun l'a fait.

Cependant, nous sommes conscients que nous avons un point faible majeur concernant le suivi du wiki. Nous avons bien progressé dans les trois premières semaines, puis pratiquement plus rien, et nous avons tout finalisé en fin de projet, ce qui est regrettable. Noel s'est principalement occupé de compléter le wiki au début, avec l'ajout rapide de tous les membres par la suite.

# 3. Outils utilisés

## 3.1 Gestionnaire de tâches

Nous avons utilisé un gestionnaire de tâches de type Kanban qui est bien complété. Les colonnes sont organisées de manière appropriée avec les états Backlog, Todo, Doing, To Review et Done. Chacun s'assigne ses propres tâches et les déplace dans les bonnes colonnes selon l'avancement. Nous arrivons facilement à faire la différence entre les User Stories et les tâches techniques.

## 3.2 Gestionnaire de temps

Pour le suivi du temps, nous avons tenté d'utiliser Clockify au début mais sans grande régularité. En fin de projet, nous avons décidé d'utiliser le fichier Excel fourni par le coach sur Teams pour compléter nos horaires et décrire ce que nous avons développé, les US réalisées, etc. Les détails sont disponibles dans le fichier : L04-Roadmap_2T-Web-2025_Suivi-coaching_ETU.xlsx

## 3.3 Outils de communication et de partage

Nous avons principalement utilisé Discord pour la communication quotidienne et les appels vocaux. Teams a également été utilisé pour le partage de fichiers et le suivi avec le coach.

## 3.4 Outils de développement

Pour le développement, nous avons utilisé Android Studio comme IDE principal et Expo Go pour notre application React Native mobile. Android Studio nous servait pour l'émulateur Android, tandis qu'Expo gérait l'environnement natif sans avoir besoin des dossiers .android et .ios et des dépendances natives associées.

Nous avons également utilisé OWASP pour les aspects sécurité, ADB pour les outils de débogage Android, et EAS (solution officielle d'Expo) pour les builds de production.

## 3.5 Autres outils

D'autres outils ont été utilisés selon les besoins spécifiques du projet, mais les principaux restent ceux mentionnés ci-dessus pour assurer le bon fonctionnement de notre application mobile.

# 4. Qualité du code

Nous avons mis en place un linter avec Husky et ESLint (--fix .) pour maintenir la qualité du code. Nous avons également implémenté du DevOps, dont les détails sont mentionnés et détaillés dans les parties spécifiques de notre wiki :

- Partie Git : https://github.com/yanstart/roadbook/wiki/git
- Partie Déploiement : https://github.com/yanstart/roadbook/wiki/deploiement

Nous avons effectué des reviews de code, comme on peut le voir dans nos pull requests sur GitHub. 

Cependant, nous reconnaissons un manquement important : le code n'est pas documenté selon la programmation par contrat (pré/post conditions). Ce manque s'explique principalement par des contraintes de temps qui nous ont poussés à privilégier le développement fonctionnel plutôt que la documentation exhaustive du code.