# Disease Detection Results

## Model
- EfficientNet-B0, pretrained on ImageNet, fine-tuned on PlantVillage (color)
- 38 classes, 54,305 images, split 70 / 15 / 15 (stratified)
- 5 epochs, AdamW (lr 1e-3), label smoothing 0.1, cosine LR schedule, mixed precision
- Trained on Kaggle GPU (T4), about 155s per epoch

## Scores
| Set | Accuracy | Macro F1 |
|---|---|---|
| Validation | 99.74% | 0.9955 |
| Test | - | 0.9959 |

## Weakest classes (test F1)
| Class | F1 |
|---|---|
| Corn Cercospora / Gray leaf spot | 0.968 |
| Potato healthy | 0.978 |
| Tomato Early blight | 0.980 |
| Corn Northern Leaf Blight | 0.983 |
| Tomato Late blight | 0.988 |

## Most common mistakes (true -> predicted)
- 3x Corn Northern Leaf Blight -> Corn Gray leaf spot
- 2x Tomato Late blight -> Tomato Early blight
- 2x Corn Gray leaf spot -> Corn Northern Leaf Blight
- 2x Tomato Target Spot -> Tomato Early blight
- 1x Tomato Late blight -> Tomato Bacterial spot

## Notes
- Test F1 matches validation F1, so the model is not overfitting.
- Mistakes happen between diseases that look alike (similar streaks or brown spots).
- PlantVillage photos are lab images; field-photo results (PlantDoc) still to be added.

## Real-world test (PlantDoc, cropped field photos)
| Dataset | Accuracy | Macro F1 |
|---|---|---|
| PlantVillage test (lab) | - | 0.9959 |
| PlantDoc (field, 2,922 images, 28 classes) | 22.2% | 0.1667 |

The model trained only on lab images fails on field photos (domain shift).

## Fine-tuning on field photos
Mixed PlantVillage train + PlantDoc train (5x oversampled), 3 epochs, lr 3e-4.

| Model | PlantDoc test acc | PlantDoc macro F1 | PlantVillage val F1 |
|---|---|---|---|
| Lab-only (v1) | 30.6% | 0.31 | 0.9955 |
| Lab + field (v2) | 65.9% | 0.66 | 0.9942 |

Field-photo accuracy more than doubled with no loss on lab images.