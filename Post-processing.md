# Post processing

## Post processing 2d

### FOR EACH IMAGE IN A FOLD
* Treat all foreground classes as one
* **If suppression of all but the largest region improves the average foreground Dice coefficient and does not reduce the Dice coefficient for any of the classes : **
* YES : Do it and reiterate for individual classes
* NO : Do not apply