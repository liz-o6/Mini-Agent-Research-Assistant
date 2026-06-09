# Multi-Agent Research Assistant

A simple multi-agent research assistant built with LangGraph, OpenAI API, and FAISS vector search.

This project is based on and improved from the following tutorial:

https://www.youtube.com/watch?v=mRkLvqFMkyI&t=607s

## Graph Design in Langgraph

Entry Node: Accept user question into state

Router Node: Decide which path or agents to call

Research -> Summarize -> Write as sequential nodes

End Node: Return final answer and sources

## State Structure for the Capstone

Question fiels(user_query) ->

List of retrieved chunks and their sources ->

Intermediate summaries from the summarizer agent ->

Final answer text and any metadata(e.g., citations)

## Tools and Data Sources

Vector database(FAISS or Chroma) for document retrieval

Embedding model from sentence-transformers

Local files as the knowledge base (PDFs, notes, etc.)

## End-to-End Run-Through

User asks a question in a specific domain (e.g., pets or finace) 

-> Graph retrieves relevant chunks via the research agent

-> Summarizer condenses content into key points

-> Writer agent produces a clear, user-facing answer

## Extending the Project

Add more specialized agents (e.g., fact-checker, citation generator)

Introduce better routing or intent classification

Swap in stronger LLMs or more advanced retrieval techniques

## Key Takeaways

LangGraph helps structure complex LLM workflows as graphs

State, braching, and tools enable multi-agent systems

This capstone can be reused as a template for real peojects

## Setup

pip install -r requirements.txt

Set your OpenAI API key: export OPENAI_API_KEY=your_api_key