# Danila Lyulya

AI engineer. I build LLM systems and then measure them.

Most of the past year went into one production service: a retrieval layer with BM25 and dense vectors fused by Reciprocal Rank Fusion and reranked by a cross-encoder, seven agents across four crews on top of it, and the evaluation harness the whole thing was tuned against. The measurement half is the part I care about. It is also where I learned that the usual proxies leak: gains in NDCG@10 did not reliably produce better answers, and sometimes moved against them, because a position-weighted ranking metric assumes a human reading down a list while the model reads the whole retrieved set at once.

I also delivered a multi-agent research pipeline on contract. That work is under NDA, so the public version here is rebuilt from scratch on synthetic data.

MSc in Applied Mathematics and Computer Science, MIPT. Moscow, open to relocation.

Python, FastAPI, PostgreSQL, Docker, ChromaDB, CrewAI, LangGraph, Langfuse, n8n

daniel.lyulya@gmail.com · [LinkedIn](https://www.linkedin.com/in/daniel-lyulya)
