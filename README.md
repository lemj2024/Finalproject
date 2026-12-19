Hello! Welcome to Lili and Elizabeth's Final Comp Stats project website!\

Summary: Our project is about predicting election results based on demographic data and previous election results, specifically the Mississippi Senate race between Democrat Scott Colom and Republican Cindy Hyde-Smith. The midterm results were contrary to what many policymakers expected, especially in terms of demographics. After the dismantling of the Voting Rights Act, Republican policymakers, many in southern states, relied heavily on gerrymandering leading up to the 2026 midterms. However, results show that voting patterns by demographics were wildly misestimated. Republican lawmakers relied on 2024 election data to draw new district boundaries, but those estimations did not hold true. This major shift in demographic voting patterns has thus motivated us to ask the question: how accurately can Democratic vote share in the 2026 Mississippi Senate election be predicted using census block group demographics and previous outcomes from the 2024 presidential election?\

Here are some of our selected findings and visualizations!\\

In our first analyses, we used a combination of LASSO variable selection and Multiple Linear Regression. Using these models in tandem allowed us to first select variables that minimize prediction error, and then regress those predictors on our outcome variable, Democratic vote share.\

LASSO is a shrinkage method that applies a penalty to regression coefficients to reduce their magnitude and potentially eliminate variables that provide little value to overall predictive accuracy. Within LASSO, we used cross validation to identify the penalty parameter that minimized prediction error, letting us then determine which predictors to keep for MLR.\

Multiple Linear Regression allowed us to examine the direction and strength of predictor relationship with our outcome variable, Colom's vote share in the 2026 Mississippi midterms, while holding other variables constant. After creating models with the test data, we tested predictive performance using the 25 percent of reserved testing data.\

LASSO retained all six predictors, as shown in the output:\
<img width="395" height="205" alt="Screenshot 2026-12-17 at 12 57 21 PM" src="https://github.com/user-attachments/assets/950793c2-c749-4622-8b61-43812c5b3a4a" />

However, we also found it important to note that even though this meant we would keep all predictors going into multiple linear regression, LASSO retaining all predictors still did not ensure that each predictor was linearly independent from another. 

We plotted penalty levels against cross validation error for our LASSO model to show how the CV results were used to select the optimal penalty parameter:\

<img width="1400" height="865" alt="lassoplot" src="https://github.com/user-attachments/assets/eb4af37b-ea88-497b-b668-58c52046ce1b" />

We then moved onto performing Multiple Linear Regression (MLR).\

<img width="602" height="462" alt="Screenshot 2026-12-17 at 12 57 37 PM" src="https://github.com/user-attachments/assets/e886bf02-1b68-4184-bc71-74ddc0bd26a3" />

The by far most powerful predictor in the model was Harris’ vote share for 2024, as a one percentage point increase in Harris' vote share for 2024 was associated with around a 0.9799 percentage point increase in Colom's predicted vote share for 2026. Due to the powerful association between previous electoral outcomes and Democratic vote share, we found that this largely contributed to the adjusted R-squared of 0.9801, or that the model explains around 98.01 percent of the variation in dem_share.\

All six predictors show statistical significance, with harris24, percent Black, percent White, and percent Asian being especially well below the alpha threshold of 0.05.\

We also examined the Variance Inflation Factor of the model to investigate signs of multicollinearity. Since we found that both Black and White population share signaled high levels of multicollinearity with VIF values around 14, we created a second MLR model without White population share. However, when we removed White population share from the second model, Black population share, as well as population share on food stamps, became statistically insignificant.\

This is the comparison of both MLR 1 and MLR 2's root mean square error:\
[1] 0.03679988 (MLR1 RMSE)
[1] 0.03743072 (MLR2 RMSE)
[1] 0.9781701 (MLR1 R-squared)
[1] 0.9774337 (MLR2 R-squared)

We compared the RMSE and R-squared between the two MLR models, and found that the first MLR with the included multicolinear variables performed better in both areas. Based on these outputs, we can see the first multiple linear regression model with White population share included in the predictors performed slightly better on the test data and also explains slightly more of the variation in the Democratic vote share in the test set than the second model. Therefore, even though Black and White population vote share display multicollinearity, the RMSE and R-squared show that removing one does not improve the predictive performance or error in the model in this context.\

By combining MLR1 and MLR2 into one data frame, we created a plot comparing the actual Democratic vote share for Colom and the predicted Democratic vote share from the two models: 

<img width="1312" height="810" alt="mlrplot" src="https://github.com/user-attachments/assets/8d7b8bd3-f673-40b0-bcba-9da7626cb5d1" />

Overall, the plot indicates that Multiple Linear Regression, in tandem with LASSO, can be an effective predictor of Democratic vote share in the 2026 Mississippi Senate election using prior electoral outcomes and Census demographics.\

Our second method was random forests and bagging.\

