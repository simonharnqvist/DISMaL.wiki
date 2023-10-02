## About DISMaL
`DISMaL` (**D**emographic **I**nference under the **S**tructured Coalescent using **Ma**ximum **L**ikelihood estimation) is a Python package for inferring demographic parameters of two demes. Specifically, `DISMaL` can infer gene flow (rate, direction, and start/end times), as well as population sizes and split time.

`DISMaL` is an implementation of the Generalised Isolation-with-Migration (GIM) model of Costa & Wilkinson-Herbots (2021); please ensure to cite their paper if you use `DISMaL` in a publication. 

**References**

Costa RJ, Wilkinson-Herbots H (2021). "Inference of gene flow in the process of speciation: Efficient maximum-likelihood implementation of a generalised isolation-with-migration model". Theoretical Population Biology 140:1-15. [https://doi.org/10.1016/j.tpb.2021.03.001](https://doi.org/10.1016/j.tpb.2021.03.001)

## How DISMaL works
This section is intended to give a brief and conceptual overview as to how `DISMaL` makes inferences. For further details, see the publication above. For instructions on how to use `DISMaL`, see the other pages in this Wiki.

### Divergence as a Markov process
In the GIM framework, the history of two demes with a common ancestral deme is thought of as a [Markov chain](https://en.wikipedia.org/wiki/Markov_chain) of pairs of genomic blocks (loci/haplotypes) that align to each other. At any given time, a pair of blocks will be in one of four states with respect to one another:
1. Both blocks are in deme 1, or
2. Both blocks are in deme 2, or
3. One block is in deme 1 and the other in deme 2, or
4. The two blocks have coalesced

Backwards-in-time, all block pairs move from one state to another until they eventually reach state 4. There is a rate of movement from each step to another; for instance: 
* The rate of moving from state 1 (both blocks in deme 1) to state 4 (blocks have coalesced) is simply the rate of coalescence, i.e. the inverse of the population size. 
* The rate of moving from state 1 (both blocks in deme 1) to state 3 (one block in each deme) is equal to the rate of migration from deme 1 to deme 2.
* The rate of moving from state 1 (both blocks in deme 1) to state 2 (both blocks in deme 2) is zero, because we don't allow two blocks to move at once.
* The rate of staying in state 1 is the sum of the rate of **not** coalescing and the rate of **not** moving into state 3.

And so on.

We can describe a transition rate matrix (`dismal.markov_matrices.TransitionRateMatrix`), known as Q in the literature, that reflects the rates of movement between all four states. Through mathematical magic (for the curious, see [Komolgorov equations](https://en.wikipedia.org/wiki/Kolmogorov_equations)), we can convert this matrix of rates to one that describes the probability of moving between states. This is known as a stochastic matrix (`dismal.markov_matrices.StochasticMatrix`).

All that is required to write down these matrices is a set of values for the migration rates and population sizes - these matrices do not directly depend on genetic data. The primary purpose of constructing these matrices is that they allow us to model the probability distribution of coalescence times of block pairs.

### Segregating sites
Of course, what we actually want to find out in the first instance is the likelihood of that parameter set given our data. The data in the GIM framework is the distribution of nucleotide differences between blocks (segregating sites). The sampling scheme reflects the states above, i.e. to count segregating sites in state 1, we sample pairs of blocks within deme 1 and count the number of nucleotide differences between the blocks in the pair.

Sampling this way results in three arrays, s1, s2, and s3, where each array represents a sampling state. Each element of each array represents the number of segregating sites within a block pair. 

### Calculating likelihoods
At this point, we have the counts of segregating sites per state, and we can formulate a demographic model for any parameter set by using the matrix approach above. The parameter inference itself consists of finding parameters that, given the data, has the maximum likelihood. For each (unique) count of segregating sites, we want to calculate the probability of seeing that number of segregating sites in the state it was found in. Computing this across all block pairs, and multiplying the probabilities, we obtain a composite likelihood of the parameter estimates. 

Costa & Wilkinson-Herbots (2021) used a eigendecomposition to formulate an analytical expression for the likelihood; the detail is beyond the scope of this introduction. However, a simplified explanation that does not rely on too much linear algebra is that they broke the matrices down into individual components, and effectively multiplied each of those parts with the probability of accumulating the observed number of mutations.


