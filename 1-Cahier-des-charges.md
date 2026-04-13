---
title: Cahier des charges - Lane Detection
---

***Version en cours de développement - non définitif***

Membres :

- Hugo Dupoux
- Alex Houttuin

## Objectifs

###  Principaux

1. Algorithme qui segmente les lignes de la route (continues et traitillées) et détecte la région active (la voie entre deux lignes avec la plus grande surface)
2. Algorithme qui va détecter si les lignes de la région active sont à l'intérieur de la bounding box au coins bas de l'image, sinon il faudrait indiquer se diriger (droite ou gauche)
    Exemple: d'orienter à gauche, les lignes vont plus vers la gauche et sortent du bounding box. Indiquer la direction opposée (tourner à droite) pour compenser.
3. Algorithme qui va découper l'image en deux et dire à l'utilisateur d'aller un peu à droite, ou à gauche, pour que les deux sous-régions actives sont égales en surface.

### Secondaires

1. Détecter si la voiture roule sur la mauvaise voie (A gauche d'une ligne continue alors qu'il y a une voie à droite de cette ligne).

### Nice to have

1. Entrainer un modèle deep learning (CNN, etc.) et comparer avec notre algorithme naïf.
2. L'algorithme prend de l'avance et prédit les directions à prendre pour se préparer (bounding boxes plus proche du centre de l'image? Spline?)

## Maquettes

<img src="img/maquette_1.png" style="zoom:60%;" />

<img src="img/maquette_2.png" style="zoom:60%;" />

## Exemple d'images

<img src="img/232.png" style="zoom:60%;" />

<img src="img/264.png" style="zoom:60%;" />

<img src="img/195.png" style="zoom:60%;" />

## Dataset

https://www.kaggle.com/datasets/thomasfermi/lane-detection-for-carla-driving-simulator

