# Forschungsarbeit

# Subsurface Lesion Detection in Soft Tissue Phantoms: A Comparative Study of RANSAC and CNN Using Tactile Sensing

**Selahaddin Inan**, Yueyang Zhang  
MITI Lab, Technical University of Munich (TUM), 2026

**[Read the paper (PDF)](<./Forschungsarbeit (3).pdf>)**

> This paper has not yet been peer-reviewed.

## Abstract

Robotic palpation can measure how tissue responds to touch, but deciding from these measurements whether an abnormality is hidden beneath the surface remains difficult. This work examines whether a one-dimensional convolutional neural network (CNN) detects hidden inclusions better than methods based on random sample consensus (RANSAC), a technique for fitting a model to data that contain outliers.

A robotic arm with a six-axis force/torque sensor palpated the 25 cells of a 5 × 5 grid on a phantom. The phantom contained silicone inclusions of three hardness levels hidden beneath foam layers of 10 or 20 mm, arranged in three different layouts. The CNN analysed the force curve of each palpation, whereas two RANSAC variants (plane and offset-only) used one force value per palpation. The methods were tested on layouts not used for training, with the alarm threshold chosen on training data so that 95 % of the cells without an inclusion were correctly left unflagged (95 % specificity).

The CNN then found 65 % of the cells with an inclusion, clearly more than the plane RANSAC (50 %; difference 15 percentage points, 95 % confidence interval 5.6 to 24.3) but not clearly different from the offset-only RANSAC (70 %). Without any threshold, the CNN ranked cells by their likelihood of containing an inclusion better than both variants on average (average precision 0.932 versus 0.905 and 0.838), but this did not translate into higher detection at a fixed threshold. The CNN improved with more training data, whereas data augmentation did not help.

The results rest on 12 test scans from a single phantom, and most analyses were exploratory. In this setting, the CNN ranked cells better than single-value scores, but a calibrated RANSAC remains a strong baseline.

## Key Results

| Method | Detection rate at 95 % specificity | Average precision |
| --- | --- | --- |
| 1D CNN (full force curve) | 65 % | 0.932 |
| RANSAC, offset-only | 70 % | 0.905 |
| RANSAC, plane | 50 % | 0.838 |

**Keywords:** Robotic palpation, force sensing, convolutional neural network
