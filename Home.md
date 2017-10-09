# ELF Methods

An ecological limit function (ELF) is a function that traces the upper limit of observed taxa richness as drainage area or flow increases. Taxa richness metrics are provided by the Ecological Data Application System (EDAS) and stored in VAHydro.
ELFs were defined by flow variables or drainage area in the interest water supply management. These functions provide a tool for:
* Understanding the upper limit of taxa richness in streams across Virginia
* Predicting maximum change in taxa richness in response to flow depletion at a regionally specific level

Four ecological limit functions were defined:
1) Quantile Regression
2) Piecewise Iteration
3) Y-maximum
4) Two-Point

## Quantile Regression

The Quantile Regression script extracts and analyze the upper quantile of the data that falls below a set breakpoint. The quantile and breakpoint can be set by the user. Initially the 0.80 and 0.90 quantiles were calculated using a breakpoint of 500 cfs or km^2. This method serves as way to set a consistent limit on the drainage areas or flows that can confidently use the model to predict taxa richness at the state, watershed, or regional level.

### Structure
Points with x-values greater than or equal to the breakpoint are removed from the dataset. The _quantreg_ package generates coefficients of a quantile regression line. The natural log of each drainage area is multiplied by the slope value and added to the intercept to create a set of y-values that represents the upper limit of the lower quantile of the data. Points above this line are put into an upper quantile subset called upper.quant.  
```
    up90 <- rq(metric_value ~ log(attribute_value),data = data, tau = quantile)
    newy <- c(log(data$attribute_value)*coef(up90)[2]+coef(up90)[1])            
    upper.quant <- subset(data, data$metric_value > newy)
```
Regression lines of the upper quantile subset and the full data set are also calculated and plotted. Summary statistics including the intercept, slope, R-squared, adjusted R-squared, and P-value are available for the two regression lines. The summary statistics for the regression line of the upper quantile are automatically saved and exported.

```
    regupper <- lm(metric_value ~ log(attribute_value),data = upper.quant)  
    ru <- summary(regupper)
    regfull <- lm(metric_value ~ log(attribute_value),data = data)            
    rf <- summary(regfull)
```

### Plotting
Taxa richness metrics are plotted against flow metrics or drainage area. The x-axis is on a log-scale. The upper quantile subset is in green. The regression line of this subset is in yellow with a 95% confidence interval. The red line is the regression line of all the data points including the upper quantile subset. The black line is a visual reference of the quantile regression line that defines the upper quantile subset. The summary statistics at the bottom of the plots describe the upper quantile subset. 

will insert example plot

## Piecewise Iteration

The Piecewise Iteration script uses an iterative process to find breakpoints in the data where the upper quantile of observed taxa richness begins to behave differently in response to an increase in drainage area or flow. The purpose of this method is to help identify regional differences in the prediction limits of the model. Identifying these regional differences will improve the confidence of the model especially in smaller watersheds or regions where a large, fixed breakpoint may not best represent the actual conditions of an area. The model works best if a range of x-values are provided for it to search in. X-values between 100 and 500 were used with the assumption that smaller regional groupings will have smaller breakpoint values than those expected for larger groupings used by the Quantile Regression script.  

### Structure
All of the samples with x-values between the user-specified breakpoint limits are used as the breakpoint guesses. Among these guesses the point that produces quantile regression models on either side of the breakpoint with the lowest mean squared error is chosen as the breakpoint. This breakpoint is used to divide the entire original dataset into two parts. Quantile regressions for each of the two parts are conducted separately, but only the data on the left side of the breakpoint is used to build the ELF. 

### Plotting
Taxa richness metrics are plotted against flow metrics or drainage area. The x-axis is on a log-scale. The vertical dashed line represents the breakpoint. A quantile regression is conducted for the right side of the data to provide a visual representation of how the data behaves after the breakpoint. The upper quantile subsets are in green. The regression lines of these subsets are in yellow with a 95% confidence interval. The red lines are the regression line of the full data sets on either side of the breakpoint. The black line is a visual reference of the quantile regression line that defines the upper quantile subset. The summary statistics at the bottom of the plots describe the upper quantile subset of the data to the left of the breakpoint.

will add example plot


## dH ELF Storage Schema

![](https://github.com/HARPgroup/r-dh-ecohydro/blob/master/README_files/dh_elf_storage.png)
