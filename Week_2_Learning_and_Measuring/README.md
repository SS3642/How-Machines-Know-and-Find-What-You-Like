# Week 2: Learning and Measuring

## Concepts

- mean-centring
- item-item collaborative filtering
- train/test split, RMSE, precision@10
- matrix factorisation as hidden taste features
- gradient descent and stochastic gradient descent
- overfitting and regularisation
- cold start

## Start here

Open [`reading.html`](reading.html), "Learning and measuring". It continues the hostel story from Week 1 and has a taste map and a gradient descent demo to play with. To view it as a web page, use the [live version](https://ss3642.github.io/How-Machines-Know-and-Find-What-You-Like/Week_2_Learning_and_Measuring/reading.html), or download the file and open it in your browser.

## Watch and read (about 2 to 3 hours)

| Resource | Time | Notes |
|---|---|---|
| [StatQuest: Gradient Descent, Step-by-Step](https://www.youtube.com/watch?v=sDv4f4s2SB8) | 24 min | The idea behind training almost every ML model |
| [StatQuest: Stochastic Gradient Descent](https://www.youtube.com/watch?v=vMh0zPT0tLI) | 11 min | One example at a time, which is how our matrix factorisation trains |
| [Google, Collaborative filtering basics](https://developers.google.com/machine-learning/recommendation/collaborative/basics) | 15 min | Users and movies as points in the same space |
| [Google, Matrix factorization](https://developers.google.com/machine-learning/recommendation/collaborative/matrix) | 20 min | The same model as Part 6 of the notebook; the WALS section is optional |
| [Mining of Massive Datasets](http://www.mmds.org/), chapter 9 | Optional | The textbook treatment of everything this week |

## Assignment (about 3 to 4 hours)

[Open `week2_assignment.ipynb` in Colab](https://colab.research.google.com/github/SS3642/How-Machines-Know-and-Find-What-You-Like/blob/main/Week_2_Learning_and_Measuring/week2_assignment.ipynb). Read tab 8 of the reading page ("Real data") first.

| Part | Content |
|---|---|
| 0 | Data, a fixed train/test split, the user x movie grid as NumPy arrays (given) |
| 1 | `rmse` and `precision_at_k`, and the leaderboard helper (given) |
| 2 | Baselines: global mean and popularity |
| 3 | Mean-centring |
| 4 | User-user collaborative filtering, mean-centred |
| 5 | Item-item collaborative filtering, and "movies like Toy Story" |
| 6 | Matrix factorisation trained with SGD, and an overfitting experiment |
| 7 | What the hidden factors capture |
| 8 | The leaderboard and five short answers |

Dataset: [MovieLens, small](https://grouplens.org/datasets/movielens/latest/), movies with at least 10 ratings. The notebook downloads it. Everything is written in NumPy; no extra libraries are needed.

## Code familiarity

No restrictions on AI usage, and zero tolerance for code unfamiliarity: every line you submit must be understood by you and reproducible by you without any help.

## Submit

Push the completed notebook to the `week2/` folder of your project repository.
