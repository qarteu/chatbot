# Chatbot

A RAG (Retrieval Augmented Generation) chatbot solution that can answer user questions by pulling from a knowledge base. Built with AWS services including Bedrock, OpenSearch, and Lambda.

## Features

- **Intelligent Question Answering**: Leverages RAG for accurate and contextual responses
- **Dynamic Context Integration**: Real-time information retrieval from knowledge base
- **Source Attribution**: Direct links to source documents
- **Scalability**: Serverless architecture enables automatic scaling
- **API-First Design**: Supports multiple frontend implementations

## Architecture

- **Backend**: AWS Lambda functions with API Gateway
- **Vector Store**: Amazon OpenSearch Serverless
- **LLM**: AWS Bedrock (Claude models)
- **Storage**: Amazon S3 for documents
- **Frontend**: React web application and Streamlit interface

## Prerequisites

- AWS CDK CLI
- Docker (running)
- Python 3.x
- Git
- CDK Bootstrapped environment
- AWS credentials configured

## Quick Start

### Step 1: Clone & Setup
```bash
git clone <your-repo-url>
cd chatbot
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Step 2: Configure
Create a `config.yaml` file with your AWS resources:
```yaml
opensearch_endpoint: <your-opensearch-endpoint>
rag_api_endpoint: <your-rag-api-endpoint>
s3_bucket_name: <your-s3-bucket-name>
api_key: <your-api-key>
aws_region: <your-aws-region>
```

### Step 3: Deploy Infrastructure
```bash
cdk deploy
```

### Step 4: Test
```bash
# Command line interface
python chat_test.py

# OR Web interface
streamlit run chat_frontend.py
```

## Documentation

For detailed deployment instructions, see the deployment guide in the repository.

## License

MIT License

