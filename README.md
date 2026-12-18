# Logo detection with YOLOv5 on mobile

Detecting the Starbucks logo in images: training a YOLOv5 model, then converting it to TensorFlow Lite for an Android application.

Professional master's thesis in Data Science by Adel Sidi M'Hamed (Faculty of Sciences of Bizerte, University of Carthage, 2021/2022), carried out during an internship at MarkomWeb.

## Method

1. **Data preparation**: 432 images collected and labeled by hand, histogram equalization and mode filter.
2. **Training** from `yolov5s6`: 150 epochs with 12 frozen layers, then 100 epochs of fine-tuning.
3. **Conversion** to TensorFlow Lite (FP16, 23.6 MB).
4. **Integration** into an Android application.

## Results

| Set | Images | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|---|
| Validation | 71 | 0.986 | 1.000 | 0.995 | 0.847 |
| Test | 7 | 0.992 | 1.000 | 0.995 | 0.828 |

The test set is very small and contains only one logo class: these scores still need to be confirmed on more images.

## Contents

- `modèle.ipynb`: preparation, training, evaluation and conversion (Google Colab)
- `Rapport v_final.pdf` (report), `Résumé.pdf` (summary) and `Presentation.pptx`: project documents, in French

## Credits

[YOLOv5](https://github.com/ultralytics/yolov5), by Ultralytics.
