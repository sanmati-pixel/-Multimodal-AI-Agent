# -Multimodal-AI-Agent
# 🤖 Multimodal AI Agent
### Voice + Image + Text → Retrieval-Augmented LLM Response

# IN DEVELOPMENT
> **Status: 🚧 In Active Development**  
> Building an end-to-end multimodal AI agent that accepts voice, image, and text inputs — unified through a RAG pipeline for context-aware, grounded LLM responses.

---

## What It Does

Most AI chatbots only understand text. This agent understands **three input modalities**:

| Input | How It's Handled |
|-------|-----------------|
| 🎙️ Voice | Transcribed to text via OpenAI Whisper |
| 🖼️ Image | Encoded into embeddings via CLIP / LLaVA |
| 📝 Text | Chunked, embedded, and indexed directly |

All three are routed through a **unified FAISS vector store** and retrieved as context for an LLM to generate grounded, source-anchored responses.

---

## Architecture

```
User Input (Voice / Image / Text)
          │
          ▼
┌─────────────────────────────┐
│       Input Router          │
│  Voice → Whisper STT        │
│  Image → Vision Encoder     │
│  Text  → Text Chunker       │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│    Embedding Pipeline       │
│  MiniLM (text embeddings)   │
│  CLIP/LLaVA (img embeddings)│
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   FAISS Vector Store        │
│   Unified cross-modal index │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   LangChain Agent           │
│   Retrieval + Reasoning     │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   Flask REST API            │
│   POST /api/query           │
└────────────┬────────────────┘
             │
             ▼
┌─────────────────────────────┐
│   React Frontend            │
│   Voice recorder + Image    │
│   upload + Chat interface   │
└─────────────────────────────┘
```

---

## Tech Stack

**AI / ML**
- [OpenAI Whisper](https://github.com/openai/whisper) — Speech-to-text transcription
- [CLIP / LLaVA](https://huggingface.co/) — Vision encoder for image embeddings
- [LangChain](https://langchain.com/) — Agent reasoning and retrieval pipeline
- [FAISS](https://github.com/facebookresearch/faiss) — Vector similarity search
- [Hugging Face Transformers](https://huggingface.co/transformers/) — Model loading and inference

**Backend**
- Python 3.10+
- Flask — REST API
- REST API with CORS support

**Frontend**
- React
- Voice recorder (Web Audio API)
- Image upload interface

---

## Project Structure

```
multimodal-ai-agent/
│
├── backend/
│   ├── app.py                  # Flask API entry point
│   ├── router/
│   │   ├── voice_handler.py    # Whisper STT pipeline
│   │   ├── image_handler.py    # Vision encoder pipeline
│   │   └── text_handler.py     # Text chunking pipeline
│   ├── embeddings/
│   │   ├── text_embedder.py    # MiniLM text embeddings
│   │   └── image_embedder.py   # CLIP/LLaVA image embeddings
│   ├── retrieval/
│   │   ├── faiss_store.py      # FAISS vector store
│   │   └── retriever.py        # Cross-modal retrieval logic
│   ├── agent/
│   │   └── langchain_agent.py  # LangChain reasoning loop
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── VoiceRecorder.jsx
│   │   │   ├── ImageUpload.jsx
│   │   │   └── ChatWindow.jsx
│   │   └── App.jsx
│   └── package.json
│
└── README.md
```

---

## Development Progress

- [x] Project architecture designed
- [x] Flask API skeleton with CORS
- [ ] Whisper STT integration
- [ ] Vision encoder pipeline (CLIP/LLaVA)
- [ ] Unified FAISS vector store
- [ ] LangChain agent reasoning loop
- [ ] React frontend — voice recorder
- [ ] React frontend — image upload
- [ ] End-to-end integration and testing
- [ ] Deployment (Hugging Face Spaces / Docker)

---

## Related Projects

These projects form the foundation this agent is built on:

| Project | Description | Link |
|---------|-------------|------|
| RAG Legal Chatbot | Text-only RAG pipeline — LangChain + FAISS + Flask + React | [GitHub](https://github.com/yourusername/rag-legal-chatbot) |
| InsightMate | Fine-tuned TinyLlama/Phi-2 with LoRA/PEFT | [GitHub](https://github.com/yourusername/insightmate-llm) |
| LangChain FAISS Agent | Semantic retrieval agent with modular pipeline | [GitHub](https://github.com/yourusername/langchain-faiss-agent) |

---

## Author

**Sanmati Pol**  
AI Engineer — LLM & RAG Systems  
 https://www.linkedin.com/in/sanmatipol/ · https://github.com/sanmati-pixel · sanmatipol065@gmail.com  
---

> *"The goal is not just to build an AI that reads text — but one that understands the world the way humans experience it: through voice, sight, and language together."*
