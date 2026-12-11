# MLOps Lab

## Présentation
Projet pratique de mise en œuvre des principes MLOps, incluant la préparation des données, l'entraînement et le monitoring des modèles.

## Installation
Activer l'environnement virtuel :

```bash
.\venv_mlops\Scripts\activate
```

## Structure du projet
- `data/` : données du projet
- `src/` : scripts Python
- `models/` : modèles entraînés
- `reports/` : rapports générés
- `registry/` : statistiques et métadonnées des modèles

## Déploiement
Vérifier les dépendances et les fichiers de configuration avant de lancer les scripts du projet.

## CI/CD Pipeline

This project uses GitHub Actions to automate:
- Continuous Integration (CI)
- Model validation
- Continuous Deployment (CD)

The pipeline follows a GitFlow branching strategy.