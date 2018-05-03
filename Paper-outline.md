1. **Intro**
    * Inspired by recent studies in cognitive development, we design a curriculum for visual object classification
         * Main hypothesis: **by starting with big objects first i.e. images where the object takes up the majority of the pixels, the model will be forced to rely on learning object-based features (as opposed to context-based features).  We posit that object-based features are better for generalizing to novel categories with only a few examples because object appearance varies less than all likely background appearances.** 
             * _Because of this, we might expect to see a decrease in test error on the full dataset, yet an increase when it comes to test error on novel categories with low training data_
    * We create a new dataset to better study the effects (if any) of our curriculum on convergence and generalization
    * Along the way we also study the general effects of curriculum learning by carefully crafting our experiments (e.g. choosing appropriate baselines, loss functions, etc.) according to principles learned in CS189
2. **An object-size-based curriculum**
    * Big-to-small curriculum (inspired by cogdev work)
    * Baselines:
        * Model-chosen
            * Hard-example mining (loss)
            * Middle-out
        * Small-to-big
        * Random curriculum
        * No curriculum
        
3. **Creating a dataset**
    * Why COCO? (Full segmentations for computing size ratios)
        *Ability to scale toy experiments to 'real-world' size
    * Why 32 x 32 ? (CIFAR-10)
        * Comparability to CIFAR
        * Baselines (LeNet, AlexNet, ResNet)
            * CBAS is a harder task (~25% acc comparaed to ~75% on CIFAR)
            * More classes (cite "What makes imagenet good for..."), less iconic images
    * Choosing appropriate size-bins (maximize total examples while enforcing an even distribution means adapting sizebin intervals
4. **The effects on convergence and generalization**
* Bengio et al. showed that curriculum learning can speed convergence and improve generalization.  Here we study the effect of curriculum learning on the CBAS-34 task.
5. **The effects on low-shot generalization**
* To the best of our knowledge, the effects of CL on few-shot learning has not been well-studied.  Here we test our hypothesis that a big-to-small curriculum may improve visual few-shot learning
    * Why the 'low-shot' setup (as in FAIR paper)? (Ans: Captures a common real-world scenario)
    * Why kNN