# ML Engineering Baseball Final 
## Requirements
1. python 3.9
2. mariadb / mysql
3. docker
4. baseball.sql (database)

## Installation 
```
git clone --branch dev https://github.com/krastegar/BDA_602.git
cd BDA_602/ 
docker-compose build
docker-compose up
```

## Introduction 
Baseball has been a topic of interest for many Americans and as well as one of America's favorite past time. Even more than baseball, baseball betting is one of the larger sectors in the sports betting industry. In this project I created a machine learning model to attempt to predict whether the home team will win the game. 

## Data
The data set was a compilation of statistics that were compiled over a 5-year period between 2007 and 2012. Database manager that was used was mariadb and data was extracted from database using MySQL. 

## Methods: 
### Feature Engineering 
All features that were used to train subsequent machine learning models were engineered in sql. Some feature engineering operations resulted in producing null values because they were divisions by 0. These Null values were treated as 0's due to the fact that they were null because it was a division by 0. List of features are shown below:
> Away_RelPitch_Ratio,
> Home_RelPitch_Ratio,
> Away_NumStrikes,
> Home_NumStrikes,
> Away_StrikeRatio,
> Home_StrikeRatio,
> Away_BattingAvg,
> Home_BattingAvg,
> Away_HR_Ratio,
> Home_HR_Ratio,
> Away_OBP,
> Home_OBP,
> Diff_ReliefPitch,
> Diff_NumStrikes,
> Diff_Strk_Wlk_Ratio,
> Diff_BA,
> Diff_HR_ratio,
> Diff_OBP,

### Inspecting features: p-values and Logistic Regression 

Since we are predicting a binary out come "home team wins" 0 or 1 and all my features are continuous type variables. I ended up doing a quick check on all of my features using logistic regression. The importance of these features were then summarized by the a bar chart to determine which ones will be the most predictive in my model. 
![LogReg_ranks](https://user-images.githubusercontent.com/82927170/208222308-e3236555-a0b8-4431-8aa1-a5fa3590888b.png)
Looking at the graph we see that the top two features that seem to be the most predictive are Away_team_batting_average and home_team_HR_ratio, while the least predictive feature is the difference between the teams BA's. We can inspect this even further by looking at these features logistic regression plots 
![newplot (3)](https://user-images.githubusercontent.com/82927170/208222552-fa7ab58e-e435-45b2-9ce3-a6441de63a6c.png)
![newplot (4)](https://user-images.githubusercontent.com/82927170/208222565-8cd7bf95-3682-4176-a240-52cdddec5554.png)
As we can see, the slope of the plots coincides with the results that we see in the bar charts 

### Inspecting Features: Difference of Means
Next I wanted to see if I could see any trends in the data with my features. To do this I looked at the distribution of the data and saw if we see any trends in the difference of the population mean to the sample means in each bin. A representative image of this process is shown below: 
![away_obp_MoR](https://user-images.githubusercontent.com/82927170/208224159-e48a73a1-f9c3-43cb-a79d-4ed8911ac04c.png)
Here we can see a clear trend in the data. Specifically what we are looking at is the away teams "On-Base-Percentage" or OBP. Looking at the x-axis we see that, as the away team has a greater amount of OBP the chance of the home team winning decreases. This is represented by the green line, where each point on the on the green line is the squared difference between the population mean response and the sample mean response (u_p - u_i)^2. This is summarized by the table below 
![Screenshot from 2022-12-16 20-18-22](https://user-images.githubusercontent.com/82927170/208224474-cb2c8120-b87d-4980-b80d-38c72e423a7e.png)

### Inspecting Features: Combination of features
To determine which combination of features might work best together in my machine learning model I used a model called brute force, where we look at the trends in the combinations and see if we see anything compared to the population mean. Again we look at the trends of the squared-diffs of means between sample and population, but this time it is in 2 dimensions. 
![bf_obp_ba](https://user-images.githubusercontent.com/82927170/208225025-f546a860-c6ca-40dd-a736-d99a2dae0ac4.png)
Here we can see a slight trend in the data, where the lighter colors represent a higher difference to the population mean of response than the darker colors

### Inspecting Features: Pearson's Correlation
Finally before putting my engineered features into my model I did a correlation test on all of my features to determine if there were any features that I would need to drop. 
![prsn_corr](https://user-images.githubusercontent.com/82927170/208224674-3995352d-0c73-438b-9ede-eb5b189b9071.png)
Looking at the correlation matrix it looks like most of my features are do not correlate that well. Which is good for me in this case because I will be feeding these features into a logistic regression model which assumes that our variables do not correlate.

## Results 

### Models and Training
So far I was only able to train 2 different models:
1. GradientBoostingClassifier
2. LogisticRegressor
both models had a 80/20 training/testing split 

### Model Evaluation 
To evaluate my model, I looked at the ROC curve for both of them. Comparing the AUC score for both of them we do see that the GradientBoostingClassifier has a slight edge over the LogisticRegressor model with an AUC score of 0.64. To determine which features played had the most important role in this binary classification problem 
![ROC_models](https://user-images.githubusercontent.com/82927170/208225826-fac16087-c0e1-4844-8e18-56df5845bec7.png)
![GB_ranks](https://user-images.githubusercontent.com/82927170/208225980-10621663-41d3-4c86-bfe6-cc2dce5f9017.png)

#### Note: 
To make this research reproducible, I containerized everything using docker and all the reports should be in a folder called "html_plots_and_tables" and the plots linked to the final reports in that folder are in a sub-directory called "subplots". 

