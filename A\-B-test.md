## terminology: 
 1. individual: unit
 2. experimental variable(independent/treatment variable), target variable(outcome), control variable(predictor), and lurking variable(confounder)
 3. learning effect: people get adaptive to the treatment

## Overview:
 1. When not to use the A/B test: if the change is too large; if the control/test group cannot be decided only by the change. if the testing time is too long(need to observe at least one cycle)/cost is too high/. if something is missing.
 
 2. A/B test gives you broad and quantitative data
 
 3. how to select control variables: list variables -> collect data -> test correlation between ctrl and target variables -> test correlation between ctrl variables
 
 4. experiment design: randomized design & matched pair design(when observations are small & expensive)
 
 5. randomized design: the unit of diversion, population, duration, and size
 
 6. matched-pair design: need to choose the test units first, then assign the control units accordingly. so how to choose the test units: identify outliers, # of treatment units, randomly select
 
## choose metrics

 7. how to generate metrics: defining customer funnel, external data, UES(user experiment study), focus group, survey(less depth, more people), retrospective analysis, experiments
 
 8. metrics: filtering, segmenting, summary(sums&counts,distribution(retrospective analysis),probablities&rates,ratios) -> sensitivity and robustness: experiment or retrospective , A/A test(sanity check) within A/B test can be used to examine the variability(can also use empirical methods to estimate variance) of metrics
 
 ## Design experiment
 
 9. Diversion: consistency(to what level can the objective notice the difference), ethical(additional information collected might be related to identification), variability(unit of analysis and unit of diversion)
 
 10. intra-user experiments(treatment/control to the same person), inter-user experiments(different people for treatment/control)
 
 11. cohort or population: cohort in within the population, use cohort when: anything requiring the user to be established
 
 12. things keep changing over time, use pre(A/A test)/pro(A/A test)-periods together with the cohort to solve learning effect 
 
 ## Analyze results
 
 13. sanity checks: choose invariant metrics(should not differ between treatment & control ) -> check invariants(CI)
 
 14. multiple metrics: multiple comparision to adjust significance level; direction; overall evaluation criteria(OEC)