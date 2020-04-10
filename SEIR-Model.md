Dr. Felix T. Cabrera provided the following predictions during a [presentation by the Physician Advisory Group on May 3, 2020](https://github.com/aubreymoore/Guam-Corona-Virus-Data/wiki/Physician-Advisory-Group-Presentation-2020-04-03). (Thanks to Dr. Cabrera and the Physicians Advisory Group for making their presentation slides publicly available.) 

<p align="center">
<img src="https://github.com/aubreymoore/Guam-Corona-Virus-Data/raw/master/images/cabrera-predictions.png">
</p>

These predictions for the Guam COVID-19 outbreak are based on results from the Goh SEIR model. 
An online interactive interface for this model, the [Epidemic Calculator](https://gabgoh.github.io/COVID/), allows the user to run the model using adjustable parameter values. Parameter sets can be saved in an URL. For example, the following URL, which contains default values, was copied from the **Export parameters** text box at the bottom of the **Epidemic Calculator** web page.

https://gabgoh.github.io/COVID/?CFR=0.02&D_hospital_lag=5&D_incbation=5.2&D_infectious=2.9&D_recovery_mild=11.1&D_recovery_severe=28.6&I0=1&InterventionAmt=0.33333333333333337&InterventionTime=100&P_SEVERE=0.2&R0=2.2&Time_to_death=32&logN=15.761420707019587

I have been trying to replicate the above predictions but I am getting very different results (I am getting a peak hospitalization of 13,000 instead of 6,000). Currently trying to contact Dr. Cabrera to see if he can share his parameters with me.

[SEIR results using my parameters](https://gabgoh.github.io/COVID/index.html?CFR=0.02&D_hospital_lag=5&D_incbation=5.2&D_infectious=2.9&D_recovery_mild=11.1&D_recovery_severe=28.6&I0=3&InterventionAmt=0.8&InterventionTime=26&P_SEVERE=0.2&R0=2.6&Time_to_death=32&logN=12.1)