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

| Model                | Params (M) | CBAS-34| CIFAR-10 |
|  :-------------------| :--------: |:-----: | :------: |
|  LeNet               |     0.06   |  22.04 |   -      |
|  Dilated 3 layer     |     0.07   |  25.33 |    |
|  AlexNet             |     2.47   |  25.66 |    77.22 |


# 4. **A curriculum based on object size**
* Big-to-small curriculum (inspired by cogdev work)
* object pixels vs context pixels
* Baselines:
    * Model-chosen
        * Hard-example mining (loss)
        * Middle-out
    * Small-to-big
    * Random curriculum
    * No curriculum 

:bar_chart: _**TABLE:** Size-bin difficulty_

| Model       |  Bin1  |  Bin2  |  Bin3  |  Bin4  |  Bin5  |
|  :----------| :----: | :----: | :----: | :----: | :----: |
|  LeNet      |  20.31 |  23.35 |  23.90 |  25.83 | 20.13  |
|  AlexNet    |   -    |    -   |    -   |    -   |    -   |
|  ResNet     |   -    |    -   |    -   |    -   |    -   |
       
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

| Curriculum   |	Model        | Convergence time | 	Top-1 accuracy  | LS classifier  | n=1  | 2  | 5  | 	10  | 20 |
| :------------|  :-----------|:---------------: | :--------------: | :------------: |:---: |:--:| :-:| :--: |:--:|
| None         |  LeNet       |   4 epochs       |       22.04      | kNN            |  -   | -  | -  |  -   | -  |
| None         |  AlexNet     |   8 epochs       |       25.66      | kNN            |  -   | -  | -  |  -   | -  |
| None         |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Random       |  LeNet       |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Random       |  AlexNet     |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Random       |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Hard-example |  LeNet       |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Hard-example |  AlexNet     |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Hard-example |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Start big    |  LeNet       |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Start big    |  AlexNet     |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Start big    |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Start small  |  LeNet       |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  | 
| Start small  |  AlexNet     |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Start small  |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Middle-out   |  LeNet       |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  | 
| Middle-out   |  AlexNet     |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
| Middle-out   |  ResNet      |         -        |         -        | kNN            |  -   | -  | -  |  -   | -  |
