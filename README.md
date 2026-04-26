# Plateforme d'Évaluation Adaptative — Documentation Générale

> **Document destiné à un lecteur non technique.**
> Ce fichier décrit l'application dans son ensemble : son objectif, ses utilisateurs, ses technologies, et la structure de ses données. Il peut servir de base à la rédaction d'un rapport de présentation.

---

## Table des matières

1. [Présentation de l'application](#1-présentation-de-lapplication)
2. [Contexte et problème résolu](#2-contexte-et-problème-résolu)
3. [Les trois types d'utilisateurs](#3-les-trois-types-dutilisateurs)
4. [Fonctionnalités détaillées](#4-fonctionnalités-détaillées)
5. [Technologies utilisées (la pile technique)](#5-technologies-utilisées-la-pile-technique)
6. [Structure de la base de données — Diagramme UML](#6-structure-de-la-base-de-données--diagramme-uml)
7. [Description de chaque table de la base de données](#7-description-de-chaque-table-de-la-base-de-données)
8. [Diagramme des relations entre les acteurs](#8-diagramme-des-relations-entre-les-acteurs)
9. [Sécurité de l'application](#9-sécurité-de-lapplication)
10. [Fonctionnement pas à pas d'une session d'examen](#10-fonctionnement-pas-à-pas-dune-session-dexamen)

---

## 1. Présentation de l'application

**AdaptiveMapper** est une plateforme d'évaluation scolaire intelligente, conçue pour les établissements d'enseignement primaire. Elle permet d'organiser et de faire passer des examens diagnostiques adaptatifs aux élèves, directement depuis un navigateur web, sans installation d'aucun logiciel.

L'adjectif **"adaptatif"** est au cœur du système : la difficulté des questions posées à un élève s'ajuste automatiquement en temps réel selon ses réponses. Si l'élève répond correctement, la question suivante sera plus difficile. S'il répond incorrectement, la question suivante sera plus facile. Ce mécanisme permet de localiser avec précision le niveau exact de l'élève, plutôt que de lui imposer un examen uniforme.

À la fin de chaque session, un **rapport pédagogique** est généré automatiquement par une intelligence artificielle. Ce rapport, rédigé en arabe, identifie les lacunes de l'élève et propose des recommandations concrètes au professeur et aux parents.

---

## 2. Contexte et problème résolu

Dans un contexte scolaire classique, évaluer le niveau réel d'un élève nécessite du temps, une correction manuelle et une analyse individuelle. L'enseignant doit souvent gérer 30 élèves simultanément, ce qui rend difficile une évaluation personnalisée.

Cette plateforme résout trois problèmes principaux :

| Problème classique | Solution apportée par l'application |
|---|---|
| Même examen pour tous les niveaux | Questions adaptées en temps réel au niveau de chaque élève |
| Correction manuelle longue | Correction automatique instantanée |
| Rapport de performance absent ou générique | Rapport personnalisé généré par IA pour chaque élève |

---

## 3. Les trois types d'utilisateurs

L'application distingue trois rôles, chacun ayant accès à des fonctionnalités différentes :

### 👨‍💼 L'Administrateur
C'est le gestionnaire global de la plateforme. Il peut :
- Créer, modifier et supprimer des comptes (élèves, enseignants, administrateurs)
- Activer ou désactiver des comptes élèves
- Créer et gérer les **fصols** (classes)
- Créer et gérer les **matières** (ex : Mathématiques, Arabe, Sciences)
- Gérer la **banque centrale de questions** pour toutes les matières
- Voir les statistiques globales de la plateforme (nombre d'élèves, enseignants, etc.)

### 👩‍🏫 L'Enseignant
C'est l'animateur des sessions d'examen. Il peut :
- Consulter les fصols qui lui sont assignés
- Ouvrir et fermer une session d'examen pour une classe et une matière précises
- Générer un **code d'accès à 4 chiffres** que les élèves utilisent pour entrer dans l'examen
- Consulter les résultats et les rapports de chaque élève
- Autoriser un élève à repasser l'examen
- Gérer sa propre banque de questions pour les matières qui lui sont confiées

### 🧒 L'Élève
C'est le passant de l'examen. Il peut :
- S'inscrire sur la plateforme (le compte est ensuite activé par l'administrateur)
- Attendre que l'enseignant ouvre la session
- Entrer le code d'accès affiché par l'enseignant sur le tableau
- Passer l'examen adaptatif (30 questions maximum, 40 minutes)
- Consulter un message de confirmation à la fin de l'examen

---

## 4. Fonctionnalités détaillées

### 4.1 Algorithme adaptatif
L'algorithme de sélection des questions fonctionne selon les règles suivantes :

1. **Niveau de départ :** Chaque élève commence au niveau de difficulté 3 (sur une échelle de 1 à 5).
2. **Bonne réponse :** La difficulté monte d'un cran (ex : 3 → 4).
3. **Mauvaise réponse :** La difficulté descend d'un cran (ex : 3 → 2).
4. **Changement de sujet :** Quand l'élève atteint le niveau maximum sur un sujet, ou après un certain nombre de questions, l'algorithme passe automatiquement au sujet suivant.
5. **Anti-répétition :** Un élève ne voit jamais deux fois la même question dans une même session.

### 4.2 Gestion des sessions
Chaque session d'examen est une entité unique :
- Elle est liée à un **fصل précis** et à une **matière précise**
- Elle génère un **code à 4 chiffres** unique, valide uniquement pendant la durée d'ouverture
- L'enseignant peut **fermer la session** à tout moment, ce qui arrête les examens en cours
- Un élève qui a terminé son examen dans une session ne peut pas le repasser dans la même session (sauf autorisation de l'enseignant)

### 4.3 Rapport IA pédagogique
À la fin de l'examen, le système envoie automatiquement à un service d'intelligence artificielle (Groq/Llama) :
- Le nom de l'élève
- Le nombre de questions répondues
- Le nombre de bonnes réponses
- La liste des compétences échouées (appelées "étiquettes diagnostiques")

L'IA génère ensuite un rapport en arabe, structuré, destiné à l'enseignant, qui identifie les lacunes précises de l'élève et propose des pistes pédagogiques.

### 4.4 Importation en masse de questions
L'administrateur et l'enseignant peuvent importer des centaines de questions en une seule opération, via un fichier **CSV** ou **JSON**. Cela évite de saisir les questions une par une.

### 4.5 Minuterie et gestion du temps
Chaque session d'examen dispose d'un **compte à rebours de 40 minutes**. Si le temps s'écoule :
- L'examen se termine automatiquement
- Les réponses déjà données sont enregistrées
- Un rapport est généré sur la base des réponses existantes

---

## 5. Technologies utilisées (la pile technique)

> **Note pour le lecteur non technique :** Une "pile technique" désigne l'ensemble des outils logiciels utilisés pour construire une application. Chaque outil a un rôle précis, comme les matériaux d'une construction.

### 5.1 Le Serveur — FastAPI (Python)

**FastAPI** est le "moteur" de l'application. C'est un programme Python qui tourne en permanence sur le serveur et qui répond à toutes les demandes des utilisateurs (connexion, récupération de questions, enregistrement des résultats, etc.).

- **Langage :** Python 3
- **Rôle :** Recevoir les requêtes du navigateur, exécuter la logique métier (vérification des codes, adaptation des questions, calcul des scores), et envoyer les réponses.
- **Pourquoi FastAPI :** C'est l'un des frameworks Python les plus rapides et les plus modernes. Il gère très bien les opérations parallèles (plusieurs élèves qui passent l'examen en même temps).

### 5.2 La Base de Données — SQLite avec SQLAlchemy

**SQLite** est la base de données de l'application. C'est un fichier unique (`math_app.db`) qui contient toutes les données : utilisateurs, questions, résultats, sessions.

**SQLAlchemy** est la couche intermédiaire (appelée ORM — *Object Relational Mapper*) qui permet au code Python de "parler" à la base de données sans écrire directement du SQL. Le programmeur manipule des objets Python, et SQLAlchemy les traduit en instructions de base de données.

- **Rôle :** Stocker et retrouver toutes les données de l'application de manière structurée et fiable.

### 5.3 L'Authentification — JWT (JSON Web Tokens)

Quand un utilisateur se connecte avec son nom d'utilisateur et son mot de passe, le serveur lui remet un **"jeton"** numérique (token JWT). Ce jeton est comme un badge d'accès temporaire. Pour chaque action suivante (récupérer une question, enregistrer une réponse), le navigateur présente ce badge. Le serveur vérifie le badge et répond.

- **Sécurité :** Les mots de passe ne sont jamais stockés en clair. Ils sont transformés via un algorithme de hachage irréversible (**bcrypt**) avant d'être enregistrés.

### 5.4 L'Intelligence Artificielle — Groq API (Llama 3.1)

Pour générer les rapports pédagogiques, l'application contacte le service **Groq**, qui héberge un modèle de langage appelé **Llama 3.1 8B**. C'est un modèle de langage similaire à ChatGPT, spécialisé dans la génération de texte.

- **Rôle :** Analyser les données de performance d'un élève et produire un texte pédagogique structuré en arabe.
- **Fiabilité :** Si le service IA est indisponible, le système affiche un message de remplacement et ne bloque pas l'application.

### 5.5 L'Interface Utilisateur — HTML / CSS / JavaScript

L'interface que voit l'utilisateur dans son navigateur est construite avec les technologies web standard :

- **HTML :** Structure de la page (boutons, tableaux, formulaires)
- **Tailwind CSS :** Bibliothèque de styles visuels qui gère les couleurs, les tailles, les espacements
- **daisyUI :** Composants visuels prêts à l'emploi (badges, cartes, boutons stylisés) basés sur Tailwind
- **JavaScript (Vanilla) :** Logique côté client — gestion du timer, animation des questions, affichage des résultats, sans rechargement de page
- **SweetAlert2 :** Fenêtres de dialogue élégantes (confirmations, alertes, messages d'erreur)
- **Chart.js :** Bibliothèque de graphiques pour visualiser les lacunes des élèves sous forme de barres

### 5.6 Architecture globale (résumé visuel)

```
┌─────────────────────────────────────────────────────────────────┐
│                        NAVIGATEUR WEB                           │
│                                                                 │
│   HTML + Tailwind CSS + JavaScript                              │
│   (Interface Admin / Enseignant / Élève)                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │  Requêtes HTTP (via Internet ou réseau local)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   SERVEUR — FastAPI (Python)                    │
│                                                                 │
│   • Authentification JWT                                        │
│   • Algorithme adaptatif                                        │
│   • Gestion des sessions et codes d'accès                       │
│   • Calcul des scores                                           │
│   • Appel à l'IA pour les rapports                              │
└────────────┬────────────────────────────┬───────────────────────┘
             │                            │
             ▼                            ▼
┌────────────────────────┐    ┌───────────────────────────────────┐
│  BASE DE DONNÉES       │    │  SERVICE IA EXTERNE               │
│  SQLite (math_app.db)  │    │  Groq API — Llama 3.1             │
│                        │    │  (Génération de rapports en arabe)│
│  • Utilisateurs        │    └───────────────────────────────────┘
│  • Questions           │
│  • Résultats           │
│  • Sessions            │
│  • Fصols / Matières   │
└────────────────────────┘
```

---

## 6. Structure de la base de données — Diagramme UML

Le diagramme ci-dessous représente les **tables de la base de données** et les **relations entre elles**. Chaque rectangle est une table. Les lignes indiquent comment les tables sont reliées.

```mermaid
erDiagram

    users {
        int id PK
        string username
        string password_hash
        string role
        bool is_active
        bool can_take_test
        json current_quiz_state
        string last_session_code_completed
        int class_id FK
    }

    classes {
        int id PK
        string name
    }

    subjects {
        int id PK
        string name
    }

    questions {
        int id PK
        int subject_id FK
        string question_text
        json options
        string correct_answer
        string topic
        int difficulty
        string diagnostic_tag
    }

    quiz_results {
        int id PK
        int user_id FK
        int class_id FK
        int subject_id FK
        int session_id FK
        string student_name
        int score_correct
        int score_total
        json history
        json wrong_answers
        string ai_report
        datetime created_at
    }

    quiz_sessions {
        int id PK
        int class_id FK
        int subject_id FK
        int created_by_id FK
        string code
        bool is_active
        datetime opened_at
        datetime closed_at
    }

    teacher_class {
        int teacher_id FK
        int class_id FK
    }

    teacher_subject {
        int teacher_id FK
        int subject_id FK
    }

    users ||--o{ quiz_results : "possède"
    users }o--o{ classes : "enseignant affecté à (teacher_class)"
    users }o--|| classes : "élève inscrit dans"
    users }o--o{ subjects : "enseignant affecté à (teacher_subject)"

    classes ||--o{ quiz_results : "contient les résultats de"
    classes ||--o{ quiz_sessions : "accueille"

    subjects ||--o{ questions : "regroupe"
    subjects ||--o{ quiz_sessions : "utilisée dans"
    subjects ||--o{ quiz_results : "évaluée dans"

    quiz_sessions ||--o{ quiz_results : "génère"
    quiz_sessions }o--|| users : "créée par"
```

> **Comment lire ce diagramme :**
> - `||` signifie "exactement un"
> - `o{` signifie "zéro ou plusieurs"
> - `FK` = Clé étrangère (Foreign Key) : un champ qui fait référence à une autre table
> - `PK` = Clé primaire (Primary Key) : l'identifiant unique de chaque enregistrement

---

## 7. Description de chaque table de la base de données

### Table `users` — Les utilisateurs

C'est la table centrale. Elle contient **tous les comptes** de la plateforme, qu'il s'agisse d'élèves, d'enseignants ou d'administrateurs.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique automatique |
| `username` | Texte | Nom d'utilisateur (unique) |
| `password_hash` | Texte | Mot de passe chiffré (jamais le vrai mot de passe) |
| `role` | Texte | Rôle : `student`, `teacher` ou `admin` |
| `is_active` | Booléen | `true` = compte activé, `false` = en attente d'activation |
| `can_take_test` | Booléen | `true` = l'élève peut passer l'examen |
| `current_quiz_state` | JSON | Sauvegarde en cours d'examen (pour reprendre après déconnexion) |
| `class_id` | Entier | Pour les élèves : identifiant de leur fصل |

---

### Table `classes` — Les classes (fصول)

Représente les classes scolaires.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique |
| `name` | Texte | Nom de la classe (ex : "4ème A") |

Chaque classe peut avoir plusieurs élèves inscrits et plusieurs enseignants affectés (via la table de liaison `teacher_class`).

---

### Table `subjects` — Les matières

Représente les disciplines enseignées.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique |
| `name` | Texte | Nom de la matière (ex : "Mathématiques", "Arabe") |

Chaque matière possède une banque de questions et peut être confiée à plusieurs enseignants.

---

### Table `questions` — La banque de questions

Contient toutes les questions disponibles pour les examens.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique |
| `subject_id` | Entier | Matière à laquelle appartient cette question |
| `question_text` | Texte | L'énoncé de la question |
| `options` | JSON | Liste des 4 choix de réponses |
| `correct_answer` | Texte | La bonne réponse |
| `topic` | Texte | Le sous-thème (ex : "Fractions", "Géométrie") |
| `difficulty` | Entier | Niveau de 1 (très facile) à 5 (très difficile) |
| `diagnostic_tag` | Texte | Compétence évaluée (ex : "addition", "lecture_de_fraction") |

Le champ `diagnostic_tag` est particulièrement important : il permet à l'IA d'identifier les **compétences précises** dans lesquelles l'élève a échoué.

---

### Table `quiz_results` — Les résultats d'examen

Enregistre le résultat complet de chaque élève à chaque passage d'examen.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique |
| `user_id` | Entier | L'élève concerné |
| `class_id` | Entier | La classe de l'élève |
| `subject_id` | Entier | La matière évaluée |
| `session_id` | Entier | La session d'examen durant laquelle ce résultat a été produit |
| `student_name` | Texte | Nom de l'élève (copié au moment de l'examen) |
| `score_correct` | Entier | Nombre de bonnes réponses |
| `score_total` | Entier | Nombre total de questions répondues |
| `history` | JSON | Détail question par question (texte, réponse de l'élève, bonne réponse) |
| `wrong_answers` | JSON | Liste des compétences échouées (utilisée pour le rapport IA) |
| `ai_report` | Texte | Le rapport pédagogique généré par l'IA |
| `created_at` | Date/Heure | Date et heure de fin d'examen |

---

### Table `quiz_sessions` — Les sessions d'examen

Une session est créée chaque fois qu'un enseignant "ouvre" un examen pour une classe.

| Champ | Type | Description |
|---|---|---|
| `id` | Entier | Identifiant unique |
| `class_id` | Entier | La classe pour laquelle la session est ouverte |
| `subject_id` | Entier | La matière évaluée dans cette session |
| `created_by_id` | Entier | L'enseignant qui a ouvert la session |
| `code` | Texte | Le code à 4 chiffres que les élèves doivent saisir |
| `is_active` | Booléen | `true` = session en cours, `false` = session fermée |
| `opened_at` | Date/Heure | Moment d'ouverture |
| `closed_at` | Date/Heure | Moment de fermeture (vide si encore ouverte) |

---

### Tables de liaison `teacher_class` et `teacher_subject`

Ces deux tables gèrent les associations **plusieurs à plusieurs** :

- **`teacher_class`** : Un enseignant peut être affecté à plusieurs fصول, et une fصل peut avoir plusieurs enseignants.
- **`teacher_subject`** : Un enseignant peut enseigner plusieurs matières, et une matière peut être enseignée par plusieurs enseignants.

---

## 8. Diagramme des relations entre les acteurs

```
                        ┌──────────────────────────────────────────────────┐
                        │               ADMINISTRATEUR                     │
                        │                                                  │
                        │  • Gère les comptes (créer / activer / supprimer)│
                        │  • Crée les fصول et les matières                │
                        │  • Affecte les enseignants aux fصول/matières    │
                        │  • Gère la banque centrale de questions          │
                        └──────────────────────┬───────────────────────────┘
                                               │ configure
                               ┌───────────────┼───────────────┐
                               ▼               ▼               ▼
                          ┌─────────┐    ┌─────────┐    ┌──────────────┐
                          │ Fصول   │    │ Matières│    │  Questions   │
                          │(Classes)│    │(Subjects│    │  (Banque)    │
                          └────┬────┘    └────┬────┘    └──────┬───────┘
                               │              │                │
                               └──────┬───────┘                │
                                      │ assignée à              │ appartient à
                                      ▼                         │
                        ┌─────────────────────────┐            │
                        │       ENSEIGNANT         │◄───────────┘
                        │                         │
                        │  • Voit ses fصول       │
                        │  • Ouvre/ferme sessions │
                        │  • Génère code d'accès  │
                        │  • Consulte résultats   │
                        │  • Autorise reprise      │
                        └───────────┬─────────────┘
                                    │ ouvre une session (code 4 chiffres)
                                    ▼
                        ┌─────────────────────────┐
                        │    SESSION D'EXAMEN      │
                        │                         │
                        │  Code : ex. "4782"       │
                        │  Durée : décidée par     │
                        │  l'enseignant            │
                        └───────────┬─────────────┘
                                    │ accès avec le code
                                    ▼
                        ┌─────────────────────────┐
                        │         ÉLÈVE            │
                        │                         │
                        │  • Saisit le code       │
                        │  • Répond aux questions  │
                        │    (algorithme adaptatif)│
                        │  • Reçoit confirmation  │
                        └───────────┬─────────────┘
                                    │ génère
                                    ▼
                        ┌─────────────────────────┐
                        │    RÉSULTAT + RAPPORT    │
                        │                         │
                        │  Score, historique,      │
                        │  rapport IA en arabe     │
                        │  → consultable par       │
                        │    l'enseignant          │
                        └─────────────────────────┘
```

---

## 9. Sécurité de l'application

Plusieurs mécanismes de sécurité sont intégrés à l'application :

### Protection contre les attaques par force brute
- **Connexion :** Le nombre de tentatives de connexion est limité par adresse IP (par exemple : 10 tentatives par minute). Au-delà, l'accès est temporairement bloqué.
- **Code d'examen :** Si un élève tente de deviner le code à 4 chiffres, chaque mauvaise tentative introduit un délai artificiel de 1,5 seconde. Cela rend impossible le "cassage" du code par essais répétés.

### Protection des mots de passe
Les mots de passe ne sont **jamais stockés** dans la base de données. Ils sont transformés via l'algorithme **bcrypt** (hachage cryptographique) avant d'être enregistrés. Même si la base de données était compromise, les mots de passe resteraient illisibles.

### Système de rôles (RBAC)
Chaque route du serveur vérifie le rôle de l'utilisateur avant d'exécuter une action. Un élève ne peut pas accéder aux données administratives, un enseignant ne peut pas modifier les comptes, etc.

### Jetons JWT à durée limitée
Le "badge d'accès" remis à chaque utilisateur lors de sa connexion expire automatiquement. L'utilisateur devra se reconnecter après expiration.

---

## 10. Fonctionnement pas à pas d'une session d'examen

Voici le déroulement complet d'une session d'examen, du point de vue de chaque acteur :

```
ÉTAPE 1 — Préparation (Administrateur)
  └─► Crée les comptes élèves et enseignants
  └─► Crée la classe "4ème A"
  └─► Crée la matière "Mathématiques"
  └─► Affecte l'enseignant à la classe et à la matière
  └─► Importe les questions dans la banque

ÉTAPE 2 — Ouverture de la session (Enseignant)
  └─► Se connecte à la plateforme
  └─► Sélectionne la classe "4ème A"
  └─► Choisit la matière "Mathématiques"
  └─► Clique sur "Ouvrir l'examen"
  └─► Un code à 4 chiffres est généré (ex : "4782")
  └─► L'enseignant affiche ce code sur le tableau

ÉTAPE 3 — Accès à l'examen (Élève)
  └─► Se connecte à la plateforme avec son compte
  └─► Voit le message "Examen ouvert pour votre classe"
  └─► Saisit le code "4782"
  └─► L'examen commence (30 questions, 40 minutes)

ÉTAPE 4 — Déroulement de l'examen (Algorithme adaptatif)
  └─► Question 1 : niveau 3 (moyen)
       ├─► Bonne réponse → Question 2 : niveau 4 (difficile)
       │    └─► Bonne réponse → Question 3 : niveau 5 (très difficile)
       └─► Mauvaise réponse → Question 2 : niveau 2 (facile)
  └─► Après N questions sur un sujet → changement de sujet
  └─► Après 30 questions ou 40 minutes → examen terminé

ÉTAPE 5 — Génération du rapport (Serveur + IA)
  └─► Le serveur calcule le score
  └─► Envoie les données de performance au service Groq/Llama
  └─► L'IA génère un rapport pédagogique en arabe
  └─► Le rapport est enregistré dans la base de données

ÉTAPE 6 — Consultation des résultats (Enseignant)
  └─► Retourne sur son tableau de bord
  └─► Voit la liste de tous les élèves de la classe
  └─► Peut consulter le rapport individuel de chaque élève
  └─► Peut autoriser un élève à repasser l'examen si nécessaire

ÉTAPE 7 — Fermeture de la session (Enseignant)
  └─► Clique sur "Fermer l'examen"
  └─► Le code devient invalide
  └─► Aucun nouvel élève ne peut rejoindre cette session
```

---

## Résumé technique pour le rapport

| Élément | Détail |
|---|---|
| **Nom de l'application** | AdaptiveMapper — Plateforme d'Évaluation Adaptive |
| **Type** | Application web (SPA — Single Page Application) |
| **Langue de l'interface** | Arabe (RTL — de droite à gauche) |
| **Langage backend** | Python 3 |
| **Framework backend** | FastAPI |
| **Base de données** | SQLite (fichier local `math_app.db`) |
| **ORM** | SQLAlchemy |
| **Authentification** | JWT (JSON Web Tokens) + bcrypt |
| **Intelligence artificielle** | Groq API — Modèle Llama 3.1 8B Instant |
| **Frontend** | HTML5 + JavaScript (Vanilla) |
| **CSS** | Tailwind CSS v3 + daisyUI v4 |
| **Graphiques** | Chart.js |
| **Boîtes de dialogue** | SweetAlert2 |
| **Nombre de tables DB** | 7 tables (users, classes, subjects, questions, quiz\_results, quiz\_sessions + 2 tables de liaison) |
| **Rôles utilisateurs** | 3 (admin, teacher, student) |
| **Algorithme adaptatif** | Niveaux 1–5, changement dynamique de difficulté et de sujet |
| **Déploiement** | Serveur local ou cloud (compatible Linux) |

---

*Document généré le 26 avril 2026 — Projet AdaptiveMapper*
