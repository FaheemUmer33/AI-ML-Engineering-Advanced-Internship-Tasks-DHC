# 🤖 Task 4: Context-Aware Chatbot Using LangChain or RAG 

## 📋 Project Overview
This project implements a fully functional AI chatbot that answers questions about Artificial Intelligence by leveraging Wikipedia knowledge and a local AI model. The chatbot provides detailed responses with proper source citations from Wikipedia articles.

---

## 🚀 Features

- **Wikipedia Integration**: Fetches and processes relevant Wikipedia articles about AI
- **Local AI Model**: Uses Microsoft's DialoGPT-medium for response generation (no API dependencies)
- **Source Citation**: Provides proper attribution with clickable source links
- **Conversational Memory**: Maintains chat history throughout the session
- **User-Friendly Interface**: Clean Gradio-based web interface
- **Error Resilience**: Multiple fallback mechanisms and robust error handling

---

## 🛠️ Technical Architecture

### Components
1. **Knowledge Base**: Wikipedia document loader with FAISS vector storage
2. **Embedding Model**: SentenceTransformers for semantic search
3. **AI Model**: DialoGPT-medium for local text generation
4. **Web Interface**: Gradio for user interaction
5. **Memory Management**: Conversation history maintenance

### Workflow
1. User asks a question about AI
2. System retrieves relevant context from Wikipedia
3. Local AI model generates response based on context
4. Response is formatted with proper source citations
5. Conversation history is maintained for context

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+
- Google Colab Runtime (recommended)
- Hugging Face account (for model access)

### Step-by-Step Installation

1. **Run Installation Commands**:
```bash
!pip install --quiet --upgrade "numpy>=2.0.0,<2.3.0" "packaging>=24.2.0"
!pip install --quiet langchain==0.1.16 langchain-community==0.0.32 faiss-cpu wikipedia gradio
!pip install --quiet sentence-transformers transformers torch accelerate

Restart Runtime: After installation, restart the Colab runtime

Run Main Application: Execute all code cells sequentially

🎯 Usage Instructions
Starting the Chatbot
Run all code cells in sequence

The Gradio interface will launch automatically

Access the public URL provided in the output

Asking Questions
Type your question in the text box

Press Enter or click Submit

Examples:

"What is artificial intelligence?"

"Explain machine learning"

"What are neural networks?"

"What is deep learning?"

Interface Features
Chat History: View previous questions and answers

Clear Chat: Reset conversation history

Example Questions: Pre-loaded common queries

Source Citations: Clickable references to Wikipedia

🔧 Technical Details
Models Used
Embedding Model: sentence-transformers/all-MiniLM-L6-v2

Generation Model: microsoft/DialoGPT-medium

Vector Store: FAISS with CPU optimization

Key Technologies
LangChain: For document processing and chain management

HuggingFace Transformers: For local model inference

FAISS: For efficient vector similarity search

Gradio: For web interface deployment

Wikipedia API: For knowledge base creation

Performance
Response Time: 2-5 seconds per query

Memory Usage: ~2GB RAM

Storage: ~1.5GB for model files

CPU Usage: Optimized for single-threaded performance

📊 Sample Interactions
Example 1: Basic Question
User: What is artificial intelligence?

AI: Artificial intelligence refers to computational systems that can perform tasks typically associated with human intelligence, such as learning, reasoning, problem-solving, perception, and decision-making. It's a field of computer science that develops methods enabling machines to perceive their environment and take intelligent actions.

Sources:

Artificial Intelligence: Artificial intelligence (AI) is the capability of computational systems to perform tasks...

Artificial Intelligence: The general problem of simulating intelligence has been broken into subproblems...

Example 2: Technical Concept
User: Explain neural networks

AI: Neural networks are computing systems inspired by the human brain's neural networks. They consist of interconnected nodes (neurons) that process and transmit information. These networks can learn patterns and make predictions through training on data, making them fundamental to deep learning and modern AI applications.

Sources:

Neural Network: Neural networks are computing systems inspired by biological neural networks...

Machine Learning: Various types of neural networks include feedforward, convolutional, and recurrent networks...




📈 Performance Optimization
For Better Speed
Use GPU runtime in Colab

Reduce Wikipedia documents to 2-3

Decrease response max length

For Better Accuracy
Increase Wikipedia documents to 3-4

Use more relevant search terms

Adjust temperature parameter (0.7-0.9)

🔮 Future Enhancements
Planned Features
Multi-topic support beyond AI

Voice input/output capabilities

Export conversation history

Custom knowledge base upload

Multiple language support

Advanced filtering options

Technical Improvements
Larger language models

Better context compression

Real-time web search integration

Advanced citation formatting

Conversation summarization

📝 License & Attribution
Models Used
DialoGPT-medium: Microsoft Research

SentenceTransformers: UKPLab

Wikipedia Content: Creative Commons Attribution

Libraries
LangChain: MIT License

Transformers: Apache 2.0

Gradio: Apache 2.0

FAISS: MIT License