# 📦 Dependencies

Liste des dépendances utilisées dans le projet Inventory-API### 

## Backend Core
### FastAPI

Framework web moderne et performant pour créer l’API REST.
Gère les routes, la validation des données et la documentation interactive Swagger.

### Uvicorn

Serveur ASGI utilisé pour exécuter l’application FastAPI.
Commandes typiques :

uvicorn app.main:app --reload

## 🗄️ Base de Données
### SQLAlchemy

ORM permettant de définir les tables sous forme de classes Python
et d’interagir avec PostgreSQL sans écrire du SQL brut.

### psycopg2-binary

Driver PostgreSQL qui permet à SQLAlchemy de communiquer avec la base de données.

## 🔐 Authentification & Sécurité
### python-dotenv

Charge automatiquement les variables définies dans un fichier .env.
Utilisé pour : mots de passe, connexion BD, clés JWT, etc.

### passlib[bcrypt]

Bibliothèque de hachage utilisée pour sécuriser les mots de passe.
Aucun mot de passe n’est jamais stocké en clair.

### python-jose[cryptography]

Permet de générer et valider les JWT tokens (authentification utilisateur, sessions, permissions).

## 🛠️ Gestion des Migrations
### Alembic

Outil de migrations pour suivre l’évolution du schéma de la base de données.
Évite les pertes de données lorsqu’on modifie les modèles.

## 📊 Import / Export de Données
### Pandas

Permet de lire, analyser et exporter des fichiers CSV, Excel ou JSON.
Utilisé pour importer ou exporter l’inventaire.