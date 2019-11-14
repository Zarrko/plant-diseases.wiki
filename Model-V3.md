# What's New? 

* **Incorporate More Data into the master dataset.** 
The main focus for this iteration was addition of more plants, native to Kenya, to the master dataset. The crops included: Spinach, Kales, Cabbages, and beans. 
* **Removal of Crops Not Native to Kenya.**
I did away with most crops not native to Kenya such as Squash, and Soybeans. 
* **Significant Improvements in the model.** 
After a few epochs, the model does not under-fit as compared to previous models. I also switched to resnet50 from resnet34. 

# Challenges

* **The GCP Environment preemption frequency.**
GCP Now Preempts more frequently than before, and therefore I have had to train the model a number of times hoping the environment doesn't preempt. 
* **No Inherent Benefit from Adding Crops Native to Kenya.**
The model performs extremely poorly on diseases affecting crops native to Kenya. Largely because some crop diseases apply across the spectrum. For example: Both Beans, Spinach, and Kale are affected by Anthracnose plant disease. I am thinking of grouping all Veges that are affected by say Anthracnose into one class as opposed to having multiple classes i.e Kale Anthracnose, Beans Anthracnose, and Spinach Anthracnose. 

# Next Steps
* **Reaching out to Experts**.
I am thinking of reaching out to a Deep Learning Expert to gain some more insights on current model and things to look out for. 
* **Decisions on Target Crops**.
I am beginning to think we should target one crop for start i.e Maize, and shift more attention to Engineering aspects. (I.e Building a Mobile App). 
* **Train a New Model**.
I am planning to train a new model which combines common diseases to one category. For Example: Anthracnose Class should encompass all crops affected by Anthracnose. 


Refer to [model-v3 branch](https://github.com/Zarrko/plant-diseases/blob/feat/model-v3/models/Plant_Diseases_Detection.ipynb) for an overview of train results. 