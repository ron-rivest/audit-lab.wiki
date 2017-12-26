### Objective

This note reports the results of a few small experiments for determining the sensitivity of the Bayesian audit methods to changes in the priors used.  Specifically, we look at the change in workload (number of ballots examined) as the priors are changed.

### Aurora-2K

The contest data used for this experiment is from the CO November 2017 general election.  Specifically, the "Aurora-2K" (yes/no) proposition that was on the Arapahoe county ballot.  

There were 93,245 ballots cast in Arapahoe, of which 39,976 ballots had the Aurora-2K contest on it.  Of those, 20440 voted "Yes" and 19536 voted "No" on the Aurora-2K proposition.

The margin in favor of Yes was thus 904 votes.  This gives a relative margin of 904/39976 = 0.0226 or 2.26%.  This was the smallest contest margin in Arapahoe for this election, and was thus the contest that determined the initial sample size for the (frequentist risk-limiting) audit of 516 votes.  

The "diluted margin", as used in the computations for the (frequentist, risk-limiting) audit actually
done in Arapahoe, was computed as

        904 / 93245 = 0.0096948898

or 0.97%, as there were 93,245 ballots cast, but as noted only 39,976 of them contained the targeted contest. 
This was the smallest contest diluted margin in Arapahoe for this election, and was thus the contest that determined the initial sample size for the (frequentist risk-limiting) audit of 516 votes.  

Our goal is to use this contest data to estimate the workload for a Bayesian audit, using various assumptions regarding the Bayesian prior.

### Bayesian Priors

An audit of a proposition will examine randomly selected paper ballots, and count how many ballots were seen of every Yes/No vote (the **actual vote**) , given the scanner's reported Yes/No vote for that ballot (the **reported vote**).  The audit can viewed as keeping a 2x2 matrix of tallies:


|             |  Reported Yes | Reported No|
| :---        | :---: | :---: |
| **Actual Yes**    |    13     |    0    |
| **Actual No**     |      1    |   21    |

In this example, the audit has examined 13+1+21 = 35 ballots.  Of those,
13 were correctly scanned "Yes" votes, 21 were correctly scanned "No" votes, and
1 ballot was scanned as a "Yes" but was actually a "No".

With a Bayesian audit, these counts are initialized with "pseudocounts" that
may reflect the prior expectations of the auditor.  

In our framework, there are two parameters (pseudocounts) controlling the Bayesian
prior. 

    1. the pseudocount used for on-diagonal entries (when the scanner is
       correct), called the **pseudocount_match** parameter, and 

    2. the pseudocount used for the off-diagonal entries (when the scanner
       is incorrect), called the **pseudocount_base** parameter.

At the moment, the default audit-lab settings for these parameters are:

        pseudocount_match = 50.0

        pseudocount_base = 0.5

Thus, the tally matrix is initialized as

|             |  Reported Yes | Reported No|
| :---        | :---: | :---: |
| **Actual Yes**    |    50     |    0.5    |
| **Actual No**     |      0.5    |   50    |

before any ballots are examined.  If we then tally the 35 ballots in the above example, 
the tally matrix becomes:

|             |  Reported Yes | Reported No|
| :---        | :---: | :---: |
| **Actual Yes**    |    63     |    0.5    |
| **Actual No**     |      1.5    |   71    |

from which the Bayesian risk computations can be performed.  

The tally matrix (including both the prior pseudocounts and the tallies from hand-interpreted
randomly selected ballots) determines how much "risk" is measured by the audit.  (See the paper
for details.)

We make the following observations:
1. Although these pseudocounts affect the tallies as seen by the audit, they are symmetric with respect to the candidates.  Thus these pseudocounts do not favor any one candidate over another.
2. The pseudocounts "smooth out" the tallies when the sample sizes are small, by blending the pseudocounts with the actual counts seen during the audit.  For example, if the audit had examined two ballots, both of which were "Yes" ballots, one shouldn't conclude that the voting was unanimously for "Yes"!  With the pseudocounts added in, the voting appears to the audit as 52/50, where Yes has 52 votes and No has 50.  Clearly more auditing needs to be done to tell the difference now!
3. The sum of all the pseudocounts in the matrix (in this case 50+1+1+50=102) determines how much the prior is weighted
compared to the new audit data.  In this case, it will take about 102 ballots examined to have as much weight as the prior has been given by the pseudocounts.
4. The ratio between pseudocount_match and pseudocount_base reflects one's expectation about how likely scanner errors are.  In this example, the ratio is about 100, showing an expectation that about 1% of the scanner reported votes will be erroneous.  

### Experimental Results

