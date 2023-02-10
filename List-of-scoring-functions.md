# List of different scoring function for Link Prediction Tasks
This document aims to provide a thorough, but not necessarily complete, overview over possible scoring function for link prediction in knowledge graphs.

A scoring function f(h,r,t) estimates the plausability of a fact (h,r,t) in a knowledge graph.

Performance metrics for link prediction include the Mean Reciprocal Rank (MRR), Mean Rank (MR) and Hits@N.

- Mean Reciprocal Rank: This is the average of the reciprocal ranks of the results, from any process that produces a list of possible responses to a sample of queries Q, ordered by probability of correctness.
- Mean Rank: Average of all Ranks for all sampels.
- Hits@N: Counts how many positive triples are ranked in the top-N positions against a bunch of synthetic negatives, using the embedding model

 [//]: https://stackoverflow.com/questions/58796367/how-is-hitsk-calculated-and-what-does-it-mean-in-the-context-of-link-prediction

It is important to note, that the scoring function is used together with a method for obtaining entitity and relation embeddings.

Our list:
1. Unstructured
2. RESCAL
3. SE
4. SME (linear, bilinear)
5. LFM
6. TransE
7. DistMult
8. ConvE
9. ComplEx
10. R-GCN
11. KBGAN
12. ConvKB
13. SACN
14. HypER
15. RotatE
16. ConvR
17. VR-GCN

# Unstructured
Basically the same as TransE, but without translations and all data is considered mono-relational.

# RESCAL
This model takes the structure of relational data ito account and bases on collective matrix factorization. Data is modelled with triplets $(subject, predicate, object)$, inside a three-way tensor $X$ and each slice $X_k$ is factorized with $X_k = AR_k A^T$ for $k=1,...,m$. $A$ contains the latent-component representatin of the entities in the domain and $R_k$ models the interactions of these components in the $k$-th predicate.

# Structured Embeddings (SE)
This model uses a $d$-dimensional vector space to assign each entity in the domain a vector $E_i \in \mathbb{R}^d$. With this each relation type is assigned a similarity value with the similarity function $S_k(E_i,E_j)$.

# Semantic Matching Energy [SME (linear, bilinear)]
Based on the approach of structured embedding, this approach assigns each triplet $(h,r,t)$ a *semantic matching energy* value. This value is computed by a parametrized function $\Epsilon$, where each symbol is mapped to their embedding and then combined in a structural fashion.

# Latent factor model (LFM)
Same vector space approach as SE and SME, but uses matrices isntead of vectors as entity representation. It was proposed for relationsship prediction and executed on natural language dataset to predict verbs between subject and object.

# TransE
Given a training set S of triplets $(h, r, t)$, with $h,t$ being entities and $r$ a relation, this model bases on the idea that roughly $h+r=t$ holds true if $(h,r,t)$ holds, and $h+r$ should be far away otherwise. This comes form the idea that $t$ should be a nearest neighbor of $h+r$. The $r$-labeled embeddings correspond to a translation of the emebddings.

# DistMult
//TODO

# ConvE
//TODO