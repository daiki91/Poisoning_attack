# TP – Attaque par empoisonnement de données (Data Poisoning Attack)

Ce projet illustre une attaque par empoisonnement sur un modèle de classification d’images (Chat / Chien / Oiseau).

## Objectif
- Comprendre comment des données malveillantes peuvent fausser un modèle IA
- Observer l’impact sur la précision (accuracy)

## Description
Le notebook `poisoning-attack-labels.ipynb` montre :
- Le chargement et le prétraitement d’un dataset d’images
- L’entraînement d’un modèle CNN (EfficientNetB0) pour la classification
- L’évaluation du modèle sans attaque (référence)
- La mise en place d’une attaque par empoisonnement (modification de labels)
- Le réentraînement et l’évaluation du modèle avec données empoisonnées
- La comparaison des performances

## Prérequis
- Python 3.8+
- Voir `requirements.txt` pour les dépendances Python

## Installation
```bash
pip install -r requirements.txt
```

## Utilisation
Ouvrir et exécuter le notebook `poisoning-attack-labels.ipynb` dans Jupyter Notebook ou VS Code.

## Données
Le notebook attend des dossiers d’images pour chaque classe (chat, chien, oiseau). Adapter les chemins si besoin.

## Avertissement
Ce projet est à but pédagogique pour illustrer les risques de sécurité en IA.

## Accès en ligne
Vous pouvez exécuter le notebook directement en ligne via Binder :
[Notebook sur Binder](https://hub.bids.mybinder.org/user/daiki91-poisoning_attack-o2x2050j/doc/tree/poisoning-attack-labels.ipynb)
