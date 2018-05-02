1. **Intro**
    * Inspired by recent studies in cognitive development, we design a curriculum for visual object classification
         * The intuition is that **by starting with big objects first, the model will be forced to rely on learning on-object features (as opposed to contextual features), which might be better for generalizing to novel categories with only a few examples.**  _Explain why on-object features are better (e.g. okapi example)_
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
    * Why COCO? (Full segmentations)
    * Why 32 x 32 ? (CIFAR-10)
    * Choosing appropriate size-bins
4. **The effects on convergence time**
5. **The effects on generalization**
6. **The effects on low-shot generalization**
    * Why the 'low-shot' setup (as in FAIR paper)? (Ans: Captures a common real-world scenario)
    * Why kNN