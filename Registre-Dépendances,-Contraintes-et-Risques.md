# 📑 Plan de pilotage: Dépendances, Contraintes et Risques

**Projet :** [Nom du Projet]  
**Responsable :** [Ton Nom]  
**Version :** 1.0  
**Date :** xx/xx/xxxx

---

## 1. REGISTRE DES DÉPENDANCES
*Éléments indispensables (internes ou externes) à la progression du projet.*

| ID | Tâche Antécédente (La Source) | Tâche Bloquée (La Conséquence) | Responsable | Échéance | Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DEP-01** | Accès aux bases de données sources | Phase d'ingestion (ETL) | DSI / IT Client | Semaine 2 | **Arrêt total** du flux. |
| **DEP-02** | Validation du Cahier des Charges | Début des développements | Mentor / Client | [Date] | **Report global** planning. |
| **DEP-03** | Réception du dictionnaire de données | Modélisation du schéma SQL | Expert Métier | [Date] | **Risque d'erreurs** mapping. |
| **DEP-04** | Configuration de l'env. Cloud | Déploiement et mise en prod | Admin Sys | Semaine 3 | **Livraison impossible**. |
| **DEP-05** | Nettoyage des données (Cleaning) | Analyse exploratoire (EDA) | Data Architect | [Date] | **Qualité biaisée**. |

---

## 2. REGISTRE DES CONTRAINTES
*Limites non négociables qui impactent les choix techniques et l'organisation.*

| ID | Nature de la Contrainte | Tâche Impactée | Source / Justification | Impact sur le Projet |
| :--- | :--- | :--- | :--- | :--- |
| **CON-01** | Langage : Python 3.12 | Développement ETL | Standardisation IT Client | Bibliothèques limitées. |
| **CON-02** | Conformité RGPD | Stockage & Traitement | Règlementation légale | Anonymisation obligatoire. |
| **CON-03** | Hébergement GitHub | Versioning & Wiki | Méthodologie imposée | Traçabilité centralisée. |
| **CON-04** | Délai de 324 heures | Sprint planning | Budget temps académique | Priorisation (MoSCoW). |

---

## 3. ANALYSE DES RISQUES (AMDEC)
*Anticipation des menaces. Criticité (C) = Gravité (G) x Probabilité (P) sur 5.*

| ID | Risque Identifié (Événement) | G | P | C | Tâche Impactée | Plan de Mitigation (Action) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RSQ-01** | Données sources corrompues | 5 | 3 | **15** | Analyse (EDA) | Script de Data Quality Check. |
| **RSQ-02** | Retard de validation client | 3 | 4 | **12** | Jalons de livraison | Relances J-2 et J-1 (Email). |
| **RSQ-03** | Incompatibilité de librairie | 4 | 2 | **8** | Environnement dev | Utilisation de `requirements.txt`. |
| **RSQ-04** | Perte accidentelle de code | 5 | 1 | **5** | Intégrité du projet | Push quotidien sur GitHub. |
| **RSQ-05** | Indisponibilité du Mentor | 3 | 2 | **6** | Revue de sprint | Wiki à jour pour autonomie. |

---

## 4. GOUVERNANCE ET ESCALADE
* **Suivi hebdomadaire :** Mise à jour lors du Comité de Suivi (COSU).
* **Alerte critique :** Tout élément avec une criticité $\ge 12$ est remonté au **Chef de Projet**.
* **Validation :** Les risques sont clos uniquement après vérification de l'efficacité de l'action corrective.