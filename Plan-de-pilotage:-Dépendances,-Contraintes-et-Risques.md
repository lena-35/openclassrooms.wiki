# 📑 Plan de pilotage: Dépendances, Contraintes et Risques

**Projet :** [Nom du Projet]  
**Responsable :** [Ton Nom]  
**Version :** 1.0  
**Date :** xx/xx/xxxx

---

## 1. Registre des dépendances
*Éléments externes indispensables à la progression du projet.*

| ID | Libellé de la Dépendance | Responsable | Échéance | Impact si blocage |
| :--- | :--- | :--- | :--- | :--- |
| **DEP-01** | Accès aux bases de données sources | DSI / IT Client | Semaine 2 | Arrêt de la phase d'ingestion (ETL). |
| **DEP-02** | Validation du Cahier des Charges | Mentor / Client | [Date] | Report de toutes les phases de dev. |
| **DEP-03** | Dictionnaire de données métier | Expert Métier | [Date] | Risque d'erreurs de mapping SQL. |
| **DEP-04** | Création de l'environnement Cloud | Admin Sys | Semaine 3 | Impossibilité de déployer la solution. |

---

## 2. Registre des contraintes
*Limites techniques, légales ou organisationnelles imposées.*

| Catégorie | Description de la Contrainte | Source / Justification |
| :--- | :--- | :--- |
| **Technique** | Langage : Python 3.12 | Standard imposé par l'infrastructure. |
| **Légale** | Conformité RGPD | Manipulation de données personnelles. |
| **Temporelle** | Livraison finale au [Date] | Fin de session / Budget temps. |
| **Ressources** | Documentation sur Wiki GitHub | Centralisation de la connaissance. |
| **Sécurité** | Anonymisation des données sensibles | Sécurité des données clients. |

---

## 3. Analyse des risques (AMDEC)
*Anticipation des menaces. Criticité (C) = Gravité (G) x Probabilité (P) sur 5.*

| ID | Risque Identifié | G | P | C | Plan de Mitigation (Action) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RSQ-01** | Qualité des données insuffisante | 5 | 3 | **15** | Développement d'un script de Data Quality. |
| **RSQ-02** | Retard de validation client | 3 | 4 | **12** | Relances automatiques J-2 et J-1. |
| **RSQ-03** | Incompatibilité de librairies | 4 | 2 | **8** | Utilisation d'un environnement `venv`. |
| **RSQ-04** | Perte de code (Crash machine) | 5 | 1 | **5** | Push quotidien sur le dépôt distant Git. |
| **RSQ-05** | Glissement du périmètre (Scope) | 4 | 3 | **12** | Application stricte de la méthode MoSCoW. |

---

## 4. Gouvernance et escalade
* **Suivi hebdomadaire :** Mise à jour du registre lors du Comité de Suivi (COSU).
* **Alerte critique :** Tout risque ou retard de dépendance avec une criticité $\ge 12$ est immédiatement remonté au **Chef de Projet**.
* **Validation :** Les risques sont clos uniquement après vérification de l'efficacité de l'action corrective.