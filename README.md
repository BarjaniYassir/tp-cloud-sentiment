# API d'analyse de sentiment

**Module :** Big data et architecture d'externalisation
**Formation :** Master 1 IA & Data Computing – INSA Hauts-de-France
**Année universitaire :** 2026–2027

## 1. Présentation du projet

Ce projet consiste à mettre en production une API d'analyse de sentiment de critiques de films en français.

L'API reçoit un avis et retourne :
- Le sentiment prédit : positif ou négatif.
- Un score de confiance.
- La version du modèle utilisée.

L'objectif est de rendre l'application déployable, d'automatiser sa livraison, de l'exécuter sur Kubernetes et de superviser son fonctionnement.

L'application et les modèles pré-entraînés sont fournis. Le travail porte sur leur mise en production et non sur l'entraînement d'un nouveau modèle.

## 2. Architecture technique

| Composant | Rôle |
|---|---|
| FastAPI | Exposition de l'API |
| Docker | Conteneurisation |
| Docker Compose | Exécution locale de l'API et PostgreSQL |
| PostgreSQL | Stockage de l'historique |
| GitHub Actions | Intégration et livraison continues |
| GHCR | Stockage des images Docker |
| Kubernetes | Orchestration des conteneurs |
| Alloy | Collecte des métriques |
| Grafana Cloud | Supervision et visualisation |

Le déploiement Kubernetes réalisé pour le projet utilise le cluster intégré à Docker Desktop.

## 3. Structure du dépôt

```
tp-cloud-sentiment/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── db.py
│   ├── model.py
│   ├── metrics.py
│   └── static/
├── models/
│   ├── sentiment-v1.joblib
│   └── sentiment-v2.joblib
├── tests/
├── training/
├── k8s/
│   ├── api.yaml
│   ├── configmap.yaml
│   └── postgres.yaml
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── requirements-dev.txt
├── .dockerignore
├── .gitignore
└── README.md
```

## 4. Prérequis

- Python 3.12.
- Docker Desktop et Docker Compose.
- Git.
- kubectl.
- Helm.
- Un compte GitHub.
- Un compte Grafana Cloud.

## 5. Installation locale

Cloner le dépôt :

```bash
git clone https://github.com/BarjaniYassir/tp-cloud-sentiment.git
cd tp-cloud-sentiment
```

Créer et activer l'environnement virtuel sous Windows :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Installer les dépendances :

```bash
python -m pip install -r requirements-dev.txt
```

Démarrer l'API :

```bash
uvicorn app.main:app --reload
```

Adresses disponibles :

| Fonction | Adresse |
|---|---|
| Interface web | http://localhost:8000 |
| Documentation | http://localhost:8000/docs |
| Santé | http://localhost:8000/health |
| Métriques | http://localhost:8000/metrics |

## 6. Conteneurisation Docker

Le Dockerfile utilise une construction multi-stage afin de séparer l'installation des dépendances de l'image finale.

L'image :
- Utilise Python 3.12.
- Fonctionne avec un utilisateur non privilégié.
- Contient l'application et les modèles nécessaires.
- Utilise `.dockerignore` pour exclure les fichiers inutiles.

La taille mesurée de l'image est d'environ **670 MB**, inférieure à la limite de 800 MB demandée.

Construire l'image :

```bash
docker build -t tp-cloud-sentiment:latest .
```

Vérifier la taille :

```bash
docker image inspect tp-cloud-sentiment:latest --format '{{.Size}}'
```

Vérifier l'utilisateur :

```bash
docker image inspect tp-cloud-sentiment:latest --format '{{.Config.User}}'
```

## 7. Exécution avec Docker Compose

Docker Compose démarre l'API et PostgreSQL.

Démarrer les services :

```bash
docker compose up -d --build
```

Vérifier leur état :

```bash
docker compose ps
```

Consulter les logs :

```bash
docker compose logs -f
```

L'API est accessible sur le port 8001 :

| Fonction | Adresse |
|---|---|
| Interface web | http://localhost:8001 |
| Documentation | http://localhost:8001/docs |
| Santé | http://localhost:8001/health |
| Métriques | http://localhost:8001/metrics |

### Tester une prédiction

