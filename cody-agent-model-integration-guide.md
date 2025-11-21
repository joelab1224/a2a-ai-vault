# 🤖 Cody Agent Service - Model Integration Guide

## 📋 Table of Contents
- [Current Architecture Analysis](#current-architecture-analysis)
- [Implementation Phases](#implementation-phases)
- [Phase 1: Model Router Setup](#phase-1-model-router-setup)
- [Phase 2: Hugging Face Integration](#phase-2-hugging-face-integration)
- [Phase 3: Ollama Local Models](#phase-3-ollama-local-models)
- [Phase 4: Additional Providers](#phase-4-additional-providers)
- [Phase 5: Testing & Optimization](#phase-5-testing--optimization)
- [Production Deployment](#production-deployment)
- [Cost Optimization Strategy](#cost-optimization-strategy)

## 🔍 Current Architecture Analysis

### **✅ What Your Cody Agent Service Already Has**
- **FastAPI** backend with clean architecture
- **MongoDB** for data persistence (conversations, threads, users)
- **LangChain + LangGraph** for AI orchestration
- **WebSocket** support for real-time streaming
- **Multi-tenant** support (different organizations)
- **JWT authentication** for security

### **🧠 Current AI Providers**
- ✅ OpenAI (GPT models)
- ✅ AWS Bedrock (Claude, etc.)
- ✅ Google Gemini
- ✅ Groq (fast inference)

### **🛠️ Key Components**
1. **Chat API** (`/chat/response`, `/chat/streaming/response`)
2. **Thread Management** (conversation history)
3. **Custom Tools** (web search, vector store, business-specific tools)
4. **Agent System** (ReAct pattern with tool calling)

---

## 🚀 Implementation Phases

## Phase 1: Model Router Setup
**Duration:** 2-3 days  
**Complexity:** Medium  
**Priority:** High

### **Objectives**
- Create centralized model management
- Abstract provider-specific implementations
- Enable easy addition of new models

### **Tasks**

#### 1.1 Create Model Router Architecture
Create `src/langchain/model_router.py`:

```python
from enum import Enum
from langchain_openai import ChatOpenAI
from langchain_huggingface import HuggingFaceEndpoint, HuggingFacePipeline
from langchain_ollama import ChatOllama
from langchain_anthropic import ChatAnthropic
from langchain_google_genai import ChatGoogleGenerativeAI
import os

class ModelProvider(Enum):
    OPENAI = "openai"
    HUGGINGFACE = "huggingface"
    HUGGINGFACE_LOCAL = "huggingface_local"
    OLLAMA = "ollama"
    ANTHROPIC = "anthropic"
    GOOGLE = "google"
    GROQ = "groq"

class ModelRouter:
    def __init__(self):
        self.providers = {
            ModelProvider.OPENAI: self._get_openai_model,
            ModelProvider.HUGGINGFACE: self._get_huggingface_model,
            ModelProvider.HUGGINGFACE_LOCAL: self._get_huggingface_local_model,
            ModelProvider.OLLAMA: self._get_ollama_model,
            ModelProvider.ANTHROPIC: self._get_anthropic_model,
            ModelProvider.GOOGLE: self._get_google_model,
        }
    
    def get_model(self, provider: str, model_name: str, **kwargs):
        provider_enum = ModelProvider(provider)
        return self.providers[provider_enum](model_name, **kwargs)
    
    def _get_openai_model(self, model_name: str, **kwargs):
        return ChatOpenAI(
            model=model_name,
            api_key=os.getenv("OPENAI_API_KEY"),
            **kwargs
        )
    
    def _get_huggingface_model(self, model_name: str, **kwargs):
        return HuggingFaceEndpoint(
            repo_id=model_name,
            huggingfacehub_api_token=os.getenv("HUGGINGFACE_API_TOKEN"),
            **kwargs
        )
    
    def _get_huggingface_local_model(self, model_path: str, **kwargs):
        from transformers import pipeline
        pipe = pipeline(
            "text-generation",
            model=model_path,
            device_map="auto",
            **kwargs
        )
        return HuggingFacePipeline(pipeline=pipe)
    
    def _get_ollama_model(self, model_name: str, **kwargs):
        return ChatOllama(
            model=model_name,
            base_url=os.getenv("OLLAMA_BASE_URL", "http://localhost:11434"),
            **kwargs
        )
    
    def _get_anthropic_model(self, model_name: str, **kwargs):
        return ChatAnthropic(
            model=model_name,
            anthropic_api_key=os.getenv("ANTHROPIC_API_KEY"),
            **kwargs
        )
    
    def _get_google_model(self, model_name: str, **kwargs):
        return ChatGoogleGenerativeAI(
            model=model_name,
            google_api_key=os.getenv("GOOGLE_API_KEY"),
            **kwargs
        )

# Global router instance
model_router = ModelRouter()
```

#### 1.2 Update Requirements
Add to `requirements.txt`:
```
langchain-ollama
langchain-anthropic
langchain-huggingface
transformers
torch
```

#### 1.3 Enhance Chat Model
Update `src/chat/models.py`:
```python
class ChatRequest(BaseModel):
    tenant_id: str
    user_id: str
    thread_id: str
    agent_id: str
    message: str
    message_id: Optional[str] = None
    response_mode: Optional[str] = "agent"
    stream_mode: Optional[bool] = False
    context: Optional[str] = None
    model: Optional[str] = None
    provider: Optional[str] = None  # New field
    model_parameters: Optional[dict] = None  # New field for custom settings

class Assistant(Document):
    tenant_id: int
    tools_library: str
    avatar_url: str
    system_prompt: str
    default_model: str = "gpt-3.5-turbo"
    default_provider: str = "openai"
    model_parameters: dict = {}  # New field
    class Settings:
        name = "assistants"
```

#### 1.4 Update LangChain Service
Modify `src/langchain/langchain_service.py`:
```python
from .model_router import model_router

async def generate_response_agent(chat_request: models.ChatRequest):
    # Use model router instead of init_chat_model
    if chat_request.provider and chat_request.model:
        model = model_router.get_model(
            provider=chat_request.provider,
            model_name=chat_request.model,
            **(chat_request.model_parameters or {})
        )
    else:
        # Fallback to existing logic
        model = init_chat_model(chat_request.model, model_provider=chat_request.provider)
    
    # Rest of existing code remains the same
    tools_list = [general_purpose_tools.get_user_external_knowledge]
    
    agent = create_react_agent(
        model=model,  
        tools=tools_list
    )
    
    query = {"messages": [{"role": "user", "content": chat_request.context +"\n"+ chat_request.message}]}
    ai_msg = await agent.ainvoke(input=query,stream_mode="values",debug=False)
    messages = ai_msg.get("messages")
    messages_length = len(messages)
    return messages[messages_length-1].content
```

### **✅ Phase 1 Success Criteria**
- [ ] Model router successfully routes to existing providers
- [ ] API accepts new `provider` and `model_parameters` fields
- [ ] Backward compatibility maintained
- [ ] Unit tests pass

---

## Phase 2: Hugging Face Integration
**Duration:** 3-4 days  
**Complexity:** Medium  
**Priority:** High

### **Objectives**
- Enable hosted Hugging Face model usage
- Support local Hugging Face models
- Implement model caching for efficiency

### **Tasks**

#### 2.1 Environment Configuration
Update `docker-compose.yml`:
```yaml
environment:
  # Existing variables...
  - HUGGINGFACE_API_TOKEN=your_hf_token_here
  - HF_CACHE_DIR=/app/models/huggingface_cache
```

#### 2.2 Hosted Hugging Face Models
Implement in model router:
```python
def _get_huggingface_model(self, model_name: str, **kwargs):
    return HuggingFaceEndpoint(
        repo_id=model_name,  # e.g., "mistralai/Mistral-7B-Instruct-v0.2"
        huggingfacehub_api_token=os.getenv("HUGGINGFACE_API_TOKEN"),
        max_new_tokens=kwargs.get("max_new_tokens", 1000),
        temperature=kwargs.get("temperature", 0.7),
        top_p=kwargs.get("top_p", 0.9),
        repetition_penalty=kwargs.get("repetition_penalty", 1.1)
    )
```

#### 2.3 Local Hugging Face Models
```python
def _get_huggingface_local_model(self, model_path: str, **kwargs):
    from transformers import pipeline, AutoTokenizer, AutoModelForCausalLM
    import torch
    
    # Check if model exists locally, if not download
    cache_dir = os.getenv("HF_CACHE_DIR", "./models/cache")
    
    try:
        pipe = pipeline(
            "text-generation",
            model=model_path,
            tokenizer=model_path,
            device_map="auto" if torch.cuda.is_available() else None,
            cache_dir=cache_dir,
            max_new_tokens=kwargs.get("max_new_tokens", 1000),
            temperature=kwargs.get("temperature", 0.7),
            do_sample=True,
            **kwargs
        )
        return HuggingFacePipeline(pipeline=pipe)
    except Exception as e:
        logging.error(f"Error loading local HF model {model_path}: {e}")
        raise
```

#### 2.4 Model Management API
Create `src/models/controller.py`:
```python
from fastapi import APIRouter, HTTPException
from ..langchain.model_router import model_router
import subprocess
import os

router = APIRouter(prefix='/models', tags=['models'])

@router.get("/huggingface/available")
async def list_available_hf_models():
    """List popular Hugging Face models"""
    return {
        "text_generation": [
            "mistralai/Mistral-7B-Instruct-v0.2",
            "microsoft/DialoGPT-medium",
            "HuggingFaceH4/zephyr-7b-beta",
            "meta-llama/Llama-2-7b-chat-hf"
        ],
        "code_generation": [
            "codellama/CodeLlama-7b-Python-hf",
            "bigcode/starcoderplus"
        ]
    }

@router.post("/huggingface/download")
async def download_hf_model(model_name: str):
    """Download a Hugging Face model locally"""
    try:
        cmd = ["huggingface-cli", "download", model_name, "--local-dir", f"./models/{model_name.replace('/', '_')}"]
        result = subprocess.run(cmd, capture_output=True, text=True)
        if result.returncode == 0:
            return {"status": "success", "message": f"Model {model_name} downloaded successfully"}
        else:
            raise HTTPException(status_code=400, detail=result.stderr)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### **✅ Phase 2 Success Criteria**
- [ ] Can use hosted HF models via API
- [ ] Can download and use local HF models
- [ ] Model management API works
- [ ] Performance benchmarks recorded

---

## Phase 3: Ollama Local Models
**Duration:** 2-3 days  
**Complexity:** Low-Medium  
**Priority:** High

### **Objectives**
- Enable fast local inference
- Support multiple Ollama models
- Implement model switching

### **Tasks**

#### 3.1 Ollama Setup (Development)
```bash
# Install Ollama on macOS
brew install ollama

# Start Ollama service
ollama serve

# Download popular models
ollama pull llama2
ollama pull mistral
ollama pull codellama
ollama pull zephyr
```

#### 3.2 Docker Integration
Update `docker-compose.yml`:
```yaml
services:
  api:
    # existing config...
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    extra_hosts:
      - "host.docker.internal:host-gateway"
  
  # Optional: Ollama as a service
  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    environment:
      - OLLAMA_ORIGINS=*

volumes:
  ollama_data:
```

#### 3.3 Ollama Model Management
Add to `src/models/controller.py`:
```python
import requests

@router.get("/ollama/models")
async def list_ollama_models():
    """List available Ollama models"""
    try:
        ollama_url = os.getenv("OLLAMA_BASE_URL", "http://localhost:11434")
        response = requests.get(f"{ollama_url}/api/tags")
        return response.json()
    except Exception as e:
        return {"error": str(e), "models": []}

@router.post("/ollama/pull")
async def pull_ollama_model(model_name: str):
    """Pull a new Ollama model"""
    try:
        ollama_url = os.getenv("OLLAMA_BASE_URL", "http://localhost:11434")
        response = requests.post(f"{ollama_url}/api/pull", json={"name": model_name})
        return {"status": "success", "message": f"Pulling {model_name}"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### **✅ Phase 3 Success Criteria**
- [ ] Ollama models work in development
- [ ] Docker integration functional
- [ ] Model management via API
- [ ] Performance comparison with hosted models

---

## Phase 4: Additional Providers
**Duration:** 3-4 days  
**Complexity:** Medium  
**Priority:** Medium

### **Tasks**

#### 4.1 Anthropic Claude
```python
def _get_anthropic_model(self, model_name: str, **kwargs):
    return ChatAnthropic(
        model=model_name,  # "claude-3-sonnet-20240229", "claude-3-haiku-20240307"
        anthropic_api_key=os.getenv("ANTHROPIC_API_KEY"),
        max_tokens=kwargs.get("max_tokens", 4096),
        temperature=kwargs.get("temperature", 0.7)
    )
```

#### 4.2 Additional Providers
- **Cohere**: For embeddings and rerank
- **Together AI**: For fast inference
- **Replicate**: For specialized models

#### 4.3 Provider Health Checks
Create `src/health/model_health.py`:
```python
import asyncio
from ..langchain.model_router import model_router

async def check_provider_health(provider: str, model: str):
    """Check if a model provider is healthy"""
    try:
        test_model = model_router.get_model(provider, model)
        response = await test_model.ainvoke("Hello")
        return {"status": "healthy", "provider": provider, "model": model}
    except Exception as e:
        return {"status": "unhealthy", "provider": provider, "error": str(e)}
```

### **✅ Phase 4 Success Criteria**
- [ ] All major providers integrated
- [ ] Health check system working
- [ ] Failover mechanisms implemented

---

## Phase 5: Testing & Optimization
**Duration:** 4-5 days  
**Complexity:** High  
**Priority:** High

### **Tasks**

#### 5.1 Performance Benchmarking
Create `tests/benchmarks/model_performance.py`:
```python
import asyncio
import time
from src.chat.models import ChatRequest
from src.langchain.langchain_service import generate_response_agent

async def benchmark_model(provider: str, model: str, test_messages: list):
    """Benchmark a specific model"""
    results = []
    
    for message in test_messages:
        request = ChatRequest(
            tenant_id="test",
            user_id="benchmark",
            thread_id="bench_thread",
            agent_id="bench_agent",
            message=message,
            model=model,
            provider=provider
        )
        
        start_time = time.time()
        try:
            response = await generate_response_agent(request)
            end_time = time.time()
            
            results.append({
                "message": message,
                "response_length": len(response),
                "response_time": end_time - start_time,
                "status": "success"
            })
        except Exception as e:
            results.append({
                "message": message,
                "error": str(e),
                "status": "error"
            })
    
    return results
```

#### 5.2 Load Testing
Create comprehensive load tests for:
- Concurrent requests
- Different model sizes
- Memory usage patterns
- Response quality

#### 5.3 Model Quality Assessment
```python
def assess_response_quality(prompt: str, response: str, criteria: dict):
    """Assess response quality based on criteria"""
    return {
        "relevance_score": calculate_relevance(prompt, response),
        "coherence_score": calculate_coherence(response),
        "helpfulness_score": calculate_helpfulness(response, criteria)
    }
```

### **✅ Phase 5 Success Criteria**
- [ ] Performance benchmarks completed
- [ ] Load testing passed
- [ ] Quality metrics established
- [ ] Documentation updated

---

## 📊 Production Deployment

### **Recommended Architecture**

#### **Development Environment**
```
┌─────────────────┐
│   Cody API      │
│   (FastAPI)     │
├─────────────────┤
│  Model Router   │
├─────────────────┤
│ Local Models:   │
│ • Ollama        │
│ • HF Local      │
└─────────────────┘
```

#### **Production Environment**
```
┌─────────────────────────────┐
│        Load Balancer        │
├─────────────────────────────┤
│     Cody API Cluster        │
│     (Multiple Instances)    │
├─────────────────────────────┤
│      Model Router           │
├─────────────────────────────┤
│   Hosted Models:            │
│   • OpenAI GPT-4           │
│   • Anthropic Claude       │
│   • Hugging Face API       │
│   • Groq (for speed)       │
├─────────────────────────────┤
│   Local Models:             │
│   • Dedicated GPU nodes     │
│   • Ollama cluster          │
└─────────────────────────────┘
```

### **Environment Variables Checklist**
```bash
# Core API Keys
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
HUGGINGFACE_API_TOKEN=hf_...
GROQ_API_KEY=gsk_...
GOOGLE_API_KEY=AIza...

# Model Service URLs
OLLAMA_BASE_URL=http://ollama-cluster:11434
HF_INFERENCE_ENDPOINT=https://api-inference.huggingface.co

# Caching & Storage
HF_CACHE_DIR=/app/models/cache
MONGODB_URI=mongodb://...

# Performance Settings
MAX_CONCURRENT_REQUESTS=100
MODEL_TIMEOUT_SECONDS=30
ENABLE_MODEL_CACHING=true
```

---

## 💰 Cost Optimization Strategy

### **Model Selection Matrix**

| Use Case | Cheap Option | Balanced Option | Premium Option |
|----------|--------------|-----------------|----------------|
| **Simple Q&A** | Ollama Llama2 | Groq Mixtral | GPT-4 |
| **Code Generation** | Ollama CodeLlama | HF StarCoder | GPT-4 |
| **Creative Writing** | HF Zephyr | Claude Haiku | Claude Opus |
| **Reasoning** | Groq Llama | GPT-3.5 Turbo | GPT-4 |
| **Specialized Tasks** | Fine-tuned HF | Domain-specific | Custom OpenAI |

### **Cost Monitoring**
```python
class CostTracker:
    def __init__(self):
        self.costs = {
            "openai": {"input": 0.0015, "output": 0.002},  # per 1K tokens
            "anthropic": {"input": 0.0025, "output": 0.0125},
            "groq": {"input": 0.0001, "output": 0.0001},
            "ollama": {"input": 0, "output": 0},  # Local cost
            "huggingface": {"input": 0.0002, "output": 0.0002}
        }
    
    def calculate_request_cost(self, provider, input_tokens, output_tokens):
        if provider in self.costs:
            rates = self.costs[provider]
            return (input_tokens * rates["input"] + output_tokens * rates["output"]) / 1000
        return 0
```

### **Intelligent Model Routing**
```python
def choose_optimal_model(request_type: str, complexity: str, budget: str):
    """Choose the most cost-effective model for the task"""
    routing_rules = {
        ("simple", "low", "economy"): ("ollama", "llama2"),
        ("simple", "low", "balanced"): ("groq", "mixtral-8x7b"),
        ("complex", "high", "premium"): ("openai", "gpt-4"),
        ("code", "medium", "balanced"): ("huggingface", "codellama/CodeLlama-7b"),
        # Add more rules...
    }
    
    key = (request_type, complexity, budget)
    return routing_rules.get(key, ("openai", "gpt-3.5-turbo"))  # Default fallback
```

---

## 🧪 Testing Strategy

### **Unit Tests**
```python
# tests/test_model_router.py
def test_model_router_openai():
    model = model_router.get_model("openai", "gpt-3.5-turbo")
    assert isinstance(model, ChatOpenAI)

def test_model_router_ollama():
    model = model_router.get_model("ollama", "llama2")
    assert isinstance(model, ChatOllama)
```

### **Integration Tests**
```python
# tests/test_chat_api.py
@pytest.mark.asyncio
async def test_chat_with_different_providers():
    providers = [
        ("openai", "gpt-3.5-turbo"),
        ("ollama", "llama2"),
        ("huggingface", "microsoft/DialoGPT-medium")
    ]
    
    for provider, model in providers:
        response = await client.post("/chat/response", json={
            "tenant_id": "test",
            "user_id": "test_user",
            "thread_id": "test_thread",
            "agent_id": "test_agent", 
            "message": "Hello!",
            "provider": provider,
            "model": model
        })
        assert response.status_code == 201
```

### **Load Tests**
```python
# tests/load/locustfile.py
from locust import HttpUser, task, between

class ChatUser(HttpUser):
    wait_time = between(1, 3)
    
    @task
    def chat_openai(self):
        self.client.post("/chat/response", json={
            "tenant_id": "1",
            "user_id": "load_test",
            "thread_id": f"thread_{self.environment.runner.user_count}",
            "agent_id": "test",
            "message": "Test message",
            "provider": "openai",
            "model": "gpt-3.5-turbo"
        })
    
    @task 
    def chat_ollama(self):
        self.client.post("/chat/response", json={
            "tenant_id": "1",
            "user_id": "load_test",
            "thread_id": f"thread_{self.environment.runner.user_count}",
            "agent_id": "test",
            "message": "Test message",
            "provider": "ollama", 
            "model": "llama2"
        })
```

---

## 🚀 Quick Start Implementation

### **Day 1-2: Basic Setup**
1. Create model router
2. Add new dependencies
3. Update chat models
4. Basic integration test

### **Day 3-5: Hugging Face**
1. Add HF hosted models
2. Test popular models
3. Create model download API
4. Local model support

### **Day 6-7: Ollama**
1. Install Ollama locally
2. Docker integration
3. Model management API
4. Performance testing

### **Day 8-10: Testing & Polish**
1. Comprehensive testing
2. Performance optimization
3. Documentation
4. Production deployment prep

---

## 📚 Additional Resources

- **Hugging Face Models**: https://huggingface.co/models
- **Ollama Models**: https://ollama.ai/library
- **LangChain Integrations**: https://python.langchain.com/docs/integrations/
- **Performance Benchmarks**: Run your own tests with different models
- **Cost Calculators**: Build custom cost tracking for your use case

---

## 🎯 Success Metrics

### **Technical Metrics**
- [ ] Response time < 5s for most queries
- [ ] 99.9% uptime across all providers
- [ ] Support for 10+ different models
- [ ] Cost reduction of 30% through smart routing

### **Business Metrics**
- [ ] Increased user satisfaction
- [ ] Reduced operational costs
- [ ] Better task-specific performance
- [ ] Improved scalability

### **Quality Metrics**
- [ ] Consistent response quality across providers
- [ ] Proper fallback mechanisms
- [ ] Error rate < 1%
- [ ] Model switching under 1s

---

**🎉 Ready to transform your Cody Agent Service into a multi-model AI powerhouse!**