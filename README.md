# LA Enforcer – Full System

## Présentation

**LA Enforcer** est un projet personnel réalisé dans le cadre de ma reconversion vers le développement.

Il s’agit d’un système complet autour d’un jeu rétro, permettant de générer, envoyer, stocker et consulter des scores.

Le projet couvre l’ensemble de la chaîne technique, du programme natif jusqu’à une interface web.

---

## Architecture

Le système est composé de plusieurs modules :

* **Jeu en C**
  Jeu DOS (émulé grâce à DosBox), avec affichage VGA et moteur physique simple. Génère un fichier de score (`SCORE.DAT`).

* **Client en Go**
  Lit le fichier, décode les données et envoie le score via HTTP

* **Serveur Spring Boot**
  Expose une API REST et stocke les scores en base (PostgreSQL / Supabase)

* **Interface web (JavaScript)**
  Affiche un leaderboard avec gestion de cache côté client

---

## Flux de données

```
[ Jeu en C ]
      ↓
[ SCORE.DAT ]
      ↓
[ Client Go ]
      ↓
[ API REST - Spring Boot ]
      ↓
[ Base PostgreSQL (Supabase) ]
      ↓
[ Interface Web ]
```

---

## Repositories

* [Jeu ( C )](https://github.com/julien-correard/LA-enforcer-game)
* [Client (Go)](https://github.com/julien-correard/LA-enforcer-client)
* [Serveur (Spring Boot)](https://github.com/julien-correard/LA-enforcer-server)
* [Interface Web](https://github.com/julien-correard/LA-enforcer-web)

---

## Objectifs du projet

* Comprendre et mettre en œuvre une architecture complète
* Faire communiquer plusieurs technologies entre elles
* Manipuler des formats de données et des échanges réseau
* Concevoir une API REST simple
* Gérer des problématiques concrètes (latence, cache, erreurs réseau)

---

## Démarche

Ce projet s’inscrit dans une démarche d’apprentissage progressive. Parti d'un jeu en C envisagé comme un hobby, j'ai ensuite conçu cet écosystème de partage de score qui m'a permis de découvrir les aspects du développement web moderne.


---

## Auteur

Julien Correard

---

## Licence

Projet sous licence MIT. Voir le fichier LICENSE.
