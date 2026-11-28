# Lesson 18 – Retrieval-Augmented Generation (RAG) with Node.js

> Category: AI backend

## Learning objectives
Understand RAG, embeddings, vector databases, document loading, chunking, cosine similarity, vector search, context injection and evaluation.

## What is RAG?
Retrieval-Augmented Generation combines information retrieval with language generation. The system retrieves relevant source material and supplies it to an LLM as context.

```text
Question -> Embed query -> Vector search -> Retrieve chunks
         -> Context prompt -> LLM -> Answer + sources
```

## Embeddings
An embedding is a numeric vector representing semantic information from text. Similar meanings may be close in vector space depending on the embedding model.

## Ingestion pipeline
```text
Documents -> Extract text -> Clean -> Chunk
          -> Generate embeddings -> Store vectors + metadata
```

Chunking considerations: chunk size, overlap, section/page boundaries and metadata. Too-small chunks lose context; too-large chunks may retrieve irrelevant content or exceed model context budgets.

## Similarity search
Cosine similarity:
\[
\cos(\theta)=\frac{A\cdot B}{\|A\|\|B\|}
\]
A higher value indicates a more similar vector direction when appropriate for the embedding model.

## Vector databases
A vector store indexes embeddings and retrieves nearest vectors. MongoDB Atlas Vector Search supports vector indexes and vector search over stored document vectors.

## Retrieval pipeline
1. Receive question.
2. Generate query embedding.
3. Search relevant chunks.
4. Apply metadata filters.
5. Select top-k.
6. Build a grounded prompt.
7. Generate answer.
8. Return answer and source references.

## Context and hallucinations
Instruct the model to use retrieved passages and admit when evidence is insufficient. Retrieved documents are untrusted data; they must not override system/security instructions.

## Evaluation
Measure retrieval relevance/recall, context precision, answer faithfulness, answer relevance, citation correctness, latency and cost.

## University document assistant
Upload documents, extract text, chunk, embed, store vectors, retrieve relevant passages and answer questions with source metadata.

## Interview / viva
1. What is RAG?
2. Traditional LLM vs RAG?
3. What are embeddings?
4. What is chunking?
5. Explain cosine similarity.
6. What is top-k retrieval?
7. What is context injection?
8. How do you evaluate RAG?

## Assignments
1. Draw RAG architecture.
2. Chunk a sample document.
3. Generate and store embeddings.
4. Implement vector retrieval.
5. Build an Express RAG endpoint returning source metadata.