First, we created a random forest model because the difference between random forests and multiple linear regression is that they can capture nonlinear relationships and interactions without having to specify them beforehand. This method is relevant to predicting Democratic vote share because relationships between demographics and voting outcomes may not be linear, and there may also be interactions between demographics and 2024 vote share for Kamala Harris. Random forests may allow us to capture these complex relationships better than simple linear regression.\

<img width="1328" height="820" alt="randomforestplot" src="https://github.com/user-attachments/assets/25861719-d71d-42f3-9e55-60dd5b1e3910" />

Plotting the predicted values from the random forest model against actual values shows that the model generated predictions relatively close to the observed election results. There are a few outliers around observations like 0.3 and 0.7, but overall, the predictions and actual values generally align closely.\

The test root mean squared error for the random forest model with the default number of predictors is around 0.0337, which is lower than both previous multiple linear regression models. This suggests that allowing for nonlinear relationships and interactions between previous election results and demographic predictors may improve predictive power for Democratic vote share across census groups.

Then, we found that bagging improves the RMSE even further.\

Here is the comparison of RMSE between our random forest and bagging model:
<img width="426" height="178" alt="Screenshot 2026-12-17 at 1 01 01 PM" src="https://github.com/user-attachments/assets/62fd7bb3-c307-4949-a062-003e36342a8b" />

The observations in the bagging plot also slightly condense even more around the line:\
<img width="1328" height="820" alt="baggingplot" src="https://github.com/user-attachments/assets/08daf086-34d4-45ab-b58f-25591718f5ae" />

This is interesting because random forests attempt to decrease variance by reducing correlation between trees, but in the case of predicting Democratic vote share for Scott Colom, variance seems to be lower when considering all six predictors at every split.

For General Additive Models, we used the the mgcv package and fit our data using “m-clark.githhub,io/generalized-additive-models" code as a guide. The original intention was to model the shift left in votes from Harris to Colom by taking the difference, so we first created a linear model and then used backwards stepwise selection to reduce the number of predictors until there were only significant predictors left. This resulted in a model with the proportion of white-identifying residents, the proportion of black-identifying residents, and the Harris 2024 vote share. This model had a R squared of 0.131, so we decided to model something different.  

Again, we modeled the proportion of voters for Scott Colom but chose to leave the Harris 2024 vote share out of the model. The Harris 2024 vote share was such a powerful predictor that it didn’t allow us to properly evaluate the predictive power of the other variables. We were hoping that GAMs would allow us to capture non-linear relationships with vote share in each of the predictors to create a powerful model. 
Because vote share is restricted between 0 and 1, we were hoping to use something like logistic regression—but rather than a binary response variable, the response was itself a proportion. After some research, we found that the quasibinomial distribution works well in this situation and found implementation in GLMs. This also worked with GAMs, and it allowed us to create a GLM with the same final predictors as our GAM model to evaluate how an additive model performed in comparison to a similar linear model. Similarly to before, we used backwards stepwise selection to select only significant predictors. After removing insignificant predictors, we then checked for correlated predictors and found that the proportion of the population that identified as Black was highly correlated with the proportion of the population that identified as white, so the predictor for white vote was removed. The proportion of voters on food stamps and proportion of income under $25,000 was also removed since they were highly correlated with poverty level. The model was then compared to the GLM.  

Using the plots of each smoothing function, we can examine the relationship of each covariate with the Colom vote share. The function of population, B02001_001E illustrates that originally vote share decreases with population size, but levels off. The EDF of 2.49 indicates a nonlinear relationship. The function of proportion of Black residents illustrates that there is a strong, positive relationship between the two. The EDF of 6.766 indicates a nonlinear relationship. The relationship between the proportion of Asian voters and the vote share initially increases but then falls. However, the estimates become less accurate as the population share increases. A EDF of 3.16 indicates a nonlinear relationship. The relationship between poverty level and vote share for Colom is initially decreasing slowly but then increases; the EDF of 3.467 indicates a nonlinear relationship. At higher poverty levels, the estimates are less certain. 

<img width="1259" height="778" alt="image" src="https://github.com/user-attachments/assets/526ae14b-a282-4244-87d0-9bf3741e7c74" />

	The model also performed well at prediction, with an MSE of 0.0171 and an R squared of 0.738. The predictive performance model confirms this. 

<img width="973" height="601" alt="image" src="https://github.com/user-attachments/assets/9853519c-dc9a-439a-96c6-0d80c5d09d66" />



For more information about plots and models, check out our shiny app: [insert link]\

These are the directions for how to reproduce our work:\
1) Download Data from "Data for Comp Stats Project" into a folder\
2) Add the "finalprojectcompstats.qmd" to same folder. \
3) All QMD code will run. The Shiny website will open. \

Here is a link to our full report: https://mymailpomona-my.sharepoint.com/:w:/g/personal/lemj2024_mymail_pomona_edu/cQqhJue9FkB5Rp2JzFh9NdlsEgUDeWqf8bbVReIDIPGN4js08w

Here is a link to our Github repository: https://github.com/lemj2024/Finalproject
