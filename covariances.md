# Election Regrets, Independent of Utility Simulation

There are any number of ways one can model election candidates and voters. One method of simulating elections, which I'm using, is to take some model of candidates and voters and use that to generate a table of "utilities" for each candidate and each voter:

|         | Candidate 1  | Candidate 2  | Candidate 3  | ...
| ------- | ------------ | ------------ | -------------| ---
| Voter 1 | Utility(1,1) | Utility(1,2) | Utility(1,3) | ...
| Voter 2 | Utility(2,1) | Utility(2,2) | Utility(2,3) | ...
| ...     | ...          | ...          | ...          | ...
| Totals  | Σₙ(U(n,1))   | Σₙ(U(n,2))   | Σₙ(U(n,3))   | ...

These utility scores are then used to determine how any given voter will cast their ballot. The totals are used to compute Bayesian Regret. The hypothetical "best" candidate (by one definition anyway) is the one with the highest total utility scores among all voters.

Different models of candidates and voters will produce very different distributions of utilities. In turn, these produce very different scores for simulated voting methods. At the moment I'm looking at regrets as a voting metric. It's not the only thing to look at, but I feel it's a good start.

It would be nice to characterize the difference between voting methods without having to make too many excuses about the various ways you have modeled how voters and candidates are generated, and how their internal scoring system is mocked-up.

## Common Metrics

So far I have explored, a little bit, the idea of working with the total utilities of each candidate and also the covariance matrix of the candidates. To help add consistency I've sorted the candidates in order of decreasing net utility.

Here's an example from a single simulated election with five candidates:

|                   | Cnd 1 | Cnd 2 | Cnd 3 | Cnd 4 | Cnd 5
| --- | --- | --- | --- | --- | ---
| Normalized regret | 0 |  0.309 | 0.515 |  1.923 | 2.252
| Covar, Cnd 1 | 0.947833
| Cnd 2 | 0.350365 |   0.575834
| Cnd 3 | 0.713708 |   0.514357 |   0.690177
| Cnd 4 | 0.561948 |   0.541616 |   0.616816 |   0.622039
| Cnd 5 | 0.701515 |   0.446231 |   0.638793 |   0.627623 |   0.744181

So this characterizes a simulated election with, in the case of 5 candidates, 19 numbers. Okay that's inconveniently many, but it's a start. I had hoped these might resolve different regions better than they actually do, but I'm still exploring the idea and I don't think it's worthless.

## Distributions

Here are some results from simulated elections with 4 candidates. I plot distributions, for plurality elections, of these 13 metrics. I ran 2000 simulated elections, with randomly-drawn candidates and citizens for each one. I split the results into two groups: Those where the highest-net-utility candidate was chosen (zero regret / "optimal"), and those where that candate was not elected (non-zero regret or "suboptimal"). I normalize the two groups and histogram the 13 metrics.

![Histograms...](https://github.com/tcawlfield/vote-sim/raw/master/results/try6_2dob4.png)

![More histograms](https://github.com/tcawlfield/vote-sim/raw/master/results/try6_2dob4c.png)