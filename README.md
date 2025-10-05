#  API de Gestion des Utilisateurs

Bienvenue sur le projet **API de Gestion des Utilisateurs** !  
Cette application Spring Boot permet de gérer des utilisateurs avec authentification sécurisée et interface de test Swagger.

---

##  Fonctionnalités

- **Créer un utilisateur** : nom, email, mot de passe (crypté BCrypt), rôle.
- **Consulter la liste des utilisateurs** *(authentification requise)*.
- **Mettre à jour un utilisateur** *(authentification requise)*.
- **Supprimer un utilisateur** *(authentification requise)*.
- **Authentification** : connexion via email et mot de passe.

---

##  Prérequis

- **IDE recommandé** : IntelliJ IDEA  
- **Outils de test** : Swagger UI ou Postman  
- **Environnement** : JDK 21, Maven  
- **Base de données** : PostgreSQL (nom par défaut : `usermanagment`)

> **Astuce** : Vous pouvez choisir un autre nom de base, il suffit d’adapter le fichier `application.properties` ou `application.yml`.

---

## ⚡ Installation & Lancement

1. **Cloner le projet** et ouvrir dans IntelliJ IDEA.
2. **Laisser l’IDE configurer les dépendances** automatiquement.
3. **Créer la base PostgreSQL** via pgAdmin ou en ligne de commande :
   ```bash
   createdb usermanagment
   ```
4. **Configurer la connexion** dans `application.properties` si besoin.
5. **Compiler et lancer** l’application via la classe principale (`@SpringBootApplication`) ou le bouton "Run" de l’IDE.

---
##  Tester l’API avec Swagger

- Accéder à l’interface Swagger :
  - [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
  - [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

###  Étapes de test

1. **Créer un utilisateur ADMIN** via `POST /api/auth/register` :
   ```json
   {
     "username": "username",
     "email": "email@gmail.com",
     "password": "password",
     "role": "ADMIN"
   }
   ```
   > Vous recevrez l’utilisateur créé en réponse (code 200 OK).

2. **S’authentifier** via `POST /api/auth/login` avec les mêmes identifiants.  
   Récupérez le token généré.

3. **Autoriser Swagger** :
   - Cliquez sur le cadenas "Authorize"
   - Collez le token (ex : `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`)
   - Cliquez sur "Close"

4. **Tester les autres endpoints** (exemple : mise à jour d’un utilisateur via `PUT`) :
   ```json
   {
     "username": "user100",
     "email": "email@gmail.com",
     "password": "password",
     "role": "ADMIN"
   }
   ```
   > Supprimez l’id si présent, renseignez les champs obligatoires, puis cliquez sur "Execute".

---

## Remarques importantes

- **L’authentification est obligatoire** pour toutes les requêtes sauf `POST /api/auth/register`.
- **Gardez votre token actif** pour tester les autres opérations.
- **En cas de problème**, vérifiez la configuration de la base de données et les logs de l’application.

---

## 📬 Contact

Pour toute question ou suggestion, n’hésitez pas à ouvrir une issue ou à me contacter. +237 691966716

---