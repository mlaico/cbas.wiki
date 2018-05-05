# 1. **Intro**
* Inspired by recent studies in cognitive development, we design a curriculum for visual object classification
     * Main hypothesis: **by starting with big objects first i.e. images where the object takes up the majority of the pixels, the model will be forced to rely on learning object-based features (as opposed to context-based features).  We posit that object-based features are better for generalizing to novel categories with only a few examples because object appearance varies less than all likely background appearances.** 
         * _Because of this, we might expect to see a decrease in test error on the full dataset, yet an increase when it comes to test error on novel categories with low training data_
* We create a new dataset to better study the effects (if any) of our curriculum on convergence and generalization
    * Along the way we also study the general effects of curriculum learning by carefully crafting our experiments (e.g. choosing appropriate baselines, loss functions, etc.) according to principles learned in CS189

# 2. **Related work**
* Cognitive development
* Curriculum learning
* Few-shot learning

# 3. **Creating a dataset/benchmark**
* Why COCO? (Full segmentations for computing size ratios)
    * Accurate measures of object size relative to image
    * Ability to scale toy experiments to 'real-world' size

🌄 _**IMAGES:**  Show COCO image(s) w/ segmentations_

<img src="https://github.com/mlaico/cbas/blob/master/paper/graphics/coco1.png" width=400>

* Why 32 x 32 ? (CIFAR-10)
    * Rapid experimentation
    * Comparability to CIFAR

* Baselines (LeNet, AlexNet, ResNet)
    * CBAS is a harder task (~25% acc comparaed to ~75% on CIFAR) **[TABLE 1]**
    * More classes (cite "What makes imagenet good for..."), less iconic images

🌄 _**IMAGES:**   Show/contrast CBAS images w/ CIFAR_

