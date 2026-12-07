# Mini-CMS

## Description

Mini-CMS est une petite plateforme de publication réalisée avec Laravel 13 (PHP 8.3+), dans le cadre du projet fil rouge de l'Atelier Framework Côté Serveur (3e année MDW, ISET Sidi Bouzid).

L'application propose un site public (liste et détail d'articles, pages, filtres par catégorie et par tag), un back-office authentifié pour gérer les articles, les catégories et les tags, ainsi qu'une API JSON protégée par des jetons Sanctum. Le projet est couvert par des tests Pest.

Auteur : nefzi koussay, groupe 2 MDW32.

## Fonctionnalités

- Site public : accueil, à propos, liste paginée des articles, détail d'un article, archives par année, articles d'une catégorie et d'un tag.
- Authentification manuelle : inscription, connexion, déconnexion, limitation aux comptes connectés pour écrire.
- Rôles : un compte `admin` gère les catégories et les tags ; les autres comptes sont des auteurs.
- Back-office : CRUD des catégories et des tags (réservé aux administrateurs).
- CRUD des articles avec catégorie et tags, bascule de publication.
- Autorisations par `PostPolicy` : un auteur ne modifie et ne supprime que ses propres articles ; un administrateur peut tout gérer.
- Messages de validation en français, pages 404 et 503 dans le layout du site.
- API JSON en lecture publique et en écriture protégée par jeton.
- Tests Pest (fonctionnalités publiques, back-office, autorisations, API lecture et écriture).

## Installation

### Bash

```bash
git clone https://github.com/Knefzi29/mini-cms.git
cd mini-cms
composer install
npm install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
npm run build
composer run dev
```

### PowerShell

```powershell
git clone https://github.com/Knefzi29/mini-cms.git
cd mini-cms
composer install
npm install
copy .env.example .env
php artisan key:generate
New-Item database\database.sqlite -ItemType File
php artisan migrate --seed
npm run build
composer run dev
```

Ouvrir ensuite http://localhost:8000. L'adresse de Vite (port 5173) n'est pas l'adresse de l'application. Pour lancer l'application et Vite ensemble, `composer run dev` suffit ; pour n'exécuter que le serveur, utiliser `php artisan serve`.

## Comptes de test

Le seeder (`php artisan migrate --seed` ou `php artisan db:seed`) crée un compte administrateur et deux comptes auteurs. Tous utilisent le même mot de passe.

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | `test@example.com` | `password` |

Les deux autres comptes sont des auteurs avec des e-mails générés aléatoirement à chaque exécution du seeder : connectez-vous avec `test@example.com` pour accéder au back-office des catégories et des tags.

## API

Toutes les réponses sont en JSON. Les listes paginées exposent une clé `data` accompagnée de `links` et `meta` ; les listes non paginées (catégories et tags) exposent uniquement une clé `data`.

### Endpoints

