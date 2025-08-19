# KRAG-QA: Knowledge Graph & Retrieval-Augmented Generation Question Answering System

## Project Overview
    KRAG-QA is a custom Question Answering (QA) system designed to provide highly accurate answers to natural language queries, particularly for story-based questions. By integrating a Retrieval-Augmented Generation (RAG) pipeline with a knowledge graph built from extracted entities, the system can leverage both structured and unstructured data to form comprehensive and contextually relevant responses.

## Features
    Hybrid QA Approach: Combines the power of large language models (LLMs) via a RAG pipeline with the precision of a knowledge graph for enhanced accuracy.

    Advanced Entity Extraction: Uses spaCy to identify and extract key entities from text, which are then used to populate the knowledge graph.

    Graph-Based Knowledge Retrieval: Leverages Neo4j as a graph database to store relationships between entities, enabling the system to retrieve highly relevant context for query answering.

    High Accuracy: Improved response accuracy by over 96% on story-based queries by grounding answers in a structured knowledge base.

## Technologies Used
    Python: The primary programming language for the entire system.

    Transformers: Utilized for the RAG pipeline to generate human-like responses.

    spaCy: A powerful library for Natural Language Processing (NLP), used for efficient entity extraction.

    Neo4j: A native graph database that stores and manages the knowledge graph, providing fast traversal and retrieval of interconnected data.

## How It Works
    The system follows a two-stage process:

    Retrieval: Given a user query, the system first identifies key entities using spaCy. It then queries the Neo4j knowledge graph to retrieve relevant facts and relationships. Concurrently, it uses the RAG pipeline to find relevant text passages from a corpus.

    Generation: The retrieved facts and text passages are combined and provided to the LLM. The LLM then generates a final, coherent answer that is grounded in the retrieved information, ensuring high accuracy and relevancy.
