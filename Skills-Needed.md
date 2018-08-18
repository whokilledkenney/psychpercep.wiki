# Chi-Square Statistical Tests

You compute the chi-square statistic (_X2_) in order to see if the observed data are significantly different from the predicted data. 

**Two Types of Chi-Square Tests**

1. A chi-square goodness of fit test determines if a sample data matches a population.
2. A chi-square test for independence compares two variables in a contingency table to see if they are related. In a more general sense, it tests to see whether distributions of categorical variables differ from each another. A very small chi square test statistic means that your observed data fits your expected data extremely well. In other words, there is a relationship. A very large chi square test statistic means that the data does not fit very well. In other words, there isn’t a relationship.

**What to Know:**

* You start with a table consisting of _Categories_, _Observed_ data, and _Predicted_ data.
   * Categories (columns): always given in the question prompt
   * Observed data (row): counts of the number of items in each category; typically given in the question prompt
   * Predicted data (row): sample size divided by the number of categories (columns)

## **Given Observed and Predicted data, How to Compute Chi-Square Statistic:**

1. **Create a "Residual" Row.** Subtract the _Predicted_ value from the _Observed_ value for each column and place the results in your Residual row.
2. **Create a "Residual Squared" Row.** Square each of your results from the _Residual_ row and place the results in your Residual Squared row.
3. **Create a "Component" Row.** Divide each of the _Residual Squared_ results by the corresponding _Expected_ value (equation = Residualsquared / Expected) and place the results in your Component row.
4. **Sum up all the values in the Component Row.** That sum total is the Chi-square statistic. 