We ran 22 experiments, with varying values of ``pseudocount_match`` and ``pseudocount_base``.  For each such pair of values, we performed a Bayesian audit on simulated election data, and measured how many ballots (in the simulation) needed to be examined before the audit terminated.  The simulated data contained 20440 Yes votes and 19536 No votes (as in the Aurora-2K contest in the CO Nov 2017 general election).  This was for a single-jurisdiction (e.g. Arapahoe county).  The initial sample size was 40 ballots, and the sample size was increased by 40 ballots if escalation was required.

**First Set of Experiments: Varying pseudocount_match**

The first set of experiments fixed ``pseudocount_base`` at 0.5, and varied ``pseudocount_match``:

| pseudocount_match | pseudocount_base | workload |
| :---: | :---: | :---: |
|      50          |       0.5        |    80 |
|      20          |       0.5        |   120 |
|      10          |       0.5        |   160 |
|       5          |       0.5        |   160 |
|       2          |       0.5        |   160 |
|        1         |       0.5        |   160 |
|        0.5       |       0.5        |   160 |

These results are what would would expect: the workload increases as the
prior expectation of correct scanning (the ``pseudocount_match`` parameter)
decreases.   There is more prior uncertainty regarding the expected error rate.
The default values (50 for ``pseudocount_match`` and 0.5 for ``pseudocount_base``)
gives the most efficient audit of the various parameterizations considered, and
represent an expectation for a scanning error rate of about 1%, a reasonable value.

**Second set of experiments: varied but equal values for pseudocount_match and pseudocount_base**

Our second set of experiments made ``pseudocount_math = pseudocount_base``:

| pseudocount_match | pseudocount_base | workload |
| :---: | :---: | :---: |
|          50          |      50          |   1520 |
|           20          |      20          |    880| 
|           10          |      10          |    680 |
|            5          |       5          |    520 |
|            2          |       2          |    320 |
|            1          |       1          |    240 |
|            0.5        |       0.5        |    160 |
|            0          |       0          |     40 |

These results are also in line with what would expect: as the parameters decrease,
there is less influence of the prior on the audit, and so the actual auditing data
has more influence.  That is, the size of this parameters controls the balance between
prior expectations and the audit data seen.  When the priors are zero, as shown in the
last line of the table, the audit stops after the initial sample (40 ballots), as it has
no prior expectation that errors could happen, and didn't see any in the initial sample.

**Third set of experiments: keeping constant ratio of pseudocount_match to pseudocount_base**

In our third set of experiments, we tried seven different values for ``pseudocount_match``, but
kept ``pseudocount_base`` to be one percent of that value.  

| pseudocount_match | pseudocount_base | workload |
| :---: | :---: | :---: |
| 500 | 5 | 40 |
| 200 | 2 | 40 |
| 100 | 1 | 40 |
|  50 | 0.5 | 80 | 
|  20 | 0.2 | 80 |
|  10 | 0.1 | 40 |
|   5 | 0.05 | 40 |

The results don't show any trend; the workload seems fairly constant independent
of the hyperparameter values in this table.  Once the appropriate ratio of these
hyperparameters is established, the workload may be somewhat independent of scale.




### Conclusions

These experiments can provide context and guidance for the determination and understanding
of the Bayesian hyperparameters ``pseudocount_match`` and ``pseudocount_base``, and for the selection of their default values (50 and 0.5, respectively).

Because the Bayesian audit may bring into play one's expectations about scanner error rates, one can achieve efficiencies that may not be so easily achievable with non-Bayesian (``frequentist``) audit methods.  

### Additional note (comparison with frequentist audit):

To make a fair comparison with the frequentist audit, one should multiply the workloads estimated here by 

        93245/39976 = 2.3325

as about 2.33 randomly selected ballots need to be sampled from the set of all 93245 ballots cast in Arapahoe 
to find one ballot that has the Aurora-2K contest on it.  So the
default parameters (``pseudocount_match=50, pseudocount_base=0.5``) would require looking at about 

        2.3325*80 = 187 ballots 

in this context, rather than the 80 that would be required if you could sample just from the set of cast ballots having the Aurora-2K contest on it.  Nonetheless, the Bayesian audit compares very favorably with the frequentist risk-limiting
audit actually used in Arapahoe in November 2017.

### Additional note: running the tests.

Each test was run in a simple manner, by:
1. Editing ``multi.py`` to give the desired values to ``pseudocount_match`` and ``pseudocount_base``.
2. On the terminal, running:

        python syn.py --syn_type 2 7-Aurora-2K

   to create the election setup and data in elections/7-Aurora-2K.  (The "7-" prefix is just to
   distinguish it from other experimental setups.)
3. On the terminal, running

        python multi.py --audit 7-Aurora-2K

    to actually run the experiment with the set-up hyperparameters.  The
    experiment is only run once.

    (The code could be improved to run it multiple times, and with command-line
    or easier ways of changing the hyperparameters...)













