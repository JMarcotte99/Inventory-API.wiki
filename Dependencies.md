# 📦 Dependencies

Liste des dépendances utilisées dans le projet Inventory-API

## 🚀 Backend Core
**FastAPI**

Framework web moderne et performant pour créer l’API REST.
Gère les routes, la validation des données et la documentation interactive (Swagger).

**Uvicorn**

Serveur ASGI utilisé pour exécuter l’application FastAPI.

Commande typique :

uvicorn app.main:app --reload

## 🗄️ Base de Données
**SQLAlchemy**

ORM permettant de définir les tables sous forme de classes Python et d’interagir avec PostgreSQL sans écrire du SQL brut.

**psycopg2-binary**

Driver PostgreSQL qui permet à SQLAlchemy de communiquer avec la base de données.

## 🔐 Authentification & Sécurité
**python-dotenv**

Charge automatiquement les variables définies dans un fichier .env.
Utilisé pour : connexion BD, email SMTP, clés secrètes, configuration Redis.

**passlib[bcrypt]**

Bibliothèque de hachage sécurisée.
Utilisée pour :

hacher les codes temporaires

sécuriser les mots de passe (si ajout futur)

**python-jose[cryptography]**

Gère la création et validation des JWT tokens.
Même si tu utilises Redis pour les sessions, c’est utile pour :

tokens internes

API protégées

futures intégrations

## 🍪 Gestion des cookies & sessions
**itsdangerous**

Permet de signer des données (cookies, tokens, liens temporaires).

Utilisé pour :

sécuriser les cookies

générer des liens temporaires

éviter les falsifications de session

## 🔴 Sessions Serveur & Cache
**redis**

Client Python pour Redis.

Utilisé pour :

stocker les sessions utilisateurs

gérer l’expiration automatique

limiter les tentatives de login

stocker des tokens temporaires

gérer les codes de validation email

## 📧 Envoi de courriels (OTP / Magic Code)
**fastapi-mail**

Gestion simple et sécurisée des envois de courriels via SMTP.

Utilisé pour :

envoyer les codes de connexion

notifications système

confirmations de compte

## 🛠️ Gestion des Migrations
**Alembic**

Outil de migrations de schéma de base de données.

Utilisé pour :

versionner les tables

ajouter des colonnes

gérer les modifications sans perdre de données

## 📊 Import / Export de Données
**Pandas**

Utilisé pour :

importer des fichiers CSV / Excel

exporter les données d’inventaire

analyser des données