# EDS 222: HW3

This homework assignment covers content from the third theme of the course: *Non-normal Data*. For this assignment, you will create a Quarto document to partially replicate Figure 1 of [Switzer and Teodoro (2017)](https://mannyteodoro.com/wp-content/uploads/2014/03/SwitzerTeodoro-JAWWA-2017-Color-of-Drinking-Water.pdf).

![](images/fig1.png){width="450"}

The data underlying this figure can be found in this repository's `data/` folder. In your Quarto document, perform the following tasks.

1.  Describe the variables used by Switzer and Teodoro (2017) in their model.
2.  Create a DAG describing your interpretation of the causal relationships between the variables. This can be a photo of a whiteboard, a scanned drawing (there's a scanner students can use in the student mail room), digitally drawn, etc. In a few sentences, explain the reasoning behind your DAG.
3.  Read the data and clean it up. Switzer and Teodoro's data includes dummy variables for state and year - convert these back to regular categorical variables. The lagged version of the health violations variable is not present in the data - you'll have to create that yourself.
4.  Fit a Poisson model to the data. Note: Switzer and Teodoro used a *negative binomial* model, which is better suited to overdispersed data like these. In this assignment you'll see how your inferences change when models use inappropriate response variables.
5.  Generate predictions for your model to replicate figure 1 above. When you generate your predictions, you'll have to hold many variables constant. I.e., you'll use many values of `pcthisp` and `percpov`, but you'll need to hold the other variables fixed. Use the mean value of the other variables, and set state to Hawaii.
6.  Use ggplot to create your replication of figure 1 above. Hint: `geom_raster()` is your ally.
7.  Interpret the differences between your version of figure 1 (based on a Poisson model) versus the original version (based on a negative binomial model). Your interpretation should touch on both the statistics (e.g., specific coefficients or patterns in the predictions) and the real world implications (e.g., what inferences or decisions would change based on the different figures).

## Specifications

There are four specs to meet for this homework.

**Draw on the original study to describe the data variables, their relationships (i.e., a DAG), and the model specification**

**Fit a Poisson regression model to the data**

**Generate predictions from the model and create a figure from the predictions**

**Interpret differences between models**
