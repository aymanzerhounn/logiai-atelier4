# ADR 004 : conteneurisation et accès à LogiAI

## Décision 1 : copier le modèle dans l'image ou le monter en volume ?

- **Choix :** conserver `models/model.joblib` et `models/model_info.json` versionnés pour garantir qu'un clone propre peut construire l'image, puis monter `./models:/app/models` dans Compose.
- **Ce que l'autre option ferait perdre :** copier uniquement le modèle dans l'image figerait le modèle au moment du build; un réentraînement local ne serait pas utilisé avant une nouvelle construction. Le volume rend le modèle entraîné sur l'hôte immédiatement visible par l'API.
- Les données d'entraînement `data/livraisons.csv` sont également fournies et montées dans `/app/data`.

## Décision 2 : quels ports publier ?

- **Choix :** publier le client web sur `8080:80` et l'API sur `8001:8000`.
- **Ce que l'autre option ferait perdre :** ne publier que 8080 forcerait l'accès à l'API à passer par Nginx, réduisant l'exposition et faisant de Nginx le seul point d'entrée. Nous publions aussi 8001 pour l'inspection pédagogique de `/health` et `/docs`; cela signifie qu'un client peut contourner Nginx. La clé API continue de protéger les routes `/v1`, mais cette configuration n'est pas le profil réseau recommandé pour la production.

## Routage navigateur

La page utilise `/api/v1/predict`, un chemin relatif à son origine. Nginx sert la page et transmet `/api/` au service Compose `api:8000`. Le slash final de `proxy_pass` retire le préfixe `/api/` avant de transférer la requête à FastAPI. Le navigateur n'a donc besoin ni de connaître le DNS privé Docker ni de faire une requête CORS inter-origines.
