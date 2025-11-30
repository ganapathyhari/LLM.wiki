# Good Problem Framing

*     “Improve our document search.”

*     “Replace keyword search with semantic search.”

*     “Given logs / pages / comments, build a ranking function.”

*     “Build a simple semantic index.”


# Token → Embedding → Similarity

  The core pipeline looks like this:

****Tokenization**** – break text into tokens

This is how LLMs interpret meaning at the subword level.

****Embedding Generation**** – map tokens or full documents into high-dimensional vectors

A ****vector**** captures meaning, not just keywords.

****Similarity Search**** – instead of exact word matching, we compare semantics

****Cosine similarity ****is the simplest, most widely used metric.

****Ranking / Top-K retrieval ****– return documents sorted by semantic closeness

This outperforms keyword search, especially when synonyms or paraphrasing are involved.”


# Good Targetted Outcome

    More relevant ranking?

   Semantic understanding?

    Personalization?

    Or just improving lexical search accuracy?”

