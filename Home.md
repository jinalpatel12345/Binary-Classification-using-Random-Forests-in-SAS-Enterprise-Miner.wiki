Welcome to the Binary-Classification-using-Random-Forests-in-SAS-Enterprise-Miner wiki!

File used: SAMPSIO.DMAGECR

**Diagram: **

![image](https://user-images.githubusercontent.com/50104405/162593529-0186895e-27c5-4502-867f-4628cb8413d1.png)


Input Variables: 
![image](https://user-images.githubusercontent.com/50104405/162593464-9b2c5a44-7ea2-4f0c-aa52-16db94f24e58.png)

Target variable is good_bad

**HP Forest (for Random Forest)**

![image](https://user-images.githubusercontent.com/50104405/162593557-2b23fcbf-9a2c-4c4e-8f86-958846de488c.png)

**Take away:**

* The misclassification rate plots begin to flatten after more than 20 trees are added to the forest. That is, once the forest contains 20 trees, adding more trees does not have a significant effect on the misclassification rate of the model. Using this information to specify a reasonable value for the Maximum Number of Trees property.

![image](https://user-images.githubusercontent.com/50104405/162593649-e6be8f5a-cdbf-47f5-9698-bf4e7c6f5ba7.png)

* Update the maximum number of trees to 20.

![image](https://user-images.githubusercontent.com/50104405/162593773-711b45dd-d985-47fe-9e1e-8ddb6189f7ba.png)

* Data partition node for splitting of data in training, validating and testing.
![image](https://user-images.githubusercontent.com/50104405/162594131-1cf2974d-e758-465f-b5ce-58c6bd509eed.png)

![image](https://user-images.githubusercontent.com/50104405/162594207-125c4256-f5f4-410b-866f-aacebfdc2c91.png)

* Misclassification rate on selected Trees

* Fit Statistics table displays statistics for the training, validation, and test data sets.

* Leaf plot displays the total number of leaves in the forest plotted against the number of trees in the forest.

* Variable importance is a table with information about each variable's worth to the model

* Leaf Statistics is a histogram that displays the distribution for the number of leaves in each tree.

* Statistics history on each iteration

* The score rankings overlay plot displays both train and validate statistics on the same axis

* Output of the model

