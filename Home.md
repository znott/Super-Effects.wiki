Welcome to the Super-Effects wiki!

First see the README file.

***

Sample figure output for effect-size resampling on SRT task:

- x-axis = Cohen’s d (left panel), or p-value (right panel)
- y-axis = N subjects. 

The results show the d and p-values from 1000 samples at each N.

![Example results of resampling analysis for SRT task](https://github.com/znott/Super-Effects/blob/master/SRT_Example_results_for_resampling_analysis.png)

***

Statistical Models used to analyse effects in each task:

- Operation Span: no test; index between 0 and 14 showing span of WM (no test)
- Attentional Blink: t-test on T2 accuracy given T1 comparing short lag (1 and 3) and long lag (5 and 7); Index = AB Magnitude (accuracy difference score)
- Go/no-go: no test; index for accuracy on no-go trials ( out of 25%), Response Time on Go-trials (shouldn't be too slow)
- Single task: no test; index for average RT on single task trials
- Dual task cost: t-test on RTs comparing single task to dual task; index = Dual task cost (RT difference score)
- Contextual Cuing: t-test on RTs for Repeat vs Novel, or ANOVA on Condition vs Block; Index = cuing magnitude (RT difference score)
- Serial Reaction Time: t-test on RTs for Block 4 (random) vs Block 3 (sequence): Index = Sequence cost (RT difference score)
- Visual Statistical Learning: one-sample t-test on Accuracy compared to 50%; Index = recognition accuracy above 50%