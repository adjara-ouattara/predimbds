# PrediMBDS

API de prédiction (FastAPI) qui classe les fleurs d'iris avec une régression logistique.
Projet fil rouge du cours DevOps, Master 2 MBDS, ESATIC (chapitre 2).

## Installation

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
```

## Entraîner, vérifier, tester

```bash
python train.py          # crée model/model.joblib
ruff check .             # analyse statique
python -m pytest -q      # tests automatisés
```

## Lancer l'API

```bash
uvicorn app.main:app --reload
```

Documentation interactive : http://localhost:8000/docs

| Point d'accès   | Rôle                         |
|-----------------|------------------------------|
| `GET /health`   | Contrôle de santé            |
| `POST /predict` | Prédiction de la classe      |
| `GET /version`  | Version de l'application     |
| `GET /metrics/` | Métriques Prometheus         |

## Règles de contribution

- Stratégie **GitHub Flow** : `main` toujours déployable, branches courtes (`feat/...`, `fix/...`).
- La branche `main` est protégée : fusion uniquement par *pull request* approuvée.
- Messages de commit au format **Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`...).
- Versionnement sémantique **MAJEUR.MINEUR.CORRECTIF**.
- Crochets locaux : `pip install pre-commit && pre-commit install`.