| Méthode | URI | Accès | Description |
|---|---|---|---|
| GET | `/api/posts` | Public | Liste paginée des articles publiés. Paramètres : `category=<slug>`, `tag=<slug>`, `per_page=<1-50>` (5 par défaut). |
| GET | `/api/posts/{post}` | Public | Détail d'un article. |
| GET | `/api/categories` | Public | Liste des catégories avec `posts_count` (nombre d'articles publiés). Sans pagination. |
| GET | `/api/categories/{category}` | Public | Détail d'une catégorie avec `posts_count`. |
| GET | `/api/tags` | Public | Liste des tags avec `posts_count` (nombre d'articles publiés). Sans pagination. |
| GET | `/api/tags/{tag}` | Public | Détail d'un tag avec `posts_count`. |
| POST | `/api/login` | Public | Échange `email` et `password` contre un jeton. |
| POST | `/api/logout` | Jeton | Révoque le jeton courant. Réponse `204`. |
| GET | `/api/user` | Jeton | Renvoie le compte associé au jeton. |
| POST | `/api/posts` | Jeton | Crée un article pour le compte du jeton. |
| PUT/PATCH | `/api/posts/{post}` | Jeton | Met à jour un article (auteur ou administrateur). |
| DELETE | `/api/posts/{post}` | Jeton | Supprime un article (auteur ou administrateur). |

Exemple de réponse de `GET /api/tags` :

```json
{
  "data": [
    { "id": 1, "name": "laravel", "slug": "laravel", "posts_count": 3 }
  ]
}
```

Exemple de réponse de `GET /api/posts?tag=laravel` (paginée, `data`, `links`, `meta`) :

```json
{
  "data": [
    {
      "id": 1,
      "title": "Mon article",
      "slug": "mon-article",
      "excerpt": "Un extrait.",
      "published_at": "2026-01-01T10:00:00+00:00",
      "author": "Test User",
      "category": { "id": 1, "name": "Laravel", "slug": "laravel" },
      "url": "http://localhost:8000/posts/mon-article"
    }
  ],
  "links": { "first": "...", "last": "...", "prev": null, "next": null },
  "meta": { "current_page": 1, "last_page": 1, "per_page": 5, "total": 1 }
}
```

### Authentification par jeton

L'API utilise les jetons personnels de Laravel Sanctum. Le flux est le suivant :

1. `POST /api/login` avec `email` et `password` renvoie `201` et un jeton :

   ```json
   { "token": "1|...", "token_type": "Bearer" }
   ```

2. Le jeton s'envoie dans l'en-tête `Authorization: Bearer <jeton>` sur chaque requête protégée.
3. `POST /api/logout` révoque le jeton courant et renvoie `204` sans corps.

Les en-têtes `Accept: application/json` et `Authorization: Bearer <jeton>` sont nécessaires pour obtenir des réponses JSON et l'authentification.

### Codes d'erreur

| Code | Cas |
|---|---|
| `401` | Requête protégée sans jeton valide (`Unauthenticated.`). |
| `403` | Action interdite par `PostPolicy` (modifier ou supprimer l'article d'un autre auteur). |
| `404` | Ressource inconnue (article, catégorie ou tag), répondue en JSON. |
| `422` | Validation échouée (messages en français), y compris un slug de catégorie ou de tag inexistant dans les filtres. |
| `201` | Ressource créée (connexion, création d'article). |
| `204` | Succès sans contenu (déconnexion, suppression). |

### Exemple curl.exe

Connexion, puis récupération d'un jeton :

```powershell
curl.exe -X POST -H "Accept: application/json" -H "Content-Type: application/json" -d "{\"email\":\"test@example.com\",\"password\":\"password\"}" http://localhost:8000/api/login
```

Déconnexion avec le jeton obtenu (remplacez `VOTRE_JETON`) :

```powershell
curl.exe -X POST -H "Accept: application/json" -H "Authorization: Bearer VOTRE_JETON" http://localhost:8000/api/logout
```

La commande de déconnexion n'affiche rien : la réponse `204` n'a pas de corps.

## Captures d'écran

![Page d'accueil de Mini-CMS](screenshots/s01-accueil.png)

![Liste des articles avec leur catégorie, leur auteur et leurs tags](screenshots/s07-liste-relations.png)

![Page d'un article avec ses tags et les articles de la même catégorie](screenshots/s07-detail-tags.png)

![Page 404 du site pour une adresse inconnue](screenshots/s10-404.png)

![Page 403 réservée aux administrateurs pour un compte auteur](screenshots/s12-admin-interdit.png)

![Postman : réponse JSON de GET /api/posts?per_page=2, avec data, links et meta](screenshots/s13-postman-liste.png)

![Postman : réponse 422 de GET /api/posts?per_page=500](screenshots/s13-postman-422.png)

![Postman : POST /api/posts avec un jeton Bearer, réponse 201 Created](screenshots/s14-postman-201.png)

![Postman : PUT sur l'article d'un autre auteur, réponse 403](screenshots/s14-postman-403.png)

## Choix d'architecture

### Pourquoi les écritures de l'API passent par PostPolicy

Le site web et l'API partagent les mêmes règles d'autorisation : seul l'auteur d'un article (ou un administrateur) peut le modifier ou le supprimer. En réutilisant `PostPolicy` dans les Form Requests et les contrôleurs de l'API, on évite de dupliquer la logique métier et on garantit un comportement identique entre les deux interfaces. L'autorisation est vérifiée avant la validation, ce qui renvoie `403` plutôt que `422` lorsqu'un utilisateur tente de modifier l'article d'un autre.

### Pourquoi preventLazyLoading est activé

`Model::preventLazyLoading(! app()->isProduction())` est activé dans `AppServiceProvider` hors production. Il transforme les chargements de relations paresseux en erreurs, ce qui oblige à utiliser `with()` et évite le problème N+1. Les pages de liste chargent ainsi explicitement l'auteur, la catégorie et les tags, et l'API expose `posts_count` via `withCount`/`loadCount` plutôt que par des requêtes implicites.

### Pourquoi l'API utilise des jetons et non la session

Le site web repose sur une session et des cookies, adaptés à un navigateur. L'API est destinée à des clients externes (Postman, applications mobiles ou SPA) qui ne partagent pas la session du site. Les jetons Sanctum s'envoient dans l'en-tête `Authorization: Bearer`, sont indépendants du navigateur, peuvent être révoqués un par un (`POST /api/logout`) et se prêtent aux tests automatisés. Cela sépare clairement l'authentification web (session) de l'authentification API (jeton).
