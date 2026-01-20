# Explainable-AI-Diagram-Generator
Implemented a diffusion-based generative framework with LoRA fine-tuning to generate interpretable hand-drawn diagrams for educational use.

1. Project Overview
    This project presents an Explainable Generative AI framework that generates hand-drawn–style educational and technical diagrams from natural language prompts while also explaining how and why the model produced each part of the diagram.  
    Unlike traditional diffusion-based image generators that behave as black boxes, this system integrates explainability mechanisms to provide human-readable insights into the generation process, making it suitable for educational AI, diagrammatic reasoning, and research-oriented applications.

2. Objectives
  Generate hand-drawn-style diagrams (flowcharts, system diagrams, networks, circuits) from text prompts
  Introduce explainability into diffusion models by analyzing attention mechanisms
  Enable domain-specific customization using LoRA (Low-Rank Adaptation)
  Provide both visual output and natural-language explanations of model reasoning
Key Features

✏️ Diagram-Focused Generation
Produces clean, structured, black-and-white hand-drawn diagrams optimized for educational and technical use.
🧠 Explainable AI Layer
Extracts and analyzes cross-attention maps from diffusion models to explain which prompt tokens influenced different parts of the image.
🧩 LoRA Fine-Tuning
Supports lightweight fine-tuning on custom diagram datasets, enabling style and domain adaptation with minimal compute.
🌐 Interactive Web Interface
Simple UI built with Gradio to input prompts, view generated diagrams, and read explanations.
🏗️ System Architecture

The system follows a modular architecture:
  User Prompt Input via Web UI
  Prompt Pre-processing for diagram-oriented generation
  Diffusion Model (Stable Diffusion / SD-Turbo) generates the image
  Attention Hook System captures cross-attention maps
  Explainability Engine interprets attention data
  Post-processing enhances diagram clarity
  Final Output: diagram + textual explanation

🧰 Tech Stack
Programming Language: Python 3.10
Generative Models: Stable Diffusion / SD-Turbo (diffusers)
Explainability: Custom attention-map extraction from UNet cross-attention layers
Fine-Tuning: LoRA using PEFT (Parameter-Efficient Fine-Tuning)
Backend: FastAPI
Frontend: Gradio
Libraries: PyTorch, Transformers, Diffusers, PEFT, OpenCV, Pillow
Hardware: NVIDIA RTX 3050 (6 GB VRAM)

🧠 Explainability Approach
The explainability module works by:
Capturing cross-attention tensors during the diffusion process
Mapping attention weights to input prompt tokens
Identifying the most influential tokens (e.g., user, server, arrow)
Generating natural-language reasoning describing layout decisions and connections
This allows the system to explain diagram structure instead of only producing images.

🧪 LoRA Fine-Tuning
Uses small datasets (30–100 diagram images with captions)
Trains lightweight LoRA adapters instead of full model weights
Enables fast customization for specific diagram styles or domains
LoRA weights are merged dynamically during inference

📌 Use Cases
Educational diagram generation
Explainable creative AI research
AI-assisted teaching tools
Technical documentation automation
Diagrammatic reasoning studies

🚀 Future Enhancements
Visual attention heatmaps over generated diagrams
Vectorized symbol correction and label enhancement
Cloud deployment for public access
Multi-modal explainability with SHAP / Captum
Research paper extension on explainable diffusion models

🧠 Summary
    This project bridges the gap between creative generative AI and interpretable machine learning by combining diffusion models, attention-based explainability, and efficient fine-tuning techniques. It demonstrates how modern generative systems can be made transparent, controllable, and domain-aware, especially for structured outputs like diagrams.
