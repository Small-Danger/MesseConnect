# Déploiement MesseConnect sur Railway

Deux services Railway recommandés : **API (Laravel)** + **Frontend (React)** + **PostgreSQL**.

## 1. Base PostgreSQL

1. Créer un projet Railway.
2. Ajouter un plugin **PostgreSQL**.
3. Copier `DATABASE_URL` (ou les variables `PG*`).

## 2. Service API (`backend/`)

**Root directory du service :** `backend`

### Variables d'environnement

| Variable | Exemple |
|----------|---------|
| `APP_KEY` | `php artisan key:generate --show` |
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_URL` | `https://votre-api.up.railway.app` |
| `DB_CONNECTION` | `pgsql` |
| `DATABASE_URL` | *(référence PostgreSQL Railway)* |
| `FRONTEND_URL` | `https://votre-frontend.up.railway.app` |
| `CORS_ALLOWED_ORIGINS` | `https://votre-frontend.up.railway.app` |
| `SANCTUM_STATEFUL_DOMAINS` | `votre-frontend.up.railway.app` |
| `SESSION_DRIVER` | `database` |
| `CACHE_STORE` | `database` |
| `QUEUE_CONNECTION` | `database` |
| `RUN_SEED` | `true` *(uniquement au 1er déploiement, puis `false`)* |

### Premier déploiement

1. Déployer avec `RUN_SEED=true` pour peupler diocèses, paroisses, comptes démo.
2. Remettre `RUN_SEED=false` pour les déploiements suivants.

Comptes démo (mot de passe `password`) :

| Rôle | Email |
|------|-------|
| Admin | `admin@messeconnect.test` |
| Paroisse | `secretaire@paroisse-saint-pierre.test` |
| Fidèle | `fidele@messeconnect.test` |

### Healthcheck

Railway utilise `GET /up` (défini dans `railway.toml`).

## 3. Service Frontend (`frontend/`)

**Root directory du service :** `frontend`

| Variable | Valeur |
|----------|--------|
| `VITE_API_URL` | `https://votre-api.up.railway.app/api` |
| `VITE_USE_MOCK` | `false` |

Rebuild obligatoire après changement de `VITE_*` (variables injectées au build).

## 4. Données de démo enrichies

Le seeder `BurkinaFasoParoissesSeeder` crée :

- **6 diocèses** (Ouaga, Bobo, Koudougou, Ouahigouya, Dédougou, Fada)
- **13 paroisses** validées avec messes, offrandes et publications (via `ParoisseDemoSeeder`)

Relancer en local :

```bash
cd backend
php artisan migrate:fresh --seed
```

## 5. Mises à jour progressives

1. Déployer l’API (`RUN_SEED=false`).
2. Rebuild le frontend si l’URL API change.
3. Tester avec les comptes démo puis itérer fonctionnalité par fonctionnalité.
