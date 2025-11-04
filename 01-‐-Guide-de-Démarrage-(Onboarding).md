# 🚀 Guide de Démarrage et Onboarding (Équipe Dev)

Bienvenue dans l'équipe Tech d'i-interim !

Ce guide est votre point de départ. Suivre ces étapes vous permettra d'être opérationnel(le) et de contribuer au code le plus rapidement possible.

---

## Étape 1 : Accès et Comptes

Voici les comptes et accès essentiels à demander ou à configurer lors de votre premier jour :

### ✅ Checklist des Accès

| Ressource | Action | Responsable |
| :--- | :--- | :--- |
| **GitHub** (i-interim) | Recevoir l'invitation à l'organisation | Chef d'équipe |
| **Slack/Teams** | Rejoindre les canaux `#dev-general` et `#missions-alerte` | Chef d'équipe |
| **Jira/Trello** | Recevoir un compte et être assigné au tableau de bord | Chef de Projet |
| **Serveurs (SSH)** | Clés SSH configurées et ajoutées au serveur de déploiement | Infra/Vous |
| **Base de données** | Accès à la DB de développement (identifiants locaux) | Infra/Vous |

---

## Étape 2 : Configuration de l'Environnement Local

Vous utiliserez un environnement basé sur Docker pour assurer la parité avec la production.

### 💻 Configuration de Base

1.  **Installer Git :** S'assurer que Git est installé et configuré (nom, email).
2.  **Installer Docker Desktop :** Docker est essentiel pour faire tourner nos services localement.
3.  **Installer l'IDE :** Nous utilisons majoritairement **VS Code** (recommandé).
4.  **Installer Node.js & npm (version stable) :** `Node.js vX.X` est requis pour les projets Frontend et Backend.

### ☁️ Clonage et Lancement des Projets

> **⚠️ NOTE IMPORTANTE :** Les noms de dépôts ci-dessous (NOM-DU-DEPOT-CORE, etc.) sont des **placeholders**. Ils seront mis à jour par l'équipe d'infrastructure dès que les dépôts de code seront créés. En attendant, ces étapes décrivent le *processus* que vous devrez suivre.

Une fois les outils de base installés, clonez et lancez les projets principaux :


1.  **Dépôt principal (Le "Core") :**
    * Commencez par cloner et configurer le dépôt de l'application principale qui sert de base à notre métier.
    * Une fois que vous maîtrisez le workflow sur ce dépôt, vous pourrez vous attaquer aux projets spécifiques.

    ```bash
    # Exemple : Le cœur de l'application, ex: i-interim-webapp
    git clone git@github.com:i-interim/NOM-DU-DEPOT-CORE.git
    cd NOM-DU-DEPOT-CORE
    ```

2.  **Lancement des conteneurs :**
    ```bash
    # Télécharge et lance tous les micro-services nécessaires
    docker compose up -d
    ```
3.  **Installation des dépendances :**
    ```bash
    # Pour le projet React Frontend
    npm install
    # Pour le projet Node.js API
    npm install --prefix ./backend/api
    ```
4.  **Accès Local :** L'application est maintenant accessible via votre navigateur sur `http://localhost:3000`.


---

## Étape 3 : Culture et Documentation

Ces ressources vous aideront à comprendre notre façon de travailler :

| Document | Description | Lien |
| :--- | :--- | :--- |
| **Règles Métier** | Comprendre les spécificités de l'intérim | [[Règles Métier (Business Rules)]] |
| **Standards de Code** | Nos conventions pour les PR et les commits | [[Standards de Code et Conventions]] |
| **Vue Architecture** | Schéma de notre infrastructure | [[Vue d'Ensemble de l'Architecture]] |
| **FAQ Technique** | Questions fréquentes de l'équipe | [[FAQ Technique]] |

---

> **Besoin d'aide ?** N'hésitez jamais à poser une question dans le canal Slack/Teams **#dev-general**. Un mentor vous sera assigné pour votre première semaine.