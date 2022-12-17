# ML Engineering Baseball Final 
## Requirements
1. python 3.9
2. mariadb / mysql
3. docker
4. baseball.sql (database)

## Installation 
```
git clone https://github.com/krastegar/BDA_602.git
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
