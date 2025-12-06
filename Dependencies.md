# 📦 Dependencies

_Liste des dépendances utilisées dans le projet Inventory-API_

## 🚀 Backend Core
### **FastAPI**

_Framework web moderne et performant pour créer l’API REST._
_Gère les routes, la validation des données et la documentation interactive (Swagger)._

### **Uvicorn**

_Serveur ASGI utilisé pour exécuter l’application FastAPI._

## 🗄️ Base de Données
### **SQLAlchemy**

_ORM permettant de définir les tables sous forme de classes Python et d’interagir avec PostgreSQL sans écrire du SQL brut._

### **psycopg2-binary**

_Driver PostgreSQL qui permet à SQLAlchemy de communiquer avec la base de données._

## 🔐 Authentification & Sécurité
### **python-dotenv**

_Charge automatiquement les variables définies dans un fichier .env._

_Utilisé pour :_
* connexion BD 
* email SMTP 
* clés secrètes
* configuration Redis.

### **passlib[bcrypt]**

_Bibliothèque de hachage sécurisée._

_Utilisée pour :_

* hacher les codes temporaires

* sécuriser les mots de passe (si ajout futur)

### **python-jose[cryptography]**

_Gère la création et validation des JWT tokens._

 _Utilisé pour :_

* tokens internes

* API protégées

* futures intégrations

## 🍪 Gestion des cookies & sessions
### **itsdangerous**

_Permet de signer des données (cookies, tokens, liens temporaires)._

_Utilisé pour :_

**sécuriser les cookies**

**générer des liens temporaires**

**éviter les falsifications de session**

## 🔴 Sessions Serveur & Cache
### **redis**

_Client Python pour Redis._

_Utilisé pour :_

* stocker les sessions utilisateurs

* gérer l’expiration automatique

* limiter les tentatives de login

* stocker des tokens temporaires

* gérer les codes de validation email

## 📧 Envoi de courriels (OTP / Magic Code)
### **fastapi-mail**

_Gestion simple et sécurisée des envois de courriels via SMTP._

_Utilisé pour :_

* envoyer les codes de connexion

* notifications système

* confirmations de compte

## 🛠️ Gestion des Migrations
### **Alembic**

_Outil de migrations de schéma de base de données._

_Utilisé pour :_

* versionner les tables

* ajouter des colonnes

* gérer les modifications sans perdre de données

## 📊 Import / Export de Données
### **Pandas**

_Utilisé pour :_

* importer des fichiers CSV / Excel

* exporter les données d’inventaire

* analyser des données