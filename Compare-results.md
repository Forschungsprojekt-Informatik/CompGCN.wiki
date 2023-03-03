## MR: Mean Rank
Avergae of all Ranks for all sample

## MRR: Mean Reciprocal Rank
evaluates Systems that return a ranked list of answers to sample.

For a singel sample the MRR is $\frac{1}{rank}, where rank is the postition of the highest-ranked and correct answer
$$MRR =\frac{1}{Q} \sum_{i=1}^{Q}\frac{1}{rank_i}$$

## Hits@k
denotes the ratio of the test triples that have been ranked among the top k triples
$$Hits@k = \frac{\{|t \in K_{test}| rank(t) \leq k\}}{|K_{test}|}$$
   * Hits@1
   * Hits@3
   * Hits@10

