Welcome to the CoSIBS-Project-2021 wiki!


We will use the wiki as a discussion board of sorts. Please feel free to add questions and collaborate on statistical questions here.

**July 7, 2021 Email Communication from KW to All:**

In order to help move things along I have created the analytic dataset for you. The code for this can be found on github. Please let me know if you have any questions on any of the techniques that I used to do this.

Once the analytic dataset has been created (see script). We will need to find which cases and controls have both an enrollment and a discharge timepoint. The dataset will need to be filtered to only these observations, this can be thought of as a complete case analysis.

After the data has been subsetted to only include cases and controls with both timepoints we will want to match the cases to controls with similar age and sex distributions. In order to do this we will use propensity score matching. An excellent paper on propensity score matching can be found [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3144483/).

For carrying out this analysis in R, I would suggest using the optmatch package. This can be found on CRAN. The model for setting up the match will be: Case/Control = age + gender. This will be a 1 to 1 match without replacement. Once you have completed this you will want to check the distribution of age and sex in cases and controls to make sure that they are similar.

Please give this your best attempt and send questions as you have them.
