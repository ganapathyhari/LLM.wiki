"Cosine similarity measures how close two vectors are by comparing the angle between them, not their absolute magnitude. In text or LLM systems, each document or query is converted into an embedding — a high-dimensional vector that captures semantic meaning.

If two embeddings point in the same direction, the cosine similarity is close to 1. If they are unrelated, it is close to 0. Opposite direction gives -1. This makes it ideal for semantic search because it captures meaning even when the exact words differ.

The computation is straightforward: dot product divided by the product of their magnitudes. By adding defensive checks for empty vectors or zero-norm vectors to avoid divide-by-zero errors. It's O(d) to compute for vectors of dimension d.

In short: embeddings give you meaning, cosine similarity gives you closeness of meaning, and that’s why it’s the foundation of semantic search and RAG retrieval.”