# 🎓 StudentHub

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.13-0175C2?logo=dart&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-IA-8E75B2?logo=googlegemini&logoColor=white)
![Platform](https://img.shields.io/badge/plateforme-Android%20%7C%20iOS-lightgrey)

> **Application mobile Flutter pour la vie étudiante** : logement, covoiturage, réclamations, maintenance et messagerie entre locataires et propriétaires, avec des fonctions d'Intelligence Artificielle.

Un serveur Node local partage les données entre les comptes et se charge de tous les appels à l'IA. Les clés d'API ne sont jamais embarquées dans l'application.

---

## 📑 Sommaire

- [Fonctionnalités](#-fonctionnalités)
- [Intelligence Artificielle et fonctions avancées](#-intelligence-artificielle-et-fonctions-avancées)
- [Architecture](#️-architecture)
- [Installation](#-installation)
- [Données de démonstration](#-données-de-démonstration)
- [Tests](#-tests)
- [Consulter la base SQLite](#-consulter-la-base-sqlite)
- [Limites connues](#️-limites-connues)
- [Documentation complémentaire](#-documentation-complémentaire)

---

## ✨ Fonctionnalités

| Module | Fonctions principales |
|---|---|
| 👤 **Comptes** | Inscription avec code envoyé par e-mail, connexion par e-mail ou téléphone, mot de passe oublié, profil, rôles (locataire, propriétaire, prestataire, administrateur), validation et blocage des comptes |
| 🏠 **Annonces** | Logements, résidences, événements, avis ; filtres, carte, favoris, commentaires, notes, visites, demandes de location, publication programmée |
| 🚗 **Covoiturage** | Offres et demandes de trajets, réservations, carte, alertes, évaluation des conducteurs |
| 📝 **Réclamations** | Création avec photos et brouillon, statuts, historique, échanges traduits, carte, incidents collectifs |
| 🔧 **Maintenance** | Demandes d'intervention, attribution à un prestataire, suivi des statuts |
| 💬 **Messagerie** | Discussion liée à une annonce, envoi de photos, traduction automatique |
| 🤖 **Assistant IA** | Chatbot général et assistant spécialisé pour les réclamations |

---

## 🧠 Intelligence Artificielle et fonctions avancées

### IA

| Fonction | Description | Fichiers |
|---|---|---|
| **Estimation du loyer hors ligne** | Modèle entraîné puis exporté en JSON, exécuté directement sur le téléphone, sans réseau | `lib/services/estimation_prix_service.dart`, `assets/modele_prix.json`, `tool/entrainement_prix/entrainer.mjs` |
| **Détection des photos dupliquées** | Refuse une photo déjà publiée dans une autre annonce | `backend/detection_photos.mjs` |
| **Tri automatique des réclamations** | Propose la catégorie, la priorité et le titre | `lib/services/tri_reclamation_service.dart` |
| **Assistant réclamations (RAG)** | Répond en s'appuyant sur une base de connaissances | `backend/assistant_reclamations.mjs`, `backend/knowledge/` |
| **Analyse de photo de panne** | Pré-remplit la demande de maintenance à partir d'une photo | `lib/services/gemini_service.dart`, route `POST /maintenance/analyze` |
| **Traduction automatique** | Traduit les messages et les échanges sur les réclamations | messagerie, réclamations |

### Règles métier et fonctions avancées

| Fonction | Description | Fichiers |
|---|---|---|
| **Détection de danger** | Gaz, électricité, incendie ou inondation : la priorité « urgente » est imposée par une règle, quel que soit l'avis de l'IA | `lib/core/utils/detecteur_danger.dart` |
| **Incidents collectifs** | Regroupe au moins 2 signalements du même bâtiment en 48 h | `lib/services/incident_service.dart` |
| **Covoiturage intelligent** | Fait correspondre automatiquement les offres et les demandes | `lib/services/covoiturage_alertes.dart` |
| **Visites** | Affiche la météo prévue et les jours fériés | `lib/services/visit_weather_service.dart`, `lib/services/public_holidays_service.dart` |
| **Mode hors ligne** | Files d'envoi et synchronisation au retour du réseau | `lib/services/annonce_file_service.dart`, `lib/services/complaint_service.dart` |
| **Double stockage** | Miroir SQLite (téléphone) ↔ JSON (serveur) | `lib/services/miroir_service.dart`, `backend/miroir.mjs` |
| **Mots de passe sécurisés** | PBKDF2 sur le téléphone, scrypt sur le serveur, contrôle des fuites connues | `lib/services/auth_service.dart`, `lib/services/mot_de_passe_service.dart` |

---

## 🏗️ Architecture

```
┌──────────────────────┐
│  Écran (Widget)      │  lib/screens
└─────────┬────────────┘
          ▼
┌──────────────────────┐
│  Provider            │  lib/providers  (ChangeNotifier)
└─────────┬────────────┘
          ▼
┌──────────────────────┐
│  Service             │  lib/services
└──────┬────────┬──────┘
       ▼        ▼
┌──────────┐  ┌───────────────────────┐      ┌────────────────┐
│  SQLite  │  │  Serveur Node local   │ ───► │ Gemini / OpenAI│
│ (sqflite)│  │  backend/ (JSON)      │      └────────────────┘
└──────────┘  └───────────────────────┘
```

- **Flutter** : `lib/screens` (interface), `lib/providers` (état), `lib/services` (accès aux données), `lib/models` (modèles).
- **Base locale** : SQLite via `sqflite`. Le schéma et les migrations sont dans `lib/services/database_helper.dart`, avec les clés étrangères activées.
- **Serveur** : Node.js sans framework, point d'entrée `backend/welcome_mail_server.mjs`. Les données sont stockées en JSON dans `backend/data/` (ignoré par Git).
- **Sécurité** : l'application ne communique qu'avec le serveur StudentHub. Seul le serveur appelle les API d'IA et détient les clés.

### Structure du projet

```
Mobile_Project_2026/
├── lib/
│   ├── core/utils/          # Utilitaires (détecteur de danger…)
│   ├── models/              # Modèles de données
│   ├── providers/           # Gestion de l'état (Provider)
│   ├── screens/             # Écrans de l'application
│   └── services/            # Accès aux données, IA, synchronisation
├── assets/                  # Images, modèle d'estimation du prix
├── backend/                 # Serveur Node (routes, IA, RAG, miroir)
│   └── knowledge/           # Base de connaissances de l'assistant
├── tool/entrainement_prix/  # Entraînement du modèle de prix
├── test/                    # Tests Flutter
└── android/ ios/ web/ …     # Plateformes Flutter
```

---

## 🚀 Installation

### Prérequis

- [Flutter](https://flutter.dev) avec Dart `^3.13.4`
- [Node.js](https://nodejs.org) 22
- Un émulateur Android ou un téléphone

### 1. Cloner le dépôt

```bash
git clone https://github.com/eyakhadhraoui/Mobile_Project_2026.git
cd Mobile_Project_2026
```

### 2. Lancer le serveur

```bash
cd backend
npm install
copy .env.example .env      # Linux/macOS : cp .env.example .env
npm start
```

Remplis ensuite le fichier `.env`. **Ne le partage jamais** : il est ignoré par Git.

| Variable | Rôle |
|---|---|
| `PORT` | Port du serveur. Mets **6500**, la valeur attendue par l'application (le serveur utilise 3000 par défaut). |
| `GMAIL_SMTP_USER`, `GMAIL_SMTP_APP_PASSWORD`, `GMAIL_SMTP_SENDER_NAME` | Envoi des codes de vérification par e-mail |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Analyse de photo, assistant réclamations, détection de doublons |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | Route `/chat`, utilisée par le chatbot général et le tri des réclamations. Sans clé, ces deux fonctions répondent « non configuré ». |
| `ADMIN_EMAILS` | Adresses des administrateurs, séparées par des virgules |
| `AUTH_SECRET` | Secret de signature des jetons (32 caractères minimum). S'il est absent, il est généré une fois puis conservé dans `data/`. |
| `DATA_DIR` | Dossier des données (par défaut `backend/data`) |

> 💡 Le serveur lit `.env` au démarrage : redémarre-le après chaque modification.

### 3. Lancer l'application

```bash
flutter pub get
flutter run --dart-define=ACCOUNT_API_URL=http://10.0.2.2:6500 --dart-define=ALLOW_INSECURE_MAIL_API=true
```

- `10.0.2.2` désigne l'ordinateur hôte vu depuis l'émulateur Android. Sur un vrai téléphone, utilise l'adresse IP locale de l'ordinateur.
- Sans ces deux options, l'analyse de photo et l'envoi des e-mails ne fonctionnent pas.
- Hors mode debug, l'adresse du serveur doit être en **HTTPS**.

---

## 🧪 Données de démonstration

```bash
cd backend
npm run seed:demo
```

Tous les comptes de démo utilisent le mot de passe **`Demo2026!`** :

| Compte | Rôle |
|---|---|
| `sami.bensalah@studenthub.test` | Propriétaire |
| `leila.trabelsi@studenthub.test` | Propriétaire |
| `karim.jaziri@studenthub.test` | Propriétaire |
| `yasmine.gharbi@studenthub.test` | Locataire |
| `omar.mansouri@studenthub.test` | Locataire (loue un logement : peut créer des demandes de maintenance) |
| `anna.petrova@studenthub.test` | Locataire (écrit en anglais, pour tester la traduction) |
| `mehdi.ayari@studenthub.test` | Prestataire |
| `admin@studenthub.test` | Administrateur, seulement si son adresse figure dans `ADMIN_EMAILS` |

Les crédits des photos de démo sont dans [`backend/CREDITS_PHOTOS.md`](backend/CREDITS_PHOTOS.md).

---

## ✅ Tests

```bash
flutter analyze                  # analyse statique
flutter test                     # tests Flutter
cd backend; npm test             # tests du serveur
node --test tool/entrainement_prix  # tests du modèle de prix
```

> Les tests n'appellent jamais la vraie API Gemini.

---

## 🗄️ Consulter la base SQLite

Sur l'émulateur, la base se trouve dans :

```
/data/data/com.example.studenthub/databases/studenthub.db
```

Pour l'ouvrir pendant que l'application tourne : **Android Studio → View → Tool Windows → App Inspection → Database Inspector**.

---

## ⚠️ Limites connues

- Les routes `/complaints` du serveur ne demandent pas de jeton.
- Tous les comptes voient la liste complète des réclamations, sauf les brouillons des autres.
- « Supprimer mon compte » efface les données du téléphone, mais pas le compte sur le serveur.
- Un changement d'e-mail ou de téléphone dans le profil reste local.
- Les photos des réclamations ne sont pas envoyées au serveur.
- Aucune notification n'est envoyée lors d'un changement de statut de réclamation, même si l'écran de confirmation l'annonce.
- Une demande de maintenance ne peut être attribuée qu'à un prestataire qui s'est déjà connecté sur le même téléphone.

---

## 📚 Documentation complémentaire

[`backend/README.md`](backend/README.md) : routes du serveur, assistant réclamations, analyse de photo, messagerie, détection de doublons et double stockage.

---

## 👩‍💻 Équipe

Projet réalisé dans le cadre du module **Développement Mobile** à ESPRIT (2026).

- **Eya Khadhraoui** — [@eyakhadhraoui](https://github.com/eyakhadhraoui)
