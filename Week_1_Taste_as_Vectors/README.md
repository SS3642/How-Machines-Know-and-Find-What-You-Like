# Week 1: Taste as Vectors

## Concepts

- pandas basics
- vectors and the dot product
- Euclidean distance vs cosine similarity
- popularity baseline
- user-user collaborative filtering

## Start here

Open [`reading.html`](reading.html), "Similarity is everything". It covers the story, the worked numbers, a playground and the starter code. To view it as a web page, use the [live version](https://ss3642.github.io/How-Machines-Know-and-Find-What-You-Like/Week_1_Taste_as_Vectors/reading.html), or download the file and open it in your browser.

## Watch and read (about 3 hours)

| Resource | Time | Notes |
|---|---|---|
| [3Blue1Brown, Essence of Linear Algebra, ch. 1: Vectors](https://www.3blue1brown.com/lessons/vectors) | 10 min | Different ways to think about a vector |
| [3Blue1Brown, ch. 9: Dot products and duality](https://www.3blue1brown.com/lessons/dot-products) | 14 min | Focus on the first half (dot product as projection); duality is optional |
| [Kaggle Learn: Pandas](https://www.kaggle.com/learn/pandas) | 2 to 3 h | Lessons 1 to 4; lesson 4 (grouping) is needed for the popularity recommender |
| [Google, Recommendation systems overview](https://developers.google.com/machine-learning/recommendation/overview/types) | 15 min | The big picture of a recommender |
| [Google, Candidate generation overview](https://developers.google.com/machine-learning/recommendation/overview/candidate-generation) | 15 min | Cosine vs dot product vs distance can rank items differently, the same lesson as Zoya |

## Assignment (about 3 to 4 hours)

[Open `week1_assignment.ipynb` in Colab](https://colab.research.google.com/github/SS3642/How-Machines-Know-and-Find-What-You-Like/blob/main/Week_1_Taste_as_Vectors/week1_assignment.ipynb). Read step 7 of the reading page ("Real data") before Parts 4 to 6.

| Part | Content |
|---|---|
| 0 | Download MovieLens and two helpers (`find_movie`, `with_titles`) |
| 1 | Explore the data: counts, most-rated movies, sparsity, rating histogram |
| 2 | Recommender A: popularity with a minimum number of ratings |
| 3 | `euclidean` and `cosine`, written with `np.dot` and `np.sqrt` only |
| 4 | The user x movie grid |
| 5 | Similarity to every user at once, and the top k neighbours |
| 6 | Recommender B: `predict` and `recommend` (user-user collaborative filtering), and the effect of k |
| 7 | Rate 10 movies yourself and get your own recommendations |
| 8 | Four short answers |

Dataset: [MovieLens, small](https://grouplens.org/datasets/movielens/latest/) (100,836 ratings, 610 users). The notebook downloads it.

## Code familiarity

No restrictions on AI usage, and zero tolerance for code unfamiliarity: every line you submit must be understood by you and reproducible by you without any help.

## Submit

Push the completed notebook to the `week1/` folder of your project repository.