* Choosing appropriate size-bins (maximize total examples while enforcing an even distribution means adapting sizebin intervals

:bar_chart:  _**TABLE:** CBAS is a harder task_

| Model                | Params (M) | CBAS-34 Top-1 |CBAS-34 Top-5| CIFAR-10 Top-1 | CIFAR-10 Top-5|
|  :-------------------| :--------: |:-------: |:-----: | :------: |:------: |
|  LeNet               |     0.06   |   26.14  |  59.54  | 69.60  | 97.49  |
|  Dilated 3 layer     |     0.07   |   36.16  |  70.48  | 82.92  | 99.18  |
|  AlexNet             |     2.47   |   30.31  |  63.77  | 77.22  | 98.47  |


# 4. **Curriculum based approaches**
* Curriculum learning can be generalized as an attempt to provide structure to the challenge of classifying data in a training set such that the order in which samples appear during training follows some logical sequence from easy to difficult. This training procedure was derived from applying modern pedagogical strategies (where problems are assigned in an increasingly difficult manner) to the field of machine learning, where performance improvements such as faster loss convergence and convergence towards superior local minima have already been observed. (#TODO: change wording of last sentence.)

One of the most critical design choices for implementing this training strategy is how this difficulty metric is determined and can either be highly specific to the data that you are working with or can be defined to apply to a broad array of classification problems. We approached this learning strategy from both angles, defining a curriculum based upon the ratio of an objects size relative to the contextual field surrounding it (specific to image classification) and by defining difficulty in real time based upon the individual loss contributions of each image from the previous epoch (which can be broadly applied to different classification problems). Once a curriculum has been defined, how it is applied to sampling the dataset during training can then be determined. To this end we experimented with defining discrete difficulty buckets (either based upon object size ratio or loss contribution) and by a more continuous method of sampling from the training dataset via a normal distribution where we scaled difficulty based upon an image's difficulty deviation from the sample mean. (#TODO: change wording of last sentence.)
* Big-to-small curriculum (inspired by cogdev work)
    * With this curriculum strategy we first needed to attain a dataset which had object positions within an image pre-classified. (#TODO: Talk about dataset / object position classification.) We then calculated the ratio of the pixels comprising the object within the image and the remaining (context) pixels surrounding it. Intuitively, an object with a smaller ratio would be harder to identify as it comprises a much smaller portion of the image and would therefore be harder to match to the filters within our neural network. Once this ratio has been determined we experimented with defining discrete object to context ratio buckets and iterating through them in various manners during the training process. At first we felt that moving from large to small ratios seemed to make the most sense as having more information to classify an object might indicate that the object is easier to classify.
    
* object pixels vs context pixels
* Baselines:
    * Model-chosen
        * Hard-example mining (loss)
        * Middle-out
    * Small-to-big
    * Random curriculum
    * No curriculum 

:bar_chart: _**TABLE:** Size-bin difficulty_

| Model       |  XXS  |  XS  |  S  |  M  |  L  |
|  :----------| :----: | :----: | :----: | :----: | :----: |
|  LeNet      |  20.31 |  23.35 |  23.90 |  25.83 | 20.13  |
|  3layerConv |   -    |    -   |    -   |    -   |    -   |

       
🌄 _**IMAGES:** Show CBAS images in sequential grouping according to size-ratio_

<img src=https://github.com/mlaico/cbas/blob/master/paper/graphics/cbasSizeBins.png width=800>

🌄 _**IMAGES:** Show CBAS images in sequential grouping according to hard-mining difficulty_

# 5. **Convergence and generalization**
* Bengio et al. showed that curriculum learning can speed convergence and improve generalization.  Here we seek to replicate those findings on the CBAS-34 task.


:bar_chart: _**TABLE:** show generalization (refer to the big table)_

:chart_with_downwards_trend: _**FIGURE:** show convergence by plotting train and test errors vs iterations, as in [Rethinking Generalization](https://github.com/mlaico/cbas/wiki/Rethinking-generalization)_

# 6. **Low-shot generalization**
* Here we test our hypothesis that a big-to-small curriculum may improve visual few-shot learning
* Why the 'low-shot' setup? 
    * Captures a common real-world scenario [Low-shot paper](https://github.com/mlaico/cbas/wiki/Low-shot-learning-paper) mentions this
* Why kNN?
    * Matching networks (link?) are state-of-the-art and are based on NN


:bar_chart: _**TABLE:** Refer to big table to show generalization for low 'n'_

:chart_with_downwards_trend: _**FIGURE:** Representation learning comparison plot similar to fig 4 in the [Low-shot paper](https://github.com/mlaico/cbas/wiki/Low-shot-learning-paper)_

:bar_chart: _**TABLE:** The Big Table_

| Curriculum   |	Model    | Convergence time | Top-1 accuracy  | n=1  | 2  | 5  | 10  | 20 |
| :------------|  :-----------|:---------------: | :--------------: |:---: |:--:| :-:| :--: |:--:|
| None         |  3conv     |      20 epochs     |       36.16      |  -   | -  | -  |  -   | -  |
| None         |  AlexNet   |   105 epochs       |       30.31      |  -   | -  | -  |  -   | -  |
| Random       |  3conv      |         -        |         -        |  -   | -  | -  |  -   | -  |
| Random       |  AlexNet     |         -        |         -        |  -   | -  | -  |  -   | -  |
| Random       |  ResNet      |         -        |         -        |  -   | -  | -  |  -   | -  |
| Hard-example |  3conv       |         -        |         -        |  -   | -  | -  |  -   | -  |
| Hard-example |  AlexNet     |         -        |         -        |  -   | -  | -  |  -   | -  |
| Start big    |  3conv       |         -        |         -        |  -   | -  | -  |  -   | -  |
| Start big    |  AlexNet     |         -        |         -        |  -   | -  | -  |  -   | -  |
| Start small  |  3conv       |         -        |         -        |  -   | -  | -  |  -   | -  | 
| Start small  |  AlexNet     |         -        |         -        |  -   | -  | -  |  -   | -  |
| Middle-out   |  LeNet       |         -        |         -        |  -   | -  | -  |  -   | -  | 
| Middle-out   |  AlexNet     |         -        |         -        |  -   | -  | -  |  -   | -  |