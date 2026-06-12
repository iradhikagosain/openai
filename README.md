# Groq API Experiments and Personal Assistant

This project explores the integration of the Groq API using Python and the OpenAI-compatible SDK. The goal was to understand how Groq models can be used for conversational AI, task automation, and multimodal capabilities.

## Features Implemented

* Configured and authenticated Groq API using Python.
* Generated text responses using Llama models hosted on Groq.
* Built a simple Personal Assistant class capable of answering user queries.
* Implemented email summarization functionality using prompt engineering.
* Explored system and user role-based prompting.
* Tested multimodal (vision) capabilities with image inputs using Llama 4 models.
* Handled API errors including authentication issues, invalid requests, model compatibility issues, and image retrieval errors.
* Compared OpenAI API syntax with Groq's OpenAI-compatible interface.
* Learned the differences between text-only and vision-capable models.

## Technologies Used

* Python
* Groq API
* OpenAI Python SDK
* Llama 3.3 70B Versatile
* Llama 4 Scout Multimodal Model

## Key Learnings

* Groq provides an OpenAI-compatible API, making migration straightforward.
* Text generation works through chat completions.
* Vision models can analyze images but require accessible image URLs or Base64-encoded images.
* Groq focuses on fast inference for language and multimodal models but does not support image generation.

This project served as a hands-on introduction to building AI-powered applications with Groq and understanding real-world API integration challenges.
