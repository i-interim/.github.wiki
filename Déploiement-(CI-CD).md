# ⚙️ Déploiement (CI/CD) et Gestion des Environnements

Ce guide explique le workflow pour l'intégration de code, le déclenchement des tests, et la mise en production des applications d'i-interim, en utilisant  **GitHub Actions**.

---

## 1. Environnements Officiels

Nous maintenons trois environnements principaux. Assurez-vous que votre code passe les étapes de validation de chacun avant de progresser.

| Environnement | Objectif | Accès URL | Branche Source |
| :--- | :--- | :--- | :--- |
| **DÉVELOPPEMENT** | Travail local. Tests unitaires et d'intégration de base. | `http://localhost:XXXX` | Branches de fonctionnalité (Feature Branches) |
| **STAGING (Recette)** | Environnement miroir de la Production. Validation métier par le Client/PO. | [L'URL Staging] | `staging` |
| **PRODUCTION (Prod)** | Environnement public en direct. | [La Production] | `main` (ou `master`) |

---

## 2. Le Workflow de Développement (Git Flow)

Nous utilisons une version simplifiée du **Git Flow** pour la gestion des branches.

### 2.1. Création et Travail

1.  **Créer une Branche :** Toujours partir de `main` (ou `staging` pour les correctifs critiques).
    * **Convention de Nommage :** `feature/NOM-DE-LA-FONCTIONNALITE` ou `fix/NOM-DU-BUG`.
2.  **Travail :** Développer et commiter régulièrement. Le code ne doit jamais être cassé dans les commits.

### 2.2. Revue de Code (Pull Request - PR)

1.  **Ouverture de la PR :** Lorsque la fonctionnalité est prête (et les tests unitaires OK), ouvrez une Pull Request vers la branche **`staging`**.
2.  **Tests :** L'outil CI/CD [Nom de l'outil] exécute automatiquement les **tests unitaires et les tests d'intégration**.
3.  **Approbation :** Deux approbations de développeurs seniors ou d'un Tech Lead sont requises avant le `merge`.

---

## 3. Procédure de Déploiement

### 3.1. Déploiement vers STAGING

* **Action Déclencheuse :** Un `merge` réussi sur la branche **`staging`**.
* **Processus Automatique :**
    1.  Github action lance la construction de l'image Docker.
    2.  L'image est poussée vers le registre Docker privé.
    3.  Le service est mis à jour sur l'environnement Staging.

### 3.2. Déploiement vers PRODUCTION

**⚠️ ATTENTION : Le déploiement en Production est une étape critique.**

* **Action Déclencheuse :** La **création d'un Tag de version** (ex: `v1.2.0`) **ET/OU** l'approbation du `merge` de `staging` vers **`main`**.
* **Processus Semi-Automatique :**
    1.  Vérification finale que tous les tests ont réussi sur `staging`.
    2.  [Si manuel :] Un développeur/Tech Lead doit valider le déploiement .
    3.  Mise à jour du service Production.
* **Post-Déploiement :** Vérification de l'intégrité (Health Check) et validation des logs dans Grafana etc.

---

## 4. Gestion des Hotfixes (Corrections d'Urgence)

Pour un correctif critique qui ne peut pas attendre le cycle `staging` complet :

1.  **Créer une Branche :** Partir directement de la branche **`main`** (`hotfix/NOM-DU-BUG`).
2.  **Ouvrir une PR :** Vers la branche `main` (avec approbation immédiate).
3.  **Déploiement :** Le `merge` sur `main` déclenche le déploiement en Production.
4.  **Mise à Jour :** Ne pas oublier de **re-merger le `hotfix`** de `main` vers `staging` pour synchroniser les environnements.

---

### 📚 Liens Relatifs

* **Outil CI/CD :** [Lien vers le Dashboard CI/CD]
* **Logs Production :** [Grafana/ELK]
* **Procédure d'Urgence :** [[Gestion des Incidents (Runbook)]]