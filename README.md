# LogiAI - Atelier 4

API FastAPI de prédiction du risque de retard de livraison, sécurisée par clés API et accompagnée de son client web.

## Fonctionnalités

- authentification par l'en-tête `X-API-Key`
- rôles utilisateur et administrateur
- validation Pydantic des sept variables de livraison
- CORS limité aux origines locales autorisées
- interface web accessible sur le port 5500
- tests d'API, de valeurs limites et de sécurité

## Prérequis

- Python 3.10 ou supérieur
- `pip`

## Installation Windows

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install ruff
copy .env.example .env
python -m logiai.dataset
python -m logiai.train
```

Modifiez ensuite `.env` et définissez deux clés distinctes :

```env
LOGIAI_API_KEY=votre-cle-utilisateur
LOGIAI_ADMIN_KEY=votre-cle-administrateur
```

Le fichier `.env` est ignoré par Git et ne doit jamais être versionné.

## Démarrage

API sur `http://localhost:8000` :

```powershell
python -m uvicorn logiai.api.main:app --reload
```

Interface web sur `http://localhost:5500` :

```powershell
python -m http.server 5500 --directory web
```

Saisissez une clé API dans la page. La clé utilisateur appelle `/v1/predict`; la clé administrateur peut aussi appeler `/v1/model-info`.

## Endpoints

| Méthode | Route | Accès |
|---|---|---|
| GET | `/health` | Public |
| POST | `/v1/predict` | Utilisateur ou administrateur |
| GET | `/v1/model-info` | Administrateur |
| GET | `/docs` | Documentation Swagger publique |

Réponses d'accès principales :

- `401` : clé absente ou invalide
- `403` : clé valide sans le rôle administrateur
- `422` : données de livraison invalides

## Qualité et tests

```powershell
ruff check .
ruff format .
python -m pytest
```

## Sécurité CORS

Le middleware autorise uniquement :

- `http://localhost:5500`
- `http://127.0.0.1:5500`

Il autorise les méthodes `GET`, `POST` et `OPTIONS` ainsi que les en-têtes `Content-Type` et `X-API-Key`. Une clé saisie dans le navigateur reste visible dans le réseau et le code du navigateur; elle convient uniquement à une démonstration, pas à la protection d'un secret réel.

## Atelier 4 : livraison GitHub

L'Atelier 4 a été développé sur la branche `tp-securite`, soumis par pull request, fusionné dans `main`, puis marqué avec le tag `tp4`.

## Dépôt

- GitHub : https://github.com/aymanzerhounn/logiai-atelier4
- Tag Atelier 4 : `tp4`

## Atelier 5 : Docker Compose

Un clone propre inclut les artefacts versionnés `data/livraisons.csv`, `models/model.joblib` et `models/model_info.json`. Créez un `.env` local à partir du modèle avant de démarrer Compose:

```powershell
Copy-Item .env.example .env
# Remplacez les deux valeurs de démonstration par des clés distinctes.
docker compose config
docker compose up -d --build
docker compose ps
```

Ouvrez `http://localhost:8080`, saisissez `LOGIAI_API_KEY` et envoyez une livraison. Nginx relaie `/api/v1/predict` vers FastAPI. L'API est également publiée sur `http://localhost:8001` pour `/health` et `/docs` dans cet environnement pédagogique.

```powershell
docker compose logs --tail=30 api
docker stats logiai-api
docker compose exec api ls /app/models
docker compose stop api
# Vérifiez le message d'erreur du navigateur, puis relancez :
docker compose start api
docker compose down
```

Les clés sont lues depuis `.env` à l'exécution; `.env` est exclu des commits et du contexte de build Docker. Pour les détails de conception, voir [ADR 004](docs/adr/004-docker.md).

La branche de l'Atelier 5 est `atelier5-docker`; le tag demandé par les consignes finales de l'atelier est `tp5`.
