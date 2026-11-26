# Local LLM Inference with Ollama

## Overview

This repository contains a hands-on learning exercise focused on running and interacting with Large Language Models (LLMs) locally using **Ollama**.

The project was developed as part of my self-study while reading *An Illustrated Guide to AI Agents*. The goal was to gain practical experience with local LLM deployment, model interaction, and sending API requests to language models.

## Objectives

- Set up Ollama as a local LLM runtime.
- Install and run language models locally.
- Understand how to structure chat completion requests.
- Interact with LLMs through the Ollama API.
- Extract and process model-generated responses using Python.

## Models

The notebook demonstrates interaction with the following models:

- Gemma 3 (12B)
- Gemma 4 (E4B)

## Technologies Used

- Python
- Ollama
- JSON
- Python `urllib`
- Large Language Models (LLMs)

## Implementation

The notebook covers the following steps:

1. Installing and configuring Ollama.
2. Starting the Ollama server.
3. Downloading the required language models.
4. Preparing chat completion requests using JSON.
5. Sending HTTP requests to the local Ollama API.
6. Receiving and parsing model responses.
7. Extracting generated text from API responses.

The implementation uses Ollama's OpenAI-compatible Chat Completions endpoint:

`http://localhost:11434/v1/chat/completions`

## Learning Context

This is an individual learning exercise developed through hands-on experimentation while studying AI Agents and the underlying technologies behind LLM-based applications.

The purpose of this repository is to document my learning process, explore local model inference, and build a practical foundation for working with LLMs and AI agent systems.

## Project Status

This repository is part of an ongoing learning journey. The implementation is experimental and may be extended with additional models, API interactions, and more advanced LLM-based workflows as my understanding develops.
