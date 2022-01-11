# Post processing

## Post processing 2d

Un post processing pour l'ensemble des folds

Un post processing différent pour chaque Fold. 
**keeps only the largest connected region for each class in an image**

* remove all but the largest components for the merged object consisting of all the class together
* in a second step also remove all but the largest connected component for each class
* evaluate new dice score.
* if a single class got worse as a result cancel post processing for this image