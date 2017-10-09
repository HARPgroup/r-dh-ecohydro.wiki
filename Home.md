# ELF Methods

An ecological limit function (ELF) is a...
ELFs were defined by flow variables in the interest water supply management. These functions provide a tool for:
* Understanding the upper limit of taxa richness in streams across Virginia
* Predicting maximum change in taxa richness in response to flow depletion at a regionally specific level

Four ecological limit functions were defined:
1) Quantile Regression
2) Piecewise Iteration
3) Y-maximum
4) Two-Point

## Quantile Regression

The Quantile Regression script extracts and analyze the upper quantile of the data that falls below a user-specified breakpoint. This method serves as way to set a consistent limit on the drainage areas or flows can use the model to predict taxa richness at the state, watershed, or regional level.

### Structure
Points with x-values greater than or equal to the breakpoint are removed from the dataset. The _quantreg_ package generates coefficients of a quantile regression line. The natural log of each drainage area is multiplied by the slope value and added to the intercept to create a set of y-values that represents the upper limit of the lower quantile of the data. Points above this line are put into an upper quantile subset called upper.quant.  
```
    up90 <- rq(metric_value ~ log(attribute_value),data = data, tau = quantile)
    newy <- c(log(data$attribute_value)*coef(up90)[2]+coef(up90)[1])            
    upper.quant <- subset(data, data$metric_value > newy)
```
Regression lines of the upper quantile subset and the full data set are also calculated and plotted. Summary statistics including are available for the *** lines.

```
    regupper <- lm(metric_value ~ log(attribute_value),data = upper.quant)  
    ru <- summary(regupper)
    regfull <- lm(metric_value ~ log(attribute_value),data = data)            
    rf <- summary(regfull)
```

## dH ELF Storage Schema

![](https://github.com/HARPgroup/r-dh-ecohydro/blob/master/README_files/dh_elf_storage.png)
