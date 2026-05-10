# Système de Gestion de la Participation des Salariés - Phase DML 🚀

Ce dépôt contient la mise en œuvre du schéma de base de données et la manipulation des données (DML) pour un système d'information sur la participation des employés aux projets.

## 📝 Présentation

Après avoir défini la structure (DDL), cette phase se concentre sur l'insertion, la mise à jour et la suppression des données pour simuler la gestion réelle des ressources humaines et des projets au sein d'une organisation.

## 🛠️ Opérations DML Réalisées

### 1. Insertion des Données (`INSERT`)
Nous avons alimenté la base avec les données initiales :
- **Départements** : IT, HR, Marketing.
- **Employés** : 5 profils variés (Développeurs, Analystes, etc.).
- **Projets** : 4 projets stratégiques (Refonte web, Infrastructure IT, etc.).
- **Rôles** : Assignation des rôles spécifiques aux employés sur les projets (Frontend, Backend, Coordinateur, etc.).

### 2. Mise à jour des Données (`UPDATE`)
Mise à jour dynamique des responsabilités :
- Modification du rôle de l'employé **101 (John Doe)** en `Full Stack Developer` pour refléter son évolution sur les projets.

### 3. Suppression des Données (`DELETE`)
Gestion du cycle de vie des employés :
- Suppression de l'employé **103 (Mike Brown)** de la table `Employee`.
- Suppression automatique/manuelle de ses participations dans `Employé_Projet` pour maintenir l'intégrité référentielle.

## 🏗️ Structure du Schéma

```mermaid
erDiagram
    DEPARTEMENT ||--o{ EMPLOYEE : "contient"
    DEPARTEMENT ||--o{ PROJET : "gère"
    EMPLOYEE ||--o{ EMPLOYE_PROJET : "participe"
    PROJET ||--o{ EMPLOYE_PROJET : "implique"

    DEPARTEMENT {
        int Num_S PK
        string Label
        string Nom_du_manager
    }
    EMPLOYEE {
        int Num_E PK
        string Nom
        string Position
        decimal Salaire
        int Num_S FK
    }
    PROJET {
        int Num_P PK
        string Titre
        date Date_de_début
        date Date_fin
        int Num_S FK
    }
    EMPLOYE_PROJET {
        int Num_E FK
        int Num_P FK
        string Role
    }
```

## 🚀 Comment utiliser ce projet ?

1.  **Prérequis** : Un serveur SQL (SQL Server, MySQL, PostgreSQL).
2.  **Exécution** :
    - Exécutez le script complet `DDL+DML_Checkpoint.sql`.
    - Le script crée la base de données, les tables, insère les données et applique les modifications demandées.

## 📁 Fichiers
- `DDL+DML_Checkpoint.sql` : Script complet contenant la structure et les manipulations de données.

---
*Projet réalisé pour valider les compétences en manipulation de données SQL (DML).*