```powershell
$body = '{"text":"Ce film est excellent, j''ai adoré cette histoire !"}'

Invoke-RestMethod `
    -Uri "http://localhost:8001/predict" `
    -Method Post `
    -ContentType "application/json" `
    -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

Consulter l'historique :

```powershell
Invoke-RestMethod -Uri "http://localhost:8001/history"
```

Arrêter les services :

```bash
docker compose down
```

Le volume PostgreSQL est conservé après cette commande.

## 8. Intégration et livraison continues (CI/CD)

Le workflow GitHub Actions est défini dans :

`.github/workflows/ci-cd.yml`

Il se déclenche lors :
- D'un push sur `main`.
- D'une pull request vers `main`.

Les étapes du workflow sont :

1. Installation des dépendances.
2. Vérification du code avec Ruff.
3. Vérification du formatage.
4. Exécution des tests avec Pytest.
5. Construction de l'image Docker.
6. Publication de l'image sur GitHub Container Registry après un push sur `main`.

Image publiée :

`ghcr.io/barjaniyassir/tp-cloud-sentiment`

Les images possèdent des tags correspondant au commit et à la version.

La branche `main` est protégée et les pull requests doivent satisfaire les vérifications configurées.

Dépôt GitHub :

https://github.com/BarjaniYassir/tp-cloud-sentiment

### Vérifications locales

```bash
python -m ruff check .
python -m ruff format --check .
python -m pytest -v
```

## 9. Déploiement Kubernetes

Le déploiement utilise Kubernetes intégré à Docker Desktop.

Les manifestes sont disponibles dans le dossier `k8s/`.

| Ressource | Fonction |
|---|---|
| Deployment API | Exécute deux réplicas de l'API |
| Service API | Expose l'API dans le cluster |
| ConfigMap | Stocke les paramètres non sensibles |
| Secret | Stocke les identifiants PostgreSQL |
| Deployment PostgreSQL | Exécute la base de données |
| Service PostgreSQL | Permet à l'API de joindre la base |
| PersistentVolumeClaim | Assure la persistance des données |

### Préparation

Le cluster Kubernetes doit être démarré et le contexte actif doit être `docker-desktop`.

Avant le déploiement, le Secret `sentiment-secret` doit exister dans le namespace `default`. Il contient les clés `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` et `DATABASE_URL`.

Les valeurs sensibles sont conservées dans Kubernetes et ne sont pas publiées dans le dépôt Git.

### Appliquer les manifestes

```bash
kubectl apply -f ./k8s/postgres.yaml
kubectl apply -f ./k8s/configmap.yaml
kubectl apply -f ./k8s/api.yaml
```

### Vérifier les ressources

```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get pvc
```

Vérifier les déploiements :

```bash
kubectl rollout status deployment/postgres
kubectl rollout status deployment/sentiment-api
```

### Accéder à l'API

```bash
kubectl port-forward service/sentiment-api 8002:80
```

L'API est accessible sur http://localhost:8002.

Tester une prédiction :

```powershell
$body = '{"text":"Ce film est excellent, j''ai adoré cette histoire !"}'

Invoke-RestMethod `
    -Uri "http://localhost:8002/predict" `
    -Method Post `
    -ContentType "application/json" `
    -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

### Vérifications de santé

Les sondes Kubernetes utilisent :
- `/health` pour vérifier l'application et la connexion à la base de données.
- `/health/live` pour vérifier que le processus de l'application fonctionne.

## 10. Supervision avec Grafana Cloud

Grafana Cloud est utilisé pour superviser l'API et le cluster Kubernetes.

Alloy est déployé dans le cluster pour collecter les métriques et les transmettre à Grafana Cloud.

### Métriques applicatives

| Métrique | Description |
|---|---|
| `http_requests_total` | Nombre de requêtes HTTP par route et statut |
| `http_request_duration_seconds` | Durée de traitement des requêtes |
| `predictions_total` | Nombre de prédictions par sentiment et version du modèle |
| `prediction_confidence` | Distribution des scores de confiance |
| `model_info` | Informations sur le modèle chargé |

Les annotations du Deployment permettent la découverte des métriques exposées par l'API sur `/metrics`.

### Métriques Kubernetes

La supervision permet également de suivre :
- Le nombre de pods actifs.
- La consommation CPU.
- La mémoire utilisée.
- Les redémarrages des conteneurs.
- L'état des déploiements.

Les métriques applicatives et Kubernetes ont été vérifiées dans Grafana Cloud.

Les identifiants Grafana sont conservés dans des Secrets Kubernetes et ne sont pas ajoutés au dépôt Git.

## 11. Configuration de l'application

| Variable | Valeur par défaut | Description |
|---|---|---|
| `MODEL_VERSION` | `v1` | Version du modèle utilisé |
| `MODELS_DIR` | `models` | Répertoire des modèles |
| `DATABASE_URL` | SQLite local | Adresse de la base de données |
| `FAULT_ERROR_RATE` | `0` | Paramètre de simulation d'erreurs |
| `FAULT_LATENCY_MS` | `0` | Paramètre de simulation de latence |

En local, l'application utilise SQLite par défaut. En environnement Kubernetes, elle utilise PostgreSQL.

## 12. Tests et validation

Les tests automatisés sont exécutés avec Pytest :

```bash
python -m pytest -v
```

La qualité et le formatage du code sont vérifiés avec Ruff :

```bash
python -m ruff check .
python -m ruff format --check .
```

La configuration Docker Compose peut être vérifiée avec :

```bash
docker compose config
```

Les manifestes Kubernetes peuvent être validés sans modifier le cluster :

```bash
kubectl apply --dry-run=client -f ./k8s/postgres.yaml
kubectl apply --dry-run=client -f ./k8s/configmap.yaml
kubectl apply --dry-run=client -f ./k8s/api.yaml
```
