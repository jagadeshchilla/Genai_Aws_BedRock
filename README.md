# AWS Bedrock AI Project

A comprehensive Python application that demonstrates the power of AWS Bedrock's generative AI capabilities through multiple AI models and use cases.

## About the Project

This project showcases AWS Bedrock's diverse AI capabilities through three main applications:

1. **PDF Chat Application** - An intelligent document Q&A system using RAG (Retrieval-Augmented Generation)
2. **Text Generation** - Creative text generation using Claude and Llama2 models
3. **Image Generation** - AI-powered image creation using Stable Diffusion XL

The project serves as a practical demonstration of how to integrate AWS Bedrock services into real-world applications, providing both standalone scripts and an interactive web interface.

## Key Concepts

### 1. Retrieval-Augmented Generation (RAG)
- **Vector Embeddings**: Uses Amazon Titan Embeddings model to convert text into numerical vectors
- **Document Processing**: Splits PDF documents into manageable chunks for better processing
- **Vector Storage**: Employs FAISS (Facebook AI Similarity Search) for efficient similarity search
- **Context-Aware Responses**: Retrieves relevant document sections to provide accurate answers

### 2. Multi-Model Architecture
- **Claude (AI21 J2-Mid)**: Anthropic's advanced language model for nuanced text generation
- **Llama2**: Meta's open-source large language model for diverse text tasks
- **Stable Diffusion XL**: High-quality image generation with customizable parameters

### 3. AWS Bedrock Integration
- **Serverless AI**: Leverages AWS Bedrock's managed AI services
- **Model Flexibility**: Easy switching between different AI models
- **Cost Optimization**: Pay-per-use pricing model
- **Enterprise Security**: Built-in AWS security and compliance features

## Methods and Implementation

### PDF Chat System (`app.py`)
```
Data Flow: PDF → Text Splitting → Embeddings → Vector Store → Query → Response
```

**Core Methods:**
- `data_ingestion()`: Loads and processes PDF documents
- `get_vector_store()`: Creates FAISS vector database
- `get_claude_llm()` / `get_llama2_llm()`: Initializes language models
- `get_response_llm()`: Performs RAG-based question answering

**Features:**
- Interactive Streamlit web interface
- Real-time vector store updates
- Multi-model comparison (Claude vs Llama2)
- Detailed 250+ word responses with source citations

### Text Generation (`claude.py`, `llama2.py`)
**Claude Implementation:**
- Direct API calls to AI21 J2-Mid model
- Configurable temperature and top-p parameters
- JSON-based payload structure

**Llama2 Implementation:**
- Meta Llama2-70B-Chat model integration
- Instruction-based prompting format
- Optimized generation parameters

### Image Generation (`stablediffusion.py`)
**Core Features:**
- High-resolution image generation (512x512)
- Customizable prompts and parameters
- Base64 encoding/decoding for image handling
- Automatic file saving to output directory

**Parameters:**
- CFG Scale: Controls prompt adherence
- Steps: Generation quality vs speed
- Seed: Reproducible results
- Dimensions: Customizable image size

## Technical Stack

- **Backend**: Python 3.10+
- **AI Framework**: LangChain, AWS Bedrock
- **Web Interface**: Streamlit
- **Vector Database**: FAISS
- **Document Processing**: PyPDF
- **Cloud Services**: AWS Bedrock Runtime

## Getting Started

1. **Prerequisites**
   ```bash
   pip install -r requirements.txt
   ```

2. **AWS Configuration**
   - Set up AWS credentials
   - Enable Bedrock models in your AWS account
   - Configure appropriate IAM permissions

3. **Run Applications**
   ```bash
   # PDF Chat Interface
   streamlit run app.py
   
   # Text Generation
   python claude.py
   python llama2.py
   
   # Image Generation
   python stablediffusion.py
   ```

## Project Structure

```
├── app.py              # Main PDF chat application
├── claude.py           # Claude text generation
├── llama2.py           # Llama2 text generation
├── stablediffusion.py  # Image generation
├── requirements.txt    # Python dependencies
├── data/              # PDF documents directory
├── faiss_index/       # Vector store (auto-generated)
└── output/            # Generated images
```

## Use Cases

- **Document Analysis**: Extract insights from PDF documents
- **Content Creation**: Generate creative text and images
- **Educational**: Learn AWS Bedrock integration patterns
- **Prototyping**: Rapid AI application development
- **Research**: Compare different AI model capabilities

## Contributing

This project serves as a learning resource for AWS Bedrock integration. Feel free to extend functionality, add new models, or improve the user interface.