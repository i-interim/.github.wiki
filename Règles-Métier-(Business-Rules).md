# 📜 Règles Métier (Business Rules) d'i-interim

> **🚨 AVERTISSEMENT : NE PAS CODER SUR CETTE BASE SANS VÉRIFICATION**
>
> Cette page est un **MODÈLE DE STRUCTURE** créé pour le lancement du Wiki.
>
> Les valeurs numériques (coefficients, pourcentages, délais) et certains noms d'entités sont des **EXEMPLES GÉNÉRIQUES**.
>
> **Action Requis :** Le responsable du département Finance/Opérations doit valider et remplacer toutes les valeurs factices par les **données légales et contractuelles réelles d'i-interim** dès que possible.

---

Cette page centralise les concepts, les états et les logiques qui régissent notre activité d'agence d'intérim. Comprendre ces règles est essentiel pour développer et maintenir nos applications de manière cohérente et légale.

---

## 1. Concepts Clés et Terminologie

Pour éviter toute confusion, voici la définition des entités métier principales utilisées dans notre code et notre base de données :

| Terme | Définition métier | Entité/Modèle DB associé |
| :--- | :--- | :--- |
| **Intérimaire** | Le collaborateur postulant ou en mission. | `Users_Interimaires` |
| **Client** | L'entreprise qui poste l'offre de mission. | `Company_Clients` |
| **Mission (Offre)** | Le besoin de personnel temporaire exprimé par le Client. | `Missions` |
| **Contrat** | Document légal liant l'Intérimaire à i-interim pour une Mission spécifique. | `Contracts` |
| **Relevé d'Heures** | Document soumis par l'Intérimaire pour valider ses heures travaillées. | `Time_Sheets` |

---

---

## 2. Le Cycle de Vie d'une Mission

Comprendre le flux d'états d'une Mission est critique pour les mises à jour et les notifications.

### 🔄 États d'une Entité `Mission`

| État | Description | Actions possibles (Développeur) |
| :--- | :--- | :--- |
| **BROUILLON** | Création de la Mission, pas encore visible publiquement. | Peut être éditée/supprimée. |
| **OUVERTE** | Mission visible sur le site et proposée aux Intérimaires qualifiés. | `UPDATE status = 'CLOSED'` si durée dépassée. |
| **EN COURS** | Un Contrat est signé et l'Intérimaire a commencé le travail. | Débloque la création de `Time_Sheets`. |
| **TERMINÉE** | Mission accomplie (date de fin atteinte ou rupture de contrat). | Déclenche le processus de Facturation. |
| **ANNULÉE** | Mission retirée avant le début ou sans signature de Contrat. | Supprimer les candidatures associées. |

---

## 3. Logique de Qualification et Matching

Le cœur de notre plateforme est la mise en relation.

### 3.1. Règle de Qualification Initiale

Un Intérimaire peut voir une Mission si et seulement si :
* Le champ `sector` de l'Intérimaire correspond à l'un des champs `sector` de la Mission **ET**
* L'Intérimaire possède au moins **50%** des compétences (`skills`) requises **OU** possède un **Diplôme/Certification** critique requis (ex: CACES pour la Logistique).

### 3.2. Contraintes de Candidature

* Un Intérimaire ne peut pas postuler à une Mission s'il a déjà un Contrat `EN COURS` chevauchant les dates de la nouvelle Mission.
* Le système doit bloquer plus de **3 candidatures simultanées** sur des Missions `OUVERTES` non encore pourvues.

---

## 4. Logique de Paie et Facturation

Ces règles sont sujettes à des mises à jour légales.

### 💶 Calcul du Coût Horaire

* **Taux Horaire Brut (THB) :** C'est le prix affiché.
* **Coefficient de Facturation :** Le montant facturé au Client est `THB * Coefficient_i-interim`.
    * *Valeur actuelle du Coefficient :* **1.85** (à vérifier avec la finance).
* **Indemnité de Fin de Mission (IFM) :** Doit être appliquée (10% du salaire brut total) sauf en cas de faute grave ou de rupture anticipée à l'initiative de l'Intérimaire. **(Implémenter un flag `is_eligible_ifm`)**

---

### 📚 Liens Relatifs

* **Détails Sectoriels :** Pour les règles spécifiques à l'Aéroportuaire, au Médical, etc. : [[Spécificités Sectorielles]]
* **Documentation Légal (Externe) :** [Lien vers l'espace de documentation juridique/RH]