# 🗺️ Vue d'Ensemble de l'Architecture Technique

Cette page est le point de référence pour comprendre comment les différents systèmes d'i-interim interagissent entre eux, du Frontend jusqu'à la Base de Données.

---

## 1. Modèle Architectural Général

### 🌐 Choix Architectural

Notre système est construit sur un modèle d'**Architecture Micro-Services**.

Ce choix permet une évolution indépendante des services et une simplicité de déploiement.

### 📈 Diagramme de Flux (Conceptuel)



> **En cours de conception**

---

## 2. Répartition des Composants (La Stack)

Voici la liste des technologies et des composants utilisés dans les différentes couches de notre système :

| Composant | Technologie/Langage Principal | Rôle / Description | Dépôt GitHub Associé |
| :--- | :--- | :--- | :--- |
| **Frontend/App Web** | `React` [**OU** `Vue.js`, `Next.js`] | Interface utilisateur pour les Intérimaires et les Clients. | `[En cours]` |
| **API Backend (Cœur)**| `Node.js` (`Express.js`/`NestJS`) | Logique métier (missions, contrats) et API REST principale. | `[en cours]` |
| **API Tiers/Paiement** | `Python` (`Flask`/`Django`) | Micro-service gérant l'intégration avec les services externes (Stripe, Banques). | `[il faut voir]` |
| **Base de Données** | `PostgreSQL` | Base de données relationnelle principale pour les données critiques. | (Non applicable) |
| **Cache/Messagerie**| `Redis` / `RabbitMQ` | Gestion des sessions, cache des données de référentiel, files d'attente des tâches asynchrones. | (Non applicable) |

---

## 3. Infrastructure et Environnements

Nous utilisons les outils suivants pour gérer et déployer nos applications :

### ☁️ Cloud et Hosting

* **Fournisseur Cloud :** **Il faut voir**
* **Conteneurisation :** `Docker` (utilisé dans tous les environnements).
* **Orchestration :** Non applicable pour l'instant.

### ⚙️ CI/CD (Intégration et Déploiement Continus)

* **Outil CI/CD :** GitHub Actions
* **Environnements :**
    * **`DEVELOPPEMENT` :** Environnement local ou partagé pour les tests unitaires/intégration.
    * **`STAGING` :** Environnement miroir de la Production pour la validation finale (recette).
    * **`PRODUCTION` :** Environnement en direct, accessible aux utilisateurs finaux.
* **Processus de Déploiement :** ex: "Merge sur `main` lance le déploiement sur Staging.
    * **Détails complets :** Voir [[Déploiement (CI/CD)]].

---

## 4. Règles d'Architecture et Bonnes Pratiques

* **Communication Inter-Services :** Les services communiquent entre eux via HTTP (REST).
* **Authentification :** Nous utilisons [il faut voir JWT ou OAuth2] pour les applications externes et internes.
* **Logging & Monitoring :** Nous centralisons les logs dans [il faut voir ELK/Loki] et utilisons [il faut voir le serveur, Prometheus/Grafana] pour le monitoring.

---