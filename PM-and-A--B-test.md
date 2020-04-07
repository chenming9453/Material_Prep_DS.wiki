# General testing methods:
- mean: t-test, paired t-test, z-test
- probability: binomial pooled SE?
- median/percentile/ratios: depends
- count/difference: normal(maybe)
- rates: Poisson
- distribution:
- nonparametric: sign test?


# PM

## Estimation questions: similar to consulting

## Product questions:

1. Design a product
- ask questions to understand the problem
- provide a structure
- identify the users and customers
- What are the use cases? Why are they using this product? What are their goals?
- How well is the current product doing for their use cases? Are there obvious weak spots?

2. Improve a product
- What is the goal of the product?
- What problems does the product face?
- How would you solve this problem?
- How would you implement these solutions?
- How would you validate your solution?

3. Favorite Product
- What problems does the product solve for the user?
- How does the product accomplish these goals? What makes it “neat”? What makes users fall in love with the product?
- How does it compare to the alternatives?
- How would you improve it?

## Case questions: similar to consulting but should focus on the users and products
1. use a framework
2. product metrics: User Acquisition; Activity; Conversion & Retention; Money
3. Measuring: 
- Usability Testing: This generally won’t give you true metrics, but it can help you understand why. Why are customers leaving your site at a certain point?
- Customer Feedback: Feedback can come in from social networks, customer support pages, or surveys. Like usability testing, this will generally be more powerful in offer context to understand metrics than in gathering numbers. (user experience research, focus group and surveys, human evaluation)
- Traffic Analysis: Tools such as Google Analytics can help companies understand how users are interacting with the website.
- Internal Logs: Logging information directly can help a company understand user behavior at a deeper level than simple traffic analysis. (some retrospective analysis)
- A/B Testing: A/B Testing can help a company understand the impact of a particular change by comparing the behavior of users who have a feature for those who don’t. 

# A/B test 

Procedure: select treatment/ctrl units -> determine the metrics -> determine the hypothesis -> determine contrl variables -> prepare data for test - > run test -> analyze results

## terminology: 
 - individual: unit
 - Treatment and control group
 - target variable(outcome), experimental variable(independent/treatment variable): which you change to see how it affects the target variable; control variables(which are predictor variables in modeling) are used to make sure treatment and control groups are similar in general; lurking variable(confounder)
 - learning effect: people get adaptive to the treatment

## Overview:

 1. When not to use the A/B test: if the change is too large; if the control/test group cannot be decided only by the change. If the testing time is too long(need to observe at least one cycle)/cost is too high/. If something is missing.
 
 2. A/B test gives you broad and quantitative data
 
 3. how to select control variables: list variables -> data available? -> logic connection between ctrl and target variable -> test correlation between ctrl and target variables -> test correlation between ctrl variables to aviod similar variables
 
 4. experiment design: randomized design & matched pair design(when observations are small & expensive, reduce bias and increase confidence)
 
 5. randomized design: the unit of diversion, population, duration, and size
 - t-test for the mean
 
 6. matched-pair design: need to choose the test units first, then assign the control units accordingly. so how to choose the test units: identify outliers, # of treatment units, randomly select

 - select treatment units: identify outliers -> decide the # of units -> randomly select 

 - select ctrl units: match each treatment unit with the same values of the control variable(KD tree for distance score). if we want to use multiple ctrl units, we need to balance between the average distance and more ctrl units.

 - paired t-test


## choose metrics

 -  decide how you going to use the metrics: invariant checking(should not change, control variables); evaluation(high-level business metrics, detailed matrics )

 - how to generate metrics: defining customer funnel, good for brainstorming: external data, UES(user experiment study), focus group, survey(less depth, more people), retrospective analysis, experiments
 
 - filtering(outliers, stranger data -> de-bias the data) & segmenting(used to check if the filtering lead new bias)
 
 - summary(sums&counts, retrospective analysis to understand the distribution of the metrics like means, medians and percentiles probablities&rates, ratios) 

 - sensitivity and robustness(ex mean is sensitive to outliers): experiment or retrospective(log files)

 - absolute or relative differences

 - variability: theoretically or empirically, nonparametric way like sign test or nonparametric CI; When the distribution is messy, usually the theoretical variance underestimates the true variance, -> estimate the variance empirically: use A/A test to calculate the empirical underlying variability of metrics. bootstrap with a large A/A test or hundreds of small A/A tests. if the analytical variance doesn't agree with bootstrap results then we need to consider many A/A tests.
 
## Design experiment

 1. Choose object

 2. Choose population

 3. Size

 4. Duration
 
 - Diversion: consistency(to what level can the objective notice the difference), ethical(additional information collected might be related to identification), variability(unit of analysis and unit of diversion)
 
 - intra-user experiments(treatment/control to the same person), inter-user experiments(different people for treatment/control)
 
 - cohort or population: cohort in within the population, use the cohort when: anything requiring the user to be established
 
 - things keep changing over time, use pre(A/A test)/pro(A/A test)-periods together with the cohort to solve learning effect 
 
## Analyze results
 
 - sanity checks: choose invariant metrics(should not differ between treatment & control ) -> check invariants(CI)
 
 - multiple metrics: multiple comparisons to adjust significance level; direction; overall evaluation criteria(OEC)