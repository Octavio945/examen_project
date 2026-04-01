# Mon Projet d'Examen - Laravel

Ce projet est réalisé dans le cadre de mon examen. Ce document centralise toutes les commandes, étapes et configurations nécessaires pour développer, tester et présenter l'application.

## 📋 Prérequis

Avant de commencer, voici les outils nécessaires :
- [PHP](https://www.php.net/) (vérifier avec `php -v`)
- [Composer](https://getcomposer.org/) (`composer -V`)
- [Node.js & npm](https://nodejs.org/en/) (`node -v` et `npm -v`)
- Un serveur de base de données (MySQL, PostgreSQL, ou utiliser la base par défaut SQLite)

## 🚀 Installation & Démarrage rapide

Les commandes à exécuter si le projet est cloné depuis zéro :

1. **Installer les dépendances PHP :**
   ```bash
   composer install
   ```

2. **Configurer l'environnement :**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

3. **Configurer la base de données :**
   - Ouvrir le fichier `.env`
   - Configurer la connexion (par défaut Laravel utilise souvent `SQLite`, sinon configurer `DB_CONNECTION=mysql` et les identifiants).

4. **Préparer la base de données :**
   ```bash
   php artisan migrate
   php artisan migrate --seed  # Pour ajouter les données de test (optionnel)
   ```

5. **Installer et compiler les assets Front-end (Vite) :**
   ```bash
   npm install
   npm run dev  # Lancer Vite pour le rechargement à chaud (laisser tourner en fond)
   ```

6. **Lancer le serveur local Laravel :**
   ```bash
   php artisan serve
   ```
   L'application sera accessible sur `http://localhost:8000`.

---

## 🛠️ Tricherie Légale : Mes Commandes Artisan Utiles

Voici un aide-mémoire des commandes que je vais utiliser pendant l'examen :

### Création rapide (Génération)
- **`php artisan make:model NomDuModele -m`** : Crée un modèle et son fichier de migration.
- **`php artisan make:model NomDuModele -a`** : Le code de triche ultime. Crée modèle, migration, factory, seeder, controller, et policy d'un coup !
- **`php artisan make:controller NomController --resource`** : Crée un contrôleur avec toutes les méthodes CRUD prêtes (index, create, store, show, edit, update, destroy).
- **`php artisan make:request StoreNomRequest`** : Crée une classe pour valider les formulaires proprement.
- **`php artisan make:seeder NomSeeder`** : Crée un fichier pour insérer des fausses données.

### Base de données & Migrations
- **`php artisan migrate:fresh`** : /!\ DANGER /!\ Supprime toutes les tables et relance les migrations de zéro.
- **`php artisan migrate:fresh --seed`** : Pareil, mais remet les fausses données après (très utile en développement).
- **`php artisan db:seed`** : Lance les seeders sans toucher aux tables.

### Débug & Cache
- **`php artisan route:list`** : Affiche toutes les routes existantes de l'application (très pratique pour retrouver une URL).
- **`php artisan optimize:clear`** : La commande magique quand ça bug. Elle vide tous les caches (routes, vues, config).

---

## ✅ Ma Check-list (To-Do List) de l'Examen

*(Je cocherai ces cases au fur et à mesure que j'avance : mets un 'x' entre les crochets `[x]`)*

- [ ] 1. Analyse du sujet et conception de la BDD (MCD/MLD)
- [ ] 2. Configuration initiale (`.env`, base de données)
- [x] 3. Mise en place de ce README.md
- [ ] 4. Création des Modèles et des Migrations
- [ ] 5. Installation du système d'authentification (ex: `composer require laravel/breeze --dev` puis `php artisan breeze:install`)
- [ ] 6. Création des Routes (dans `routes/web.php`)
- [ ] 7. Création des Contrôleurs (Logique métier)
- [ ] 8. Intégration du Front-end (Vues Blade, CSS/Tailwind)
- [ ] 9. Mise en place des Validations (Form Requests)
- [ ] 10. Tests de l'application (Vérifications des parcours utilisateurs)

---

## 📝 Notes pour le Jury

- **Identifiants de test (Admin) :** `admin@exemple.com` / `password` *(à modifier une fois l'auth créée)*
- **Identifiants de test (User) :** `user@exemple.com` / `password`
- *(Ajouter ici toute autre remarque pertinente pour l'évaluateur)*
