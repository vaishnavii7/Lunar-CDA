# Lunar Crater Detection Algorithm
Master's Thesis Project

Crater Detection is considered to be a crucial task in planetary bodies as it sets an essential baseline for developing an understanding of those bodies, their geology, history and their evolution over the period of time. Various studies till date have provided many novel approaches into achieving the goal of crater detection. In this work, I demonstrated the feasibility of using Convolutional Neural Networks (CNN) for crater detection with the help of the Digital Elevation Maps (DEM). A DEM is a 3D computer graphics representation of the elevation data to show terrain or overlaying objects, commonly of a planet, moon, or asteroid.

The digital elevation maps used here are from TMC-2 instrument onboard Chandrayaan-2. Terrain Mapping Camera-2 (TMC-2) onboard Chandrayaan-2 Orbiter-craft, is a follow-on of the TMC onboard Chandrayaan-1. It operates in visible panchromatic band (0.4 μm – 0.85 μm) and is used for topographic mapping of lunar surface with high spatial resolution (5m/pixel - horizontal ground sampling distance and 20km - swath). The data will be used to address the evolution of lunar surface through systematic morphometric mapping of various landforms and chronological studies. 

I proposed three approaches in this work for achieving the goal of crater detection. The first approach deals with hand-labelling of the input data and then training the deep learning model based on U-NET on that data. The second approach also involves data creation but instead of hand labelling lunar crater database provided by (Robbins,2019) is used to generate ground truth binary masks and then training the model for it. The third approach includes training model - Improvised U-NET/U-NET++ on LRO + Kaguya DEM data and then after fine-tuning it for TMC-2 DEMs. Out of all the three approaches, third one provides much more promising results compared to the other two. The best model (after fine-tuning) provides an accuracy of about 93.82% and increases the detection rate of craters compared to their original-ground truth data. Though, it should be noted that pixel-wise accuracy might not be the best metric to use here. Following are the results from the third approach: 

Before fine-tuning (on LRO data): 
(input, ground truth, prediction)

![alt text](./results/image-6.png)
![alt text](./results/image-7.png)
![alt text](./results/image-8.png)

After fine-tuning (on TMC-2 data):
Results on training data: 

![alt text](./results/image.png)
![alt text](./results/image-1.png)
![alt text](./results/image-2.png)

Accuracy and loss plots:

![alt text](./results/image-3.png)
![alt text](./results/image-4.png)

Results on unseen test data: 

![alt text](./results/image-5.png)

The model could not predict the craters more than a certain size, i.e., the ones that are too big or the one that are too small (taking into account our field-size of 256x256). In case of LRO data, the resolution is low (59m/pixel) and so it is understandable that the bigger craters in the input might span over many kilometers but in case of TMC-2, it has very high resolution (5m/pixel) and so even the craters which seems big should not be more than about around 20 kms. One of the reasons for not predicting them could be that, regardless of the resolution, the craters which are present in a small patch are the local features for that patch and so the ones which are present fully into that receptive field (any receptive field into consideration), their features would be learnt properly rather than the ones which are not there completely. When we observe these bigger craters in a much bigger patch then they become local features with respect to that patch, but it is not possible to pass an entire bigger patch altogether in a model considering the model computational cost. So, we’ll need to break them into smaller chunks for predictions.

The model (finetuned one-obtained from third approach) seems to be predicting the craters which are less than 20 kms in an efficient way but there’s not much surety into that statement as of now as it is a topic for statistical analysis and this inference was solely based of the facts taken from – observation, considering resolutions and the inference derived after referring (Silburt et al., 2018) and (Jia et al., 2020).

The research here provides a promising approach for developing a CDA using Deep Learning, which can be further improved and applied in future lunar missions.
