### Objective

This note reports the results of a few small experiments for determining the sensitivity of the Bayesian audit methods to changes in the priors used.  Specifically, we look at the change in workload (number of ballots examined) as the priors are changed.

### Aurora-2K

The contest data used for this experiment is from the CO November 2017 general election.  Specifically, the "Aurora-2K" (yes/no) proposition that was on the Arapahoe county ballot.  

There were 39,976 ballots cast in Arapahoe.  Of those, 20440 voted "Yes" and 19536 voted "No" on the Aurora-2K proposition.

The margin in favor of Yes was thus 904 votes.  This gives a relative margin of 904/39976 = 0.0226 or 2.26%.  This was the smallest contest margin in Arapahoe for this election, and was thus the contest that determined the initial sample size for the (frequentist risk-limiting) audit of 516 votes.  

[Insert computation of 516 here.  What was the "diluted margin"?]

Our goal is to use this contest data to estimate the workload for a Bayesian audit, using different assumptions regarding the Bayesian prior.

### Bayesian Priors

An audit of a proposition will examine randomly selected paper ballots, and keep track of how many ballots were seen of every Yes/No vote (the **actual vote**) , given that the scanner's reported Yes/No vote for that ballot (the **reported vote**).  The audit can viewed as keeping a 2x2 matrix of tallies:


    |        |         |  Reported vote      |
    |        |         |  Yes      |   No    |
    |----------------------------------------|
    | Actual |  Yes    |    43     |    0    |
    | vote   |  No     |      1    |   51    |
    |----------------------------------------|



