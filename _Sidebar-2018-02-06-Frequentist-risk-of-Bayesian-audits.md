Here are a few initial findings of some extensive simulations (over 12 hours)
to determine the "frequentist risk" of Bayesian audits.

Suppose we have only two candidates.  
Suppose there are 100000 paper ballots cast, each for one of the two candidates.
Suppose we do a Bayesian ballot-polling audit with Bayes risk-limit "risk_bayes".
How bad can the frequentist risk be?

This is actually something that can determined by simulation:
     risk_frequentist <= Prob(Bayes audit fails to escalate to examine all ballots |
                                            election is a tie)
since a tie is the worst case for a two-candidate election.

The simulations used the following parameters:
     initial_sample_size = 200
     escalation_factor = 2.0   (i.e. 2x sample size for each stage done)
     number of inner (computation) trials to estimate Bayes risk = 10000
     number of outer (election) trials to estimate frequentist risk of Bayes audit = 10000

The results:
         risk_bayes          risk_frequentist       (ratio frequentist / bayes)
            0.10                        0.4168                       4.168
            0.05                        0.2531                       5.062
            0.02                        0.1244                       6.22
            0.01                        0.0634                       6.34
            0.005                      0.0372                       7.44
            0.002                      0.0154                       7.70
            0.001                      0.0083                       8.30

So, it appears that to ensure a frequentist risk of  x  with a Bayes audit,
you should pick a Bayes risk-limit  of around   x/7 .   

Picking a Bayes risk limit of around 0.007  should yield a frequentist
risk limit of around  0.05  (five percent).   (At least for the given
election size, escalation factor, risk limit, and number-of-trials settings.)

It is maybe not so terribly surprising that there should be a differential --
the frequentist requirement is more demanding (it is a "worst-case" requirement)
while the Bayesian requirement is more of an "average-case" requirement.

The 7x factor is perhaps a bit larger than I would have guessed.  (I would have
guessed maybe 2x--5x.)  That's why we do experiments!

It isn't clear what (if anything) is the performance impact.  (I.e., the difference
in expected workload between a frequentist audit with frequentist risk limit
0.05 and a Bayes audit with bayes risk limit 0.007, say, for some given margin of
victory)  More experimentation is needed (but not so hard to do).  Perhaps there
is performance penalty to pay for a Bayesian approach, if one is trying to
compare the approaches for equivalent estimated frequentist risk limits.

It is nice to see that the frequentist risk of a Bayesian risk-limiting audit is
both well-defined and easily measurable, for a two-candidate race with fixed
Bayesian audit parameters.

I'm not sure how to extend this for three or more candidates; maybe it is 
doable (as was done for ClipAudit, perhaps?).

Anyway, it appears that one can obtain (for a two-candidate race) both
the flexibility of a Bayes audit and a frequentist risk-limit.

I'm not sure how to extend these results to multi-jurisdiction contests.
Heuristically, one could conjecture that the 7x ratio persists, so that a 
0.007 bayes risk-limit could (under this speculative rule of thumb) yield a 
frequentist risk limit of 0.05.