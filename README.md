# MesseConnect

Plateforme de gestion des intentions de messe — frontend React/Vite et API Laravel.

## Structure

- `frontend/` — application web (fidèle, paroisse, admin)
- `backend/` — API Laravel

## Démarrage rapide

Voir les fichiers `.env.example` dans `frontend/` et `backend/`.

```bash
cd backend && composer install && cp .env.example .env && php artisan key:generate && php artisan migrate --seed
cd ../frontend && npm ci && cp .env.example .env && npm run dev
```

## Déploiement Railway

Guide complet : [DEPLOY.md](DEPLOY.md)

## Données de démo

Après `php artisan db:seed` : 6 diocèses, 13 paroisses validées, messes et intentions de démo. Mot de passe des comptes test : `password`.
