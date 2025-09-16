# VIRA - Medical Information Retrieval Assistant
## Медична Інформаційна Система

VIRA is an advanced medical chatbot system designed for Ukrainian hospitals to facilitate information retrieval across departments. It uses RAG (Retrieval-Augmented Generation) with intelligent chunking and multi-GPU support.

## Features

- **Ukrainian Language Support**: Fully optimized for Ukrainian medical terminology
- **Intelligent Document Processing**: Handles PDF, DOCX, XLSX, and image files
- **Agentic Chunking**: LLM-guided intelligent document chunking for optimal context preservation
- **Multi-GPU Support**: Tensor parallelism for efficient inference
- **Adaptive Retrieval**: Dynamic search strategies based on query complexity
- **Source Attribution**: Every answer includes exact quotations and source documents
- **Provenance Tracking**: Tracks document origins (ЄСН, АМН, ЄСР, АМР, ЗУ, НУ, ЦГЗ, ОЦКПХ, ЛД)
- **Zero Temperature**: Deterministic responses for consistency

## System Requirements

- **Hardware**:
  - CUDA Compatible GPJU
  - 64GB+ System RAM
  - 500GB+ SSD storage
  
- **Software**:
  - Ubuntu 20.04+ or similar Linux distribution
  - Python 3.9+
  - CUDA 11.8+
  - cuDNN 8.6+

## Installation

### 1. Clone Repository and Setup Environment

```bash
# Navigate to main directory
cd main

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Download Models

```bash
# Create models directory
mkdir -p main/models

# Download Llama 4 Scout (main model)
# Place in main/models/llama-4-scout/

# Download Llama 3.2 3B (chunking model)
# Place in main/models/llama-3.2-3b/
```

### 3. Prepare Data

```bash
# Create data structure
mkdir -p main/data/department_folders

# Add department folders with documents
# Example structure:
# main/data/department_folders/
#   ├── кардіологія/
#   │   ├── ЄСН_протокол_лікування.pdf
#   │   └── АМН_рекомендації.docx
#   ├── терапія/
#   │   └── ЗУ_накази.pdf
#   └── хірургія/
#       └── ОЦКПХ_інструкції.xlsx
```

### 4. Initial Setup

```bash
# Run initial indexing (uses all GPUs)
python main/scripts/main.py --mode setup

# This will:
# - Process all documents in department folders
# - Create intelligent chunks using the LLM
# - Build FAISS index
# - Save index to main/indexes/
```

## Usage

### Start Production Server

```bash
# Start VIRA in production mode
python main/scripts/main.py --mode production --host 0.0.0.0 --port 5000

# Access the web interface at http://localhost:5000
```

### Weekly Reindexing

```bash
# Schedule this to run during downtime (e.g., Sunday 3 AM)
python main/scripts/main.py --mode reindex

# Can be added to crontab:
# 0 3 * * 0 cd /path/to/main && /path/to/venv/bin/python scripts/main.py --mode reindex
```

## Configuration

Edit `main/scripts/config.yaml` to customize:

- **GPU Allocation**: Adjust GPU distribution between chunking and inference
- **Retrieval Parameters**: Modify k-values, similarity thresholds
- **Model Settings**: Temperature (keep at 0 for consistency)
- **Web Interface**: Port, host, conversation history settings

### Key Configuration Options

```yaml
gpu:
  production_allocation:
    chunking_gpus: 4      # GPUs for document processing
    inference_gpus: 6     # GPUs for main model

retrieval:
  initial_k: 5           # Initial number of chunks to retrieve
  max_k: 20             # Maximum chunks for adaptive retrieval
  similarity_threshold: 0.7

models:
  main_model:
    temperature: 0.0     # Must be 0 for deterministic output
```

## Web Interface

The web interface provides:

- **Chat Interface**: Clean, intuitive Ukrainian interface
- **Source Attribution**: Clickable links to source documents
- **Quotations Display**: Exact quotes from documents
- **Conversation History**: Toggle on/off as needed
- **Status Indicator**: Real-time system status
- **Response Metrics**: Processing time for each query

### API Endpoints

- `POST /api/chat` - Send message and receive response
- `POST /api/reset` - Clear conversation history
- `GET /api/status` - Get system status
- `POST /api/toggle_history` - Toggle conversation history
- `GET /api/download/<path>` - Download source document

## Search Pipeline

VIRA uses a sophisticated 5-step inference pipeline:

1. **Specificity Check**: Determines if clarification is needed
2. **Inference Analysis**: Checks for alternative interpretations
3. **Conflict Detection**: Identifies contradictory information
4. **Specialist Recommendation**: Suggests when to consult specialists
5. **Professionalism Check**: Ensures response quality

## Monitoring

### GPU Monitoring

```python
# The system automatically monitors GPU usage
# Check logs at main/logs/vira_YYYYMMDD.log
```

### System Status

Access http://localhost:5000/api/status for:
- Model loading status
- GPU memory usage
- Index statistics
- Active configuration

## Troubleshooting

### Common Issues

1. **Out of Memory Error**
   - Reduce batch size in config.yaml
   - Enable 8-bit quantization fallback
   - Reduce number of concurrent users

2. **Slow Indexing**
   - Ensure all GPUs are available
   - Check GPU utilization with `nvidia-smi`
   - Reduce chunk overlap ratio

3. **Poor Retrieval Quality**
   - Increase similarity threshold
   - Enable reranking
   - Adjust chunking strategy

### Logs

Check logs for detailed debugging:
```bash
tail -f main/logs/vira_$(date +%Y%m%d).log
```

## Performance Optimization

### For Maximum Speed

1. **Use NVMe SSDs** for index storage
2. **Enable GPU Direct** for inter-GPU communication
3. **Optimize batch sizes** based on GPU memory
4. **Use Redis** for caching frequent queries

### For Maximum Quality

1. **Increase k-values** for retrieval
2. **Enable all pipeline steps**
3. **Use larger chunk overlaps**
4. **Enable iterative retrieval**

## Security Considerations

- Run behind a reverse proxy (nginx/Apache)
- Implement authentication if needed
- Sanitize all user inputs
- Regular security updates
- Backup indexes regularly

## Adding New Documents

1. Place documents in appropriate department folder
2. Follow naming convention: `PROVENANCE_document_name.ext`
3. Run reindexing during next maintenance window

## Support

For issues or questions:
1. Check logs in `main/logs/`
2. Verify GPU status with `nvidia-smi`
3. Ensure all models are properly downloaded
4. Check configuration in `config.yaml`

## License

Proprietary - For internal hospital use only

## Acknowledgments

- Built with Llama 4 Scout for medical inference
- Uses FAISS for efficient similarity search
- Powered by PyTorch for deep learning

---

**Version**: 1.0.0  
**Last Updated**: 2025  
**Maintainer**: Conor O'Siadhail & the First Medical Union of Lviv IT Department (Dpt. Head: Dmytro Kulieshev)
