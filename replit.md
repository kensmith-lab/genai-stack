# GenAI Stack - Replit Setup

## Overview
This is a GenAI Stack application that provides a chatbot interface powered by Large Language Models (LLMs) with optional Retrieval-Augmented Generation (RAG) capabilities using Neo4j as a knowledge graph database.

**Current Status**: ✅ Application is configured and running in Replit environment

## Project Structure
- **Frontend** (Svelte/Vite): User interface for chat interactions
- **Backend API** (FastAPI): RESTful API with streaming support
- **Database**: Neo4j (optional - currently not connected)
- **LLM Integration**: Supports multiple LLM providers (Ollama, OpenAI, Google AI, AWS Bedrock)

## Running the Application

### Development Mode
The application is already configured with workflows:
- **Frontend**: Runs on port 5000 (accessible via Replit preview)
- **Backend API**: Runs on port 8080 (localhost only)

Both workflows start automatically when you run the Repl.

### Current Configuration
- **LLM**: llama2 (via Ollama)
- **Embedding Model**: sentence_transformer
- **Neo4j**: Not connected (RAG features disabled)

## Important Setup Requirements

### ⚠️ Neo4j Database (Required for Full Functionality)
This application requires a Neo4j database for RAG (Retrieval-Augmented Generation) features. Without Neo4j:
- ❌ RAG mode is disabled
- ❌ Ticket generation is unavailable
- ✅ LLM-only chat mode works

**To enable Neo4j:**
1. Set up a Neo4j instance (Neo4j Aura Cloud, local install, or Docker)
2. Add these environment variables in Replit Secrets:
   - `NEO4J_URI` (e.g., neo4j://your-host:7687)
   - `NEO4J_USERNAME` (default: neo4j)
   - `NEO4J_PASSWORD` (your password)

### 🤖 LLM Configuration (Choose One)

#### Option 1: Ollama (Local - Default)
- Requires Ollama running locally
- Set `OLLAMA_BASE_URL` to your Ollama server
- Set `LLM` to any Ollama model (llama2, mistral, etc.)

#### Option 2: OpenAI
- Add `OPENAI_API_KEY` to Replit Secrets
- Set `LLM=gpt-4` or `LLM=gpt-3.5`
- Set `EMBEDDING_MODEL=openai`

#### Option 3: Google AI
- Add `GOOGLE_API_KEY` to Replit Secrets  
- Set `LLM` to a Google model
- Set `EMBEDDING_MODEL=google-genai-embedding-001`

#### Option 4: AWS Bedrock
- Add AWS credentials to Replit Secrets:
  - `AWS_ACCESS_KEY_ID`
  - `AWS_SECRET_ACCESS_KEY`
  - `AWS_DEFAULT_REGION`
- Set `LLM` to a Bedrock model (e.g., anthropic.claude-v2)
- Set `EMBEDDING_MODEL=aws`

## Environment Variables
Configure these in Replit Secrets (NOT in .env file):

### Required for LLM Providers
- `LLM` - Model name (default: llama2)
- `EMBEDDING_MODEL` - Embedding model (default: sentence_transformer)
- `OLLAMA_BASE_URL` - Ollama server URL (if using Ollama)
- `OPENAI_API_KEY` - OpenAI API key (if using OpenAI)
- `GOOGLE_API_KEY` - Google AI API key (if using Google AI)
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION` - AWS credentials (if using Bedrock)

### Required for Neo4j
- `NEO4J_URI` - Neo4j connection URI
- `NEO4J_USERNAME` - Neo4j username
- `NEO4J_PASSWORD` - Neo4j password

### Optional (Langchain Tracing)
- `LANGCHAIN_TRACING_V2` - Enable tracing (true/false)
- `LANGCHAIN_ENDPOINT` - Langchain API endpoint
- `LANGCHAIN_PROJECT` - Project name
- `LANGCHAIN_API_KEY` - Langchain API key

## Features

### Available Features (LLM-only mode)
- ✅ Chat interface with LLM
- ✅ Streaming responses
- ✅ Multiple LLM provider support

### Features Requiring Neo4j
- ❌ RAG (Retrieval-Augmented Generation) mode
- ❌ Support ticket generation
- ❌ Knowledge graph integration

## Technical Details

### Frontend (Svelte/Vite)
- Port: 5000 (0.0.0.0)
- HMR: Configured for Replit environment
- API Communication: Vite proxy passes `/api/*` to backend

### Backend (FastAPI)
- Port: 8080 (localhost)
- Streaming: Server-Sent Events (SSE)
- CORS: Enabled for all origins
- Access: Through Vite proxy at `/api/*` endpoints

### Dependencies
- Python 3.11
- Node.js 20
- Key Python packages: fastapi, uvicorn, langchain, sentence-transformers
- Key Node packages: svelte, vite, tailwindcss

## Deployment
The project is configured for Replit Autoscale deployment:
- Both frontend and backend run together
- Automatically scales based on traffic
- Use the Deploy button in Replit to publish

## Troubleshooting

### "RAG mode is not available" error
- This means Neo4j is not connected
- Either set up Neo4j or use LLM-only mode (disable RAG in UI)

### "Unable to connect to Ollama" error
- Ollama server is not accessible
- Switch to OpenAI, Google AI, or AWS Bedrock
- Or set up Ollama server and configure OLLAMA_BASE_URL

### Frontend not loading
- Check that Frontend workflow is running on port 5000
- Restart the Frontend workflow

### API errors
- Check Backend API workflow logs
- Verify environment variables are set correctly
- Ensure required API keys are provided

## Original Project
This is adapted from the GenAI Stack project by Neo4j:
- Original repo: https://github.com/neo4j-labs/genai-stack
- Documentation: https://neo4j.com/blog/introducing-genai-stack-developers/

## Recent Changes
- ✅ Configured for Replit environment (October 15, 2025)
- ✅ Updated Vite config for port 5000 and HMR
- ✅ Made Neo4j optional (graceful degradation)
- ✅ Fixed embedding model cache directory
- ✅ Updated frontend to use dynamic API URLs
- ✅ Configured deployment settings
