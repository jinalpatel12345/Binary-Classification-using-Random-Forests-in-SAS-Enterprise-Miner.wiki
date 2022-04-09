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

![image](https://user-images.githubusercontent.com/50104405/162595049-0c01985d-f757-42ae-9340-f8a6633acaa2.png)


* Misclassification rate on selected Trees
![image](https://user-images.githubusercontent.com/50104405/162595061-179570e5-2293-45a7-a9d7-eb2e7f770fdd.png)


* Fit Statistics table displays statistics for the training, validation, and test data sets.
![image](https://user-images.githubusercontent.com/50104405/162595088-55ff1e06-4d25-4704-afea-43fe1d1258f7.png)


* Leaf plot displays the total number of leaves in the forest plotted against the number of trees in the forest.
![image](https://user-images.githubusercontent.com/50104405/162595108-60fed50f-ebcc-43d3-b18b-857d5b8c8631.png)


* Variable importance is a table with information about each variable's worth to the model
![image](https://user-images.githubusercontent.com/50104405/162595134-072a0998-cb7e-4bc7-be0e-64f80dfcbfe9.png)


* Leaf Statistics is a histogram that displays the distribution for the number of leaves in each tree.
![image](https://user-images.githubusercontent.com/50104405/162595145-d9c8a5af-25b7-4792-bc94-dce251ee861d.png)


* Statistics history on each iteration
![image](https://user-images.githubusercontent.com/50104405/162595159-de35c62b-a131-4049-8266-df889f01a4d8.png)

* The score rankings overlay plot displays both train and validate statistics on the same axis
![image](https://user-images.githubusercontent.com/50104405/162595178-07977d90-235c-4075-87a1-33e5966602f9.png)


* Output of the model
![image](https://user-images.githubusercontent.com/50104405/162595193-2f559631-1f6f-4ad9-9413-b05250a13da6.png)

