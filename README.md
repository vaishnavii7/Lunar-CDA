# Lunar Crater Detection Algorithm

*Master's Thesis Project, in collaboration with ISRO*

Crater detection is considered a crucial task in planetary bodies as it sets an essential baseline for developing an understanding of those bodies, their geology, history and their evolution over time. Various studies till date have provided many novel approaches to achieve this goal. In this work, I demonstrate the feasibility of using deep learning for crater detection with the help of Digital Elevation Maps (DEMs). A DEM is a representation of elevation data used to show terrain or overlaying objects, commonly of a planet, moon or asteroid. Craters appear in DEMs as depressions with elevated rims, but not every depression is a crater — rilles, volcanic pits and undulating topography can all resemble one, which is what makes automation difficult.


## Data

The digital elevation maps used here are from the TMC-2 instrument onboard Chandrayaan-2. Terrain Mapping Camera-2 (TMC-2) is a follow-on of the TMC onboard Chandrayaan-1. It operates in the visible panchromatic band (0.4 μm – 0.85 μm) and is used for topographic mapping of the lunar surface at high spatial resolution (5 m/pixel horizontal ground sampling, 20 km swath). To the best of my knowledge, this was the first study to develop a crater detection algorithm using TMC-2 data then(2023).

## Approach

I began by building the training data myself. Using TMC-2 DEMs and the lunar crater database provided by Robbins (2019), I generated ground-truth binary masks in QGIS, producing 200 input-target pairs of 256×256 pixels. 

- **Baseline on TMC-2 (200 images):** I trained an Improvised U-NET model (Jia et al., 2020) — a deep convolutional architecture with residual blocks and dense skip connections designed to better capture crater features, using binary cross-entropy loss with a sigmoid output layer. After training, the model achieved an accuracy of 93.8% on the validation set. The predictions were somewhat blurry and were not post-processed, but the model already detected many craters, including several that were visibly present in the DEMs yet absent from the ground-truth masks. Since the reference database only catalogues craters above a certain size, many of these detections are likely real craters rather than false positives.

- **Transfer learning across instruments:** These results were promising, especially for a model trained on only 200 images, and they raised a natural question: if the training data were increased, how much further could the results improve? Creating more annotated data by hand was too time-consuming within the project's constraints, so I tested this hypothesis differently. Silburt et al. (2018) have made their entire dataset publicly available — 30,000 image-mask pairs from merged LRO and Kaguya DEMs. I trained the same architecture on this data, where it achieved 97.7% validation accuracy and reproduced the ground-truth masks almost exactly, in some cases detecting craters beyond them as well.

- **Distribution shift:** Applying this model directly to TMC-2 data (as test set) did not give satisfactory results. One likely reason is the substantial difference in spatial resolution between the two datasets. The LRO+Kaguya data has a resolution of 59 m/pixel, whereas TMC-2 is much finer at 5 m/pixel, so craters of the same physical size appear at very different scales in the two. To address this, I fine-tuned the model on the TMC-2 dataset of 200 images. After fine-tuning, the model reached an accuracy of about 93.82% on the validation set. Although this number is similar to what training on TMC-2 data alone had achieved, the predictions after fine-tuning are visibly clearer, brighter and better defined, particularly in the crater boundaries. No post-processing was applied to either set of results, allowing a direct comparison. 

*It should be noted that pixel-wise accuracy might not be the best metric here, since the craters occupy a small fraction of each image. The fine-tuned model is my best model, and the comparison on a larger unseen region below gives a better sense of its usefulness.*

## Results 

**Before fine-tuning (on LRO data)** — input, ground truth, prediction:

![Model trained on LRO data, example 1](./results/image-6.png)
![Model trained on LRO data, example 2](./results/image-7.png)
![Model trained on LRO data, example 3](./results/image-8.png)

**After fine-tuning on TMC-2 data** — results on training data:

![Fine-tuned model, training example 1](./results/image.png)
![Fine-tuned model, training example 2](./results/image-1.png)
![Fine-tuned model, training example 3](./results/image-2.png)

**Training curves:**

![Accuracy](./results/image-3.png)
![Loss](./results/image-4.png)

**Results on unseen TMC-2 test region:**

![Fine-tuned model, unseen test region](./results/image-5.png)


## Analysis

- **Overfitting with longer training.** Across all approaches, increasing the number of training epochs led to overfitting and degraded visual results.

- **Scale and the receptive field.** Irrespective of the dataset, the model struggles to predict craters beyond a certain size — those too big or too small relative to the 256×256 input patch. In low resolution LRO data (59 m/pixel), the larger craters in an input patch may span several kilometres. In high resolution TMC-2 data (5 m/pixel), even visually large craters should not exceed roughly 20 km within a patch. A plausible explanation lies in the receptive field, i.e., the craters that fit completely within a patch are local features of that patch, so their shapes can be learned effectively, while those too large to fit are never seen as coherent structures. Observed in a much larger patch, these craters do become local features — but processing such large patches at once is computationally infeasible at the moment, and so they must be divided into smaller chunks for prediction.

- **Detections beyond the ground truth.** The fine-tuned model appears to detect craters smaller than about 20 km quite effectively, though I should note this inference is based on observation, resolution considerations and the literature (Silburt et al., 2018; Jia et al., 2020) rather than a statistical analysis. An additional observation carried through all experiments is that the model consistently detects more craters than the ground truth contains. Given the reference database excludes smaller craters, this points toward extending the approach to detect small secondary craters missed by existing catalogues.

Overall, this work shows that a crater-detection model trained on one orbital instrument can be adapted to another at a markedly different spatial resolution by fine-tuning on only a few hundred labelled images, and can be extended further with appropriate post-processing.

## Repository Contents

- `data_preparation.ipynb` — reading TMC-2 GeoTIFF elevation data and extracting 256×256 patches.
- `training_and_finetuning.ipynb` — Improvised U-Net implementation, training on LRO+Kaguya data, fine-tuning on TMC-2 patches, and evaluation.
- `CNN_UNET.ipynb` — early baseline U-Net experiments.
- `results/` — visual comparisons and training curves shown above.

*The notebooks were developed in Google Colab and reference Drive paths; datasets are not included in this repository. TMC-2 data is publicly available via ISRO's PRADAN portal, and the LRO+Kaguya dataset via Zenodo (Silburt et al., 2018).*

## References

- Silburt, A., Ali-Dib, M., Zhu, C., et al. (2018). Lunar Crater Identification via Deep Learning. *Icarus*. https://doi.org/10.1016/j.icarus.2018.06.022
- Jia, Y., Wan, G., Liu, L., Wu, Y., & Zhang, C. (2020). Automated Detection of Lunar Craters Using Deep Learning. *IEEE ITAIC*.
- Robbins, S. J. (2019). A New Global Database of Lunar Impact Craters >1–2 km. *JGR Planets*, 124(4), 871–892.
- Lin, X., et al. (2022). Lunar Crater Detection on Digital Elevation Model: A Complete Workflow Using Deep Learning and Its Application. *Remote Sensing*, 14(3).
