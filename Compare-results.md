## MR: Mean Rank
Mean Rank of the highest vaild triple in a sample(h,t), lower is better

is cacluated by:
- for each sample (t,r), the rank of the higest ranked vaild triple (t,r,h) is calculated
- calculate the sum of all the ${rank_i}$ for each sample_i
- divide by the amount of samples
$$MR =\frac{1}{Q} \sum_{i=1}^{Q}rank_i$$
Q = Amount of Samples


## MRR: Mean Reciprocal Rank
Mean Reciprocal Rank of the highest vaild triple in a samole(h,t) high is better

is calculated by:
- for each sample (t,r), the rank of the higest ranked vaild triple (t,r,h) is calculated
- calculate the sum of all the $\frac{1}{rank_i}$ for each sample_i
- divide by the amount of samples

$$MRR =\frac{1}{Q} \sum_{i=1}^{Q}\frac{1}{rank_i}$$
Q = Amount of Samples 

## Hits@k
How many vaild triples are ranked in the top-k positions, high is better

is calculated by:
- fore each sample (t,r), the rank of the higest vaild triple (t,r,h) is calculated
- the caclulate the amount of vaild triples beeing in the 1,...,k rank
- divide by the amount of samples
$$Hits@k = \frac{|\\{t \in samples| rank_t \leq k\\}|}{Q}$$
Q = Amount of Samples
Popular values of k are   
   * Hits@1
   * Hits@3
   * Hits@10

