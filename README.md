# Détection de logos avec YOLOv5 sur mobile

Détection du logo Starbucks dans des images : entraînement d'un modèle YOLOv5, puis conversion en TensorFlow Lite pour une application Android.

## Méthode

1. **Préparation des images** : égalisation d'histogramme et filtre de mode.
2. **Entraînement** à partir de `yolov5s6` : 150 époques avec 12 couches gelées, puis 100 époques d'ajustement fin.
3. **Conversion** en TensorFlow Lite (FP16, 23,6 Mo).
4. **Intégration** dans une application Android.

## Résultats

| Jeu | Images | Précision | Rappel | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|---|
| Validation | 71 | 0,986 | 1,000 | 0,995 | 0,847 |
| Test | 7 | 0,992 | 1,000 | 0,995 | 0,828 |

Le jeu de test est très petit et ne contient qu'une seule classe de logo : ces scores restent à confirmer sur plus d'images.

## Contenu

- `modèle.ipynb` : préparation, entraînement, évaluation et conversion (Google Colab)
- `Rapport v_final.pdf`, `Résumé.pdf` et `Presentation.pptx` : documents du projet
- [Code source de l'application Android](https://drive.google.com/drive/folders/1zm-sZ4p71ZoClDflOqsmlNCXqKvqVpS3?usp=share_link) (Google Drive)

## Crédits

[YOLOv5](https://github.com/ultralytics/yolov5), par Ultralytics.
