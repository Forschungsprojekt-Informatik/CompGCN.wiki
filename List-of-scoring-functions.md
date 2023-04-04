# List of different scoring function for Link Prediction Tasks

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
18. CTKGC

[List of multiple scoring functions](https://github.com/xinguoxia/KGE)
[Python implementation of a few functions](https://github.com/thunlp/OpenKE/tree/OpenKE-PyTorch/openke/module/model)

# Unstructured
Basically the same as TransE, but without translations and all data is considered mono-relational.
* Pros: Simple and easy to implement
* Cons: Does not capture the semantics of relations

# RESCAL
This model takes the structure of relational data ito account and bases on collective matrix factorization. Data is modelled with triplets $(subject, predicate, object)$, inside a three-way tensor $X$ and each slice $X_k$ is factorized with $X_k = AR_k A^T$ for $k=1,...,m$. $A$ contains the latent-component representatin of the entities in the domain and $R_k$ models the interactions of these components in the $k$-th predicate. [Paper](https://icml.cc/2011/papers/438_icmlpaper.pdf) [Code](https://github.com/thunlp/OpenKE/blob/OpenKE-PyTorch/openke/module/model/RESCAL.py)

# Structured Embeddings (SE)
This model uses a $d$-dimensional vector space to assign each entity in the domain a vector $E_i \in \mathbb{R}^d$. With this each relation type is assigned a similarity value with the similarity function $S_k(E_i,E_j)$. 
Paper: Learning Structured Embeddings of Knowledge Bases". AAAI 2011. 

# Semantic Matching Energy [SME (linear, bilinear)]
Based on the approach of structured embedding, this approach assigns each triplet $(h,r,t)$ a *semantic matching energy* value. This value is computed by a parametrized function $\Epsilon$, where each symbol is mapped to their embedding and then combined in a structural fashion. 

# Latent factor model (LFM)
Same vector space approach as SE and SME, but uses matrices isntead of vectors as entity representation. It was proposed for relationsship prediction and executed on natural language dataset to predict verbs between subject and object. [Paper](https://proceedings.neurips.cc/paper/2012/file/0a1bf96b7165e962e90cb14648c9462d-Paper.pdf)

# TransE
Given a training set S of triplets $(h, r, t)$, with $h,t$ being entities and $r$ a relation, this model bases on the idea that roughly $h+r=t$ holds true if $(h,r,t)$ holds, and $h+r$ should be far away otherwise. This comes form the idea that $t$ should be a nearest neighbor of $h+r$. The $r$-labeled embeddings correspond to a translation of the emebddings. [Paper](https://proceedings.neurips.cc/paper/2013/file/1cecc7a77928ca8133fa24680a88d2f9-Paper.pdf) [Code](https://github.com/thunlp/OpenKE/blob/OpenKE-PyTorch/openke/module/model/TransE.py)
* Pros: Efficient and effective in capturing one-to-one relations
* Cons: Does not perform well for one-to-many or many-to-one relations, and can suffer from overfitting

# DistMult
//TODO
* Pros: Efficient and effective in capturing the semantics of relations, and can handle one-to-many and many-to-one relations
* Cons: Cannot handle compositional relations, and can suffer from overfitting

# ConvE
//TODO
* Pros: Effective in capturing compositional relations, and can handle multiple relations between entities
* Cons: Computationally expensive, and requires pre-training of a convolutional neural network

# ComplEx
[Code[(https://github.com/thunlp/OpenKE/blob/OpenKE-PyTorch/openke/module/model/ComplEx.py)

# R-GCN

# KBGAN

# ConvKB
[Paper](https://aclanthology.org/N18-2053.pdf)
[Code](https://github.com/daiquocnguyen/ConvKB)
* Pros: More computationally efficient than ConvE, and can handle large-scale knowledge graphs
* Cons: Does not perform well for relations with more than two entities, and is sensitive to the quality of the input data

# SACN

# HypER

# RotatE

# ConvR

# VR-GCN

# CTKGC
[Paper](https://link.springer.com/article/10.1007/s10489-021-02438-8)
[code](https://github.com/mrweiqk/CTKGC)
The scoring Function works by:
1. Build the Entity-relation matrix by multiplying sub_emb.transpose(1.0) and rel_emb
2. Then we perform a Convolution on Entity-relation matrix
3. We Aggregate all the obtained feature,
4. Convert the above feature maps to a 1D Vector
5. We project our 1D vector onto a candidate objects to obtain the predicted object embedding
	1. We do 5. for all our entities (candidate objects)
6. Use the sigmoid function to calculate the score of the object embedding
* Pros: Can handle multiple relations between entities, and can capture the semantics of relations
* Cons: Computationally expensive, and requires pre-training of a knowledge graph convolutional network
		