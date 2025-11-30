"Top-K retrieval means finding the K most relevant items from a larger set. In semantic search or RAG, we start by converting documents and the query into embeddings. Then we compute a similarity score — usually cosine similarity — between the query vector and each document vector.

Once we have all the similarity scores, we sort them or use a heap to efficiently pick the top K highest-scoring documents. These are the most semantically relevant items. The complexity is O(n log K) with a heap or O(n log n) with sorting.

In simple terms: Top-K retrieval takes your similarity scores and returns the best K matches, which is exactly what powers intelligent search and RAG retrieval."