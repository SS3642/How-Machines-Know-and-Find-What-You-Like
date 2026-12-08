# Final Project: A Chat-Based Recommender

## Pipeline

1. Embed the user's message.
2. Retrieve the top ~20 items by cosine similarity on item embeddings.
3. Re-score them with your collaborative filtering or matrix factorisation scores.
4. Put the top 5 to 10 items, with descriptions and ratings, into a prompt (RAG).
5. The LLM picks the best 3, respects the constraints and explains each pick.
6. Show the result in a Streamlit chat app.

## Domains
Same pipeline, your choice of data: movies, books (goodbooks-10k), recipes (Food.com), IITB electives, news (MIND) or playlists.

