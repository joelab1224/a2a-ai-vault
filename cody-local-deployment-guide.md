# 🏗️ Cody Agent Service - Local Deployment Guide
## Purpose-Built Machine with Docker & Local Models

## 📋 Table of Contents
- [Hardware Requirements](#hardware-requirements)
- [Architecture Overview](#architecture-overview)
- [Docker Stack Configuration](#docker-stack-configuration)
- [Local Model Integration](#local-model-integration)
- [Performance Optimization](#performance-optimization)
- [Monitoring & Management](#monitoring--management)
- [Security Considerations](#security-considerations)
- [Deployment Scenarios](#deployment-scenarios)

---

## 🖥️ Hardware Requirements

### **🎯 Recommended Specifications**

#### **Minimum Configuration (Small Business)**
- **CPU**: 8-core (Intel i7/AMD Ryzen 7)
- **RAM**: 32GB DDR4/DDR5
- **Storage**: 1TB NVMe SSD
- **GPU**: RTX 4060 Ti (16GB VRAM) or RTX 4070
- **Network**: Gigabit Ethernet
- **Budget**: $2,500 - $4,000

**Capabilities:**
- 2-3 concurrent users
- Models up to 7B parameters (4-bit quantized)
- Ollama + 3-4 models loaded simultaneously

#### **Professional Configuration (Medium Business)**
- **CPU**: 16-core (Intel i9/AMD Ryzen 9/Threadripper)
- **RAM**: 64GB DDR4/DDR5
- **Storage**: 2TB NVMe SSD + 4TB HDD
- **GPU**: RTX 4080/4090 (24GB VRAM) or RTX A5000
- **Network**: 10Gb Ethernet
- **Budget**: $5,000 - $8,000

**Capabilities:**
- 10-15 concurrent users
- Models up to 13B parameters (full precision)
- Multiple specialized models (code, chat, embeddings)

#### **Enterprise Configuration (Large Scale)**
- **CPU**: 24+ cores (Xeon/EPYC)
- **RAM**: 128GB+ DDR5 ECC
- **Storage**: 4TB NVMe SSD + 16TB enterprise storage
- **GPU**: Multi-GPU setup (2x RTX 4090 or A100/H100)
- **Network**: 25Gb+ with redundancy
- **Budget**: $15,000 - $50,000

**Capabilities:**
- 50+ concurrent users
- Models up to 70B parameters
- Real-time fine-tuning capabilities
- Multi-modal processing

### **🔧 Hardware Selection Guide**

#### **CPU Considerations**
```bash
# Check CPU capabilities on your target machine
lscpu | grep -E "(Model name|CPU\(s\)|Thread|Core)"

# Recommended CPUs for AI workloads:
# Intel: i7-13700K, i9-13900K, Xeon W-2295
# AMD: Ryzen 7 7800X3D, Ryzen 9 7950X, Threadripper PRO 5975WX
```

#### **Memory Planning**
```bash
# Memory requirements by model size (rough estimates)
# 7B model:  14GB (FP16) | 7GB (8-bit) | 3.5GB (4-bit)
# 13B model: 26GB (FP16) | 13GB (8-bit) | 6.5GB (4-bit)
# 30B model: 60GB (FP16) | 30GB (8-bit) | 15GB (4-bit)
# 65B model: 130GB (FP16) | 65GB (8-bit) | 32GB (4-bit)

# Formula: System RAM = Model Size + OS (8GB) + Docker Overhead (4GB) + Buffer (25%)
```

#### **Storage Strategy**
- **NVMe SSD**: OS, Docker images, active models
- **SATA SSD**: Model cache, logs, databases
- **HDD**: Long-term model storage, backups

---

## 🏛️ Architecture Overview

### **Complete System Architecture**
```
┌─────────────────────────────────────────────────────────┐
│                    Load Balancer                        │
│                   (nginx/traefik)                       │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────┐
│                 Cody API Cluster                        │
│              (Multiple FastAPI instances)               │
└─────────────────────┬───────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────┐
│                  Model Router                           │
│            (Intelligent model selection)                │
└┬──────────┬──────────┬──────────┬─────────────┬─────────┘
 │          │          │          │             │
 │     ┌────▼─────┐ ┌──▼────┐ ┌───▼──────┐ ┌────▼─────┐
 │     │  Ollama  │ │Text   │ │ Embeddings│ │Specialized│
 │     │ Cluster  │ │Gen    │ │  Models   │ │  Models   │
 │     │          │ │Models │ │           │ │           │
 │     └──────────┘ └───────┘ └───────────┘ └───────────┘
 │
 ▼
┌─────────────────────────────────────────────────────────┐
│               Supporting Services                        │
│  ┌──────────┐ ┌─────────┐ ┌──────────┐ ┌─────────────┐ │
│  │ MongoDB  │ │ Redis   │ │Prometheus│ │   Grafana   │ │
│  │ (Data)   │ │(Cache)  │ │(Metrics) │ │(Dashboard)  │ │
│  └──────────┘ └─────────┘ └──────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 🐳 Docker Stack Configuration

### **Enhanced docker-compose.yml**

```yaml
version: '3.8'

services:
  # Load Balancer
  nginx:
    image: nginx:alpine
    container_name: cody_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - cody-api-1
      - cody-api-2
    networks:
      - cody-network
    restart: unless-stopped

  # Cody API Instances (Scalable)
  cody-api-1: &cody-api-template
    build: 
      context: .
      dockerfile: Dockerfile
    container_name: cody_api_1
    ports:
      - "8001:8001"
    environment: &cody-env-template
      - MONGODB_URI=mongodb://mongodb:27017
      - DATABASE_NAME=cody_datamodel
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET_KEY=${JWT_SECRET_KEY}
      - JWT_ALGORITHM=HS256
      
      # Model Service URLs
      - OLLAMA_BASE_URL=http://ollama:11434
      - HUGGINGFACE_API_TOKEN=${HUGGINGFACE_API_TOKEN}
      - HF_CACHE_DIR=/app/models/cache
      
      # External API Keys (Optional)
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - GROQ_API_KEY=${GROQ_API_KEY}
      
      # Performance Settings
      - MAX_CONCURRENT_REQUESTS=50
      - MODEL_TIMEOUT_SECONDS=120
      - ENABLE_MODEL_CACHING=true
      - LOG_LEVEL=INFO
    volumes:
      - ./models:/app/models
      - ./logs:/app/logs
      - ./src:/app/src
    depends_on:
      - mongodb
      - redis
      - ollama
    networks:
      - cody-network
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 4G
        reservations:
          cpus: '1.0'
          memory: 2G

  cody-api-2:
    <<: *cody-api-template
    container_name: cody_api_2
    ports:
      - "8002:8001"

  # Ollama Service (GPU-enabled)
  ollama:
    image: ollama/ollama:latest
    container_name: cody_ollama
    ports:
      - "11434:11434"
    environment:
      - OLLAMA_ORIGINS=*
      - OLLAMA_HOST=0.0.0.0:11434
      - OLLAMA_MODELS=/usr/share/ollama/.ollama/models
    volumes:
      - ollama_data:/root/.ollama
      - ./models/ollama:/usr/share/ollama/.ollama/models
    networks:
      - cody-network
    restart: unless-stopped
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  # Text Generation WebUI (Optional - for model management)
  text-generation-webui:
    image: ghcr.io/oobabooga/text-generation-webui:latest
    container_name: cody_text_gen_ui
    ports:
      - "7860:7860"
    environment:
      - CLI_ARGS=--api --listen --verbose
    volumes:
      - ./models/text-generation-webui:/app/models
      - ./characters:/app/characters
      - ./presets:/app/presets
    networks:
      - cody-network
    restart: unless-stopped
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  # MongoDB
  mongodb:
    image: mongo:7.0
    container_name: cody_mongodb
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_USERNAME}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_PASSWORD}
      - MONGO_INITDB_DATABASE=cody_datamodel
    volumes:
      - mongodb_data:/data/db
      - ./mongodb/init:/docker-entrypoint-initdb.d
    networks:
      - cody-network
    restart: unless-stopped

  # Redis (Caching)
  redis:
    image: redis:7-alpine
    container_name: cody_redis
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    networks:
      - cody-network
    restart: unless-stopped

  # Monitoring Stack
  prometheus:
    image: prom/prometheus:latest
    container_name: cody_prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    networks:
      - cody-network
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: cody_grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana:/etc/grafana/provisioning
    networks:
      - cody-network
    restart: unless-stopped

  # Watchtower (Auto-updates)
  watchtower:
    image: containrrr/watchtower
    container_name: cody_watchtower
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - WATCHTOWER_POLL_INTERVAL=3600
      - WATCHTOWER_CLEANUP=true
    restart: unless-stopped

networks:
  cody-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

volumes:
  mongodb_data:
  redis_data:
  ollama_data:
  prometheus_data:
  grafana_data:
```

### **Environment Configuration (.env)**
```bash
# Database
MONGO_USERNAME=cody_admin
MONGO_PASSWORD=your_secure_mongo_password
REDIS_PASSWORD=your_secure_redis_password

# Security
JWT_SECRET_KEY=your_jwt_secret_key_here
JWT_ALGORITHM=HS256

# AI Model APIs (Optional)
OPENAI_API_KEY=sk-your_openai_key
ANTHROPIC_API_KEY=sk-ant-your_anthropic_key
HUGGINGFACE_API_TOKEN=hf_your_huggingface_token
GROQ_API_KEY=gsk_your_groq_key

# Monitoring
GRAFANA_PASSWORD=your_grafana_password

# Model Configuration
ENABLE_GPU=true
MAX_MODEL_SIZE=13B
QUANTIZATION_LEVEL=4bit
```

---

## 🤖 Local Model Integration

### **Ollama Model Management Script**

Create `scripts/manage_models.sh`:
```bash
#!/bin/bash

OLLAMA_URL="http://localhost:11434"

# Function to check if Ollama is running
check_ollama() {
    if ! curl -s "$OLLAMA_URL" > /dev/null; then
        echo "❌ Ollama is not running. Please start it first."
        exit 1
    fi
    echo "✅ Ollama is running"
}

# Function to install recommended models
install_models() {
    echo "🚀 Installing recommended models for Cody..."
    
    # Chat Models
    echo "📥 Installing Llama2 7B (General chat)"
    docker exec cody_ollama ollama pull llama2:7b
    
    echo "📥 Installing Mistral 7B (Balanced performance)"
    docker exec cody_ollama ollama pull mistral:7b
    
    echo "📥 Installing Zephyr 7B (Instruction following)"
    docker exec cody_ollama ollama pull zephyr:7b-beta
    
    # Code Models
    echo "📥 Installing CodeLlama 7B (Code generation)"
    docker exec cody_ollama ollama pull codellama:7b
    
    echo "📥 Installing CodeLlama 13B (Advanced code)"
    docker exec cody_ollama ollama pull codellama:13b
    
    # Specialized Models
    echo "📥 Installing Llama2-Uncensored (Creative tasks)"
    docker exec cody_ollama ollama pull llama2-uncensored:7b
    
    # Embedding Model
    echo "📥 Installing Nomic Embed (Text embeddings)"
    docker exec cody_ollama ollama pull nomic-embed-text
    
    echo "✅ All models installed successfully!"
}

# Function to list installed models
list_models() {
    echo "📋 Installed models:"
    docker exec cody_ollama ollama list
}

# Function to test models
test_models() {
    echo "🧪 Testing models..."
    
    models=("llama2:7b" "mistral:7b" "codellama:7b")
    
    for model in "${models[@]}"; do
        echo "Testing $model..."
        response=$(docker exec cody_ollama ollama run "$model" "Hello, how are you?" --timeout 30s)
        if [ $? -eq 0 ]; then
            echo "✅ $model is working"
        else
            echo "❌ $model failed to respond"
        fi
    done
}

# Function to optimize models for production
optimize_models() {
    echo "⚡ Optimizing models for production..."
    
    # Create optimized model variants
    docker exec cody_ollama bash -c "
    cat > /tmp/optimized-llama2 << 'EOF'
FROM llama2:7b
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER repeat_penalty 1.1
PARAMETER num_ctx 4096
EOF
    ollama create optimized-llama2 -f /tmp/optimized-llama2
    "
    
    echo "✅ Model optimization complete"
}

# Main menu
case "$1" in
    "install")
        check_ollama
        install_models
        ;;
    "list")
        check_ollama
        list_models
        ;;
    "test")
        check_ollama
        test_models
        ;;
    "optimize")
        check_ollama
        optimize_models
        ;;
    *)
        echo "Usage: $0 {install|list|test|optimize}"
        echo ""
        echo "Commands:"
        echo "  install  - Install recommended models"
        echo "  list     - List installed models"
        echo "  test     - Test model responses"
        echo "  optimize - Create optimized model variants"
        exit 1
        ;;
esac
```

### **Hugging Face Local Models Setup**

Create `scripts/setup_hf_models.sh`:
```bash
#!/bin/bash

HF_CACHE_DIR="./models/huggingface_cache"
HF_LOCAL_DIR="./models/huggingface_local"

# Create directories
mkdir -p "$HF_CACHE_DIR"
mkdir -p "$HF_LOCAL_DIR"

# Function to download and quantize models
download_and_quantize() {
    local model_name=$1
    local quantization=$2
    
    echo "📥 Downloading $model_name..."
    
    # Download model
    docker run --rm \
        -v "$(pwd)/models:/models" \
        -e HUGGINGFACE_HUB_CACHE="/models/cache" \
        huggingface/transformers-pytorch-gpu:latest \
        python -c "
from transformers import AutoModel, AutoTokenizer
import torch

model_name = '$model_name'
cache_dir = '/models/cache'
local_dir = '/models/local/${model_name//\//_}'

print(f'Downloading {model_name}...')
tokenizer = AutoTokenizer.from_pretrained(model_name, cache_dir=cache_dir)
model = AutoModel.from_pretrained(model_name, cache_dir=cache_dir)

print(f'Saving to {local_dir}...')
tokenizer.save_pretrained(local_dir)
model.save_pretrained(local_dir)

print('✅ Model downloaded successfully!')
"
}

# Download recommended models
echo "🚀 Setting up Hugging Face models..."

# Text Generation Models
download_and_quantize "microsoft/DialoGPT-medium" "8bit"
download_and_quantize "HuggingFaceH4/zephyr-7b-beta" "4bit"

# Code Models
download_and_quantize "bigcode/starcoderplus" "8bit"

# Embedding Models
download_and_quantize "sentence-transformers/all-MiniLM-L6-v2" "none"
download_and_quantize "sentence-transformers/all-mpnet-base-v2" "none"

echo "✅ Hugging Face models setup complete!"
```

---

## ⚡ Performance Optimization

### **GPU Optimization**

#### **NVIDIA Docker Setup**
```bash
# Install NVIDIA Docker runtime
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update
sudo apt-get install -y nvidia-docker2
sudo systemctl restart docker

# Test GPU access
docker run --rm --gpus all nvidia/cuda:11.8-base-ubuntu20.04 nvidia-smi
```

#### **GPU Memory Management**
Create `scripts/gpu_monitor.py`:
```python
#!/usr/bin/env python3
import subprocess
import json
import time
from datetime import datetime

def get_gpu_usage():
    """Get GPU memory usage from nvidia-smi"""
    try:
        result = subprocess.run([
            'nvidia-smi',
            '--query-gpu=index,name,memory.used,memory.total,utilization.gpu',
            '--format=csv,noheader,nounits'
        ], capture_output=True, text=True)
        
        gpus = []
        for line in result.stdout.strip().split('\n'):
            if line:
                parts = line.split(', ')
                gpus.append({
                    'index': int(parts[0]),
                    'name': parts[1],
                    'memory_used': int(parts[2]),
                    'memory_total': int(parts[3]),
                    'gpu_utilization': int(parts[4])
                })
        return gpus
    except Exception as e:
        print(f"Error getting GPU usage: {e}")
        return []

def monitor_gpu(interval=5):
    """Monitor GPU usage continuously"""
    while True:
        gpus = get_gpu_usage()
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        
        print(f"\n🕒 {timestamp}")
        print("=" * 60)
        
        for gpu in gpus:
            memory_percent = (gpu['memory_used'] / gpu['memory_total']) * 100
            print(f"GPU {gpu['index']}: {gpu['name']}")
            print(f"  Memory: {gpu['memory_used']}MB / {gpu['memory_total']}MB ({memory_percent:.1f}%)")
            print(f"  GPU Utilization: {gpu['gpu_utilization']}%")
            print()
        
        time.sleep(interval)

if __name__ == "__main__":
    monitor_gpu()
```

### **Model Loading Optimization**

Create `src/langchain/model_cache.py`:
```python
import threading
import time
from typing import Dict, Optional, Any
from datetime import datetime, timedelta
import logging
import psutil
import torch

class ModelCache:
    def __init__(self, max_cache_size_gb: int = 16):
        self.cache: Dict[str, Any] = {}
        self.access_times: Dict[str, datetime] = {}
        self.model_sizes: Dict[str, float] = {}
        self.max_cache_size_gb = max_cache_size_gb
        self.lock = threading.Lock()
        self.cleanup_thread = threading.Thread(target=self._cleanup_worker, daemon=True)
        self.cleanup_thread.start()
        
    def get_model(self, model_key: str) -> Optional[Any]:
        """Get model from cache"""
        with self.lock:
            if model_key in self.cache:
                self.access_times[model_key] = datetime.now()
                logging.info(f"Cache hit for model: {model_key}")
                return self.cache[model_key]
            return None
    
    def put_model(self, model_key: str, model: Any, size_gb: float):
        """Put model in cache"""
        with self.lock:
            # Check if we need to free space
            current_size = sum(self.model_sizes.values())
            if current_size + size_gb > self.max_cache_size_gb:
                self._evict_models(size_gb)
            
            self.cache[model_key] = model
            self.access_times[model_key] = datetime.now()
            self.model_sizes[model_key] = size_gb
            logging.info(f"Cached model: {model_key} ({size_gb:.1f}GB)")
    
    def _evict_models(self, needed_space: float):
        """Evict least recently used models"""
        # Sort by access time
        sorted_models = sorted(self.access_times.items(), key=lambda x: x[1])
        
        freed_space = 0
        for model_key, _ in sorted_models:
            if freed_space >= needed_space:
                break
                
            if model_key in self.cache:
                model_size = self.model_sizes[model_key]
                del self.cache[model_key]
                del self.access_times[model_key]
                del self.model_sizes[model_key]
                freed_space += model_size
                logging.info(f"Evicted model: {model_key} ({model_size:.1f}GB)")
                
                # Force garbage collection
                if torch.cuda.is_available():
                    torch.cuda.empty_cache()
    
    def _cleanup_worker(self):
        """Background cleanup of stale models"""
        while True:
            time.sleep(300)  # Check every 5 minutes
            cutoff_time = datetime.now() - timedelta(hours=1)
            
            with self.lock:
                stale_models = [
                    model_key for model_key, access_time in self.access_times.items()
                    if access_time < cutoff_time
                ]
                
                for model_key in stale_models:
                    if model_key in self.cache:
                        model_size = self.model_sizes[model_key]
                        del self.cache[model_key]
                        del self.access_times[model_key]
                        del self.model_sizes[model_key]
                        logging.info(f"Cleaned up stale model: {model_key}")
                
                if torch.cuda.is_available():
                    torch.cuda.empty_cache()
    
    def get_cache_stats(self) -> Dict[str, Any]:
        """Get cache statistics"""
        with self.lock:
            total_size = sum(self.model_sizes.values())
            return {
                "cached_models": len(self.cache),
                "total_size_gb": total_size,
                "available_space_gb": self.max_cache_size_gb - total_size,
                "models": list(self.cache.keys())
            }

# Global cache instance
model_cache = ModelCache()
```

---

## 📊 Monitoring & Management

### **Health Check System**

Create `src/health/system_health.py`:
```python
import psutil
import docker
import requests
import subprocess
from typing import Dict, Any
import logging

class SystemHealthChecker:
    def __init__(self):
        self.docker_client = docker.from_env()
    
    def check_system_resources(self) -> Dict[str, Any]:
        """Check system CPU, memory, and disk usage"""
        return {
            "cpu_percent": psutil.cpu_percent(interval=1),
            "memory_percent": psutil.virtual_memory().percent,
            "disk_percent": psutil.disk_usage('/').percent,
            "gpu_memory": self._get_gpu_memory(),
            "load_average": psutil.getloadavg()
        }
    
    def check_docker_services(self) -> Dict[str, Any]:
        """Check status of Docker services"""
        services = {}
        
        containers = [
            'cody_api_1', 'cody_api_2', 'cody_ollama', 
            'cody_mongodb', 'cody_redis', 'cody_nginx'
        ]
        
        for container_name in containers:
            try:
                container = self.docker_client.containers.get(container_name)
                services[container_name] = {
                    "status": container.status,
                    "health": getattr(container.attrs['State'], 'Health', {}).get('Status', 'unknown')
                }
            except docker.errors.NotFound:
                services[container_name] = {"status": "not_found"}
            except Exception as e:
                services[container_name] = {"status": "error", "error": str(e)}
        
        return services
    
    def check_model_services(self) -> Dict[str, Any]:
        """Check model service health"""
        checks = {}
        
        # Check Ollama
        try:
            response = requests.get('http://localhost:11434/api/tags', timeout=5)
            if response.status_code == 200:
                models = response.json().get('models', [])
                checks['ollama'] = {
                    "status": "healthy",
                    "models_count": len(models),
                    "models": [m['name'] for m in models]
                }
            else:
                checks['ollama'] = {"status": "unhealthy", "error": f"HTTP {response.status_code}"}
        except Exception as e:
            checks['ollama'] = {"status": "unhealthy", "error": str(e)}
        
        # Check API endpoints
        try:
            response = requests.get('http://localhost:8001/health', timeout=5)
            checks['cody_api'] = {
                "status": "healthy" if response.status_code == 200 else "unhealthy",
                "response_time": response.elapsed.total_seconds()
            }
        except Exception as e:
            checks['cody_api'] = {"status": "unhealthy", "error": str(e)}
        
        return checks
    
    def _get_gpu_memory(self) -> Dict[str, Any]:
        """Get GPU memory usage"""
        try:
            result = subprocess.run([
                'nvidia-smi', '--query-gpu=memory.used,memory.total',
                '--format=csv,noheader,nounits'
            ], capture_output=True, text=True)
            
            if result.returncode == 0:
                lines = result.stdout.strip().split('\n')
                gpus = []
                for i, line in enumerate(lines):
                    used, total = map(int, line.split(', '))
                    gpus.append({
                        "gpu_id": i,
                        "used_mb": used,
                        "total_mb": total,
                        "percent": (used / total) * 100
                    })
                return {"gpus": gpus, "status": "available"}
            else:
                return {"status": "unavailable", "error": result.stderr}
        except Exception as e:
            return {"status": "error", "error": str(e)}
    
    def get_full_health_report(self) -> Dict[str, Any]:
        """Get comprehensive health report"""
        return {
            "timestamp": datetime.now().isoformat(),
            "system_resources": self.check_system_resources(),
            "docker_services": self.check_docker_services(),
            "model_services": self.check_model_services()
        }

# Health check endpoint
from fastapi import APIRouter
router = APIRouter(prefix='/system', tags=['system'])

health_checker = SystemHealthChecker()

@router.get("/health")
async def get_system_health():
    return health_checker.get_full_health_report()
```

### **Grafana Dashboard Configuration**

Create `monitoring/grafana/dashboards/cody-system.json`:
```json
{
  "dashboard": {
    "title": "Cody Agent System Monitoring",
    "panels": [
      {
        "title": "System Resources",
        "type": "stat",
        "targets": [
          {
            "expr": "cpu_usage_percent",
            "legendFormat": "CPU %"
          },
          {
            "expr": "memory_usage_percent", 
            "legendFormat": "Memory %"
          },
          {
            "expr": "gpu_memory_percent",
            "legendFormat": "GPU Memory %"
          }
        ]
      },
      {
        "title": "API Response Times",
        "type": "graph",
        "targets": [
          {
            "expr": "http_request_duration_seconds",
            "legendFormat": "{{endpoint}}"
          }
        ]
      },
      {
        "title": "Model Inference Times",
        "type": "graph",
        "targets": [
          {
            "expr": "model_inference_duration_seconds",
            "legendFormat": "{{model}} - {{provider}}"
          }
        ]
      }
    ]
  }
}
```

---

## 🔒 Security Considerations

### **Firewall Configuration**
```bash
#!/bin/bash
# Basic firewall setup for Cody deployment

# Allow SSH
ufw allow 22/tcp

# Allow HTTP/HTTPS
ufw allow 80/tcp
ufw allow 443/tcp

# Allow Cody API (internal)
ufw allow from 172.20.0.0/16 to any port 8001
ufw allow from 172.20.0.0/16 to any port 8002

# Allow monitoring (restrict to admin IPs)
ufw allow from YOUR_ADMIN_IP to any port 3000  # Grafana
ufw allow from YOUR_ADMIN_IP to any port 9090  # Prometheus

# Deny all other traffic
ufw default deny incoming
ufw default allow outgoing

# Enable firewall
ufw enable
```

### **SSL/TLS Configuration**

Create `nginx/nginx.conf`:
```nginx
upstream cody_api {
    least_conn;
    server cody-api-1:8001;
    server cody-api-2:8001;
}

server {
    listen 443 ssl http2;
    server_name your-cody-domain.com;
    
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    # Security headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://cody_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 120s;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name your-cody-domain.com;
    return 301 https://$server_name$request_uri;
}
```

---

## 🚀 Deployment Scenarios

### **Scenario 1: Single Machine Development**
```bash
# Quick setup for testing
git clone your-cody-repo
cd cody-agent-service
cp .env.example .env
# Edit .env with your settings

# Start minimal stack
docker-compose up -d mongodb redis ollama cody-api-1

# Install models
./scripts/manage_models.sh install

# Test
curl http://localhost:8001/health
```

### **Scenario 2: Production Single Node**
```bash
# Full production stack
docker-compose up -d

# Configure SSL
./scripts/setup_ssl.sh your-domain.com

# Install and optimize models
./scripts/manage_models.sh install
./scripts/manage_models.sh optimize

# Enable monitoring
docker-compose up -d prometheus grafana

# Setup backups
./scripts/setup_backups.sh
```

### **Scenario 3: High Availability Cluster**
```yaml
# docker-swarm-compose.yml
version: '3.8'
services:
  cody-api:
    deploy:
      replicas: 4
      placement:
        constraints:
          - node.role == worker
      resources:
        limits:
          cpus: '2'
          memory: 4G

  ollama:
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.labels.gpu == true
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

### **Management Commands**
```bash
# Deploy to swarm
docker stack deploy -c docker-swarm-compose.yml cody

# Scale services
docker service scale cody_cody-api=6

# Update services
docker service update --image cody:latest cody_cody-api

# Monitor cluster
docker service ls
docker service ps cody_cody-api
```

---

## 📈 Performance Benchmarks

### **Expected Performance Metrics**

#### **Model Inference Times (approximate)**
| Model | Hardware | Response Time | Tokens/sec |
|-------|----------|---------------|------------|
| Llama2 7B (4-bit) | RTX 4060 Ti | 2-5s | 15-25 |
| Llama2 7B (FP16) | RTX 4090 | 1-3s | 30-50 |
| Mistral 7B (4-bit) | RTX 4070 | 1.5-4s | 20-30 |
| CodeLlama 13B (4-bit) | RTX 4090 | 3-8s | 10-20 |

#### **Concurrent User Capacity**
- **RTX 4060 Ti (16GB)**: 2-3 concurrent users
- **RTX 4070 (12GB)**: 3-5 concurrent users  
- **RTX 4080 (16GB)**: 5-8 concurrent users
- **RTX 4090 (24GB)**: 8-15 concurrent users

### **Load Testing Script**
```python
#!/usr/bin/env python3
import asyncio
import aiohttp
import time
from datetime import datetime

async def test_endpoint(session, user_id):
    """Test single API call"""
    payload = {
        "tenant_id": "load_test",
        "user_id": f"user_{user_id}",
        "thread_id": f"thread_{user_id}",
        "agent_id": "test",
        "message": "Hello! Can you help me with a simple question?",
        "provider": "ollama",
        "model": "llama2:7b"
    }
    
    start_time = time.time()
    try:
        async with session.post('http://localhost:8001/chat/response', 
                               json=payload,
                               headers={'Authorization': 'Bearer test_token'}) as response:
            result = await response.json()
            end_time = time.time()
            return {
                "user_id": user_id,
                "status": response.status,
                "response_time": end_time - start_time,
                "success": True
            }
    except Exception as e:
        end_time = time.time()
        return {
            "user_id": user_id,
            "error": str(e),
            "response_time": end_time - start_time,
            "success": False
        }

async def run_load_test(concurrent_users=5, duration_minutes=5):
    """Run load test"""
    print(f"🚀 Starting load test: {concurrent_users} users for {duration_minutes} minutes")
    
    async with aiohttp.ClientSession() as session:
        end_time = time.time() + (duration_minutes * 60)
        results = []
        
        while time.time() < end_time:
            # Create concurrent requests
            tasks = [test_endpoint(session, i) for i in range(concurrent_users)]
            batch_results = await asyncio.gather(*tasks)
            results.extend(batch_results)
            
            # Wait before next batch
            await asyncio.sleep(5)
    
    # Calculate stats
    successful = [r for r in results if r['success']]
    failed = [r for r in results if not r['success']]
    
    if successful:
        avg_response_time = sum(r['response_time'] for r in successful) / len(successful)
        print(f"✅ Success rate: {len(successful)}/{len(results)} ({len(successful)/len(results)*100:.1f}%)")
        print(f"⚡ Average response time: {avg_response_time:.2f}s")
        print(f"⏱️  Min/Max response time: {min(r['response_time'] for r in successful):.2f}s / {max(r['response_time'] for r in successful):.2f}s")
    
    if failed:
        print(f"❌ Failures: {len(failed)}")
        for failure in failed[:5]:  # Show first 5 failures
            print(f"   User {failure['user_id']}: {failure['error']}")

if __name__ == "__main__":
    asyncio.run(run_load_test(concurrent_users=3, duration_minutes=2))
```

---

## 🎯 Quick Deployment Checklist

### **Pre-deployment**
- [ ] Hardware meets minimum requirements
- [ ] Docker and Docker Compose installed
- [ ] NVIDIA drivers and Docker runtime configured
- [ ] Environment variables configured
- [ ] SSL certificates obtained (if production)
- [ ] Domain name configured (if production)

### **Deployment**
- [ ] Clone repository and configure `.env`
- [ ] Run `docker-compose up -d`
- [ ] Install models: `./scripts/manage_models.sh install`
- [ ] Verify health: `curl http://localhost:8001/health`
- [ ] Test model inference
- [ ] Configure monitoring dashboards
- [ ] Setup automated backups

### **Post-deployment**
- [ ] Load testing completed
- [ ] Monitoring alerts configured
- [ ] Security hardening applied
- [ ] Documentation updated
- [ ] Team training completed

---

## 📚 Additional Resources

- **Hardware Recommendations**: [AI Hardware Database](https://github.com/ml-tooling/ml-hardware-database)
- **Docker GPU Support**: [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
- **Ollama Documentation**: [Ollama GitHub](https://github.com/jmorganca/ollama)
- **Hugging Face Transformers**: [HF Transformers Guide](https://huggingface.co/docs/transformers/main/en/installation)
- **Performance Monitoring**: [Prometheus + Grafana Guide](https://prometheus.io/docs/visualization/grafana/)

---

**🎉 Your purpose-built Cody AI machine is ready to serve!**