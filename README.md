# Ollama LLM Reference Manual

> **Document Purpose**: Technical reference for LLMs and AI agents. Contains complete Ollama documentation including local and cloud usage, API specifications, CLI commands, and integration patterns.

---

## Table of Contents

1. [What Ollama Is](#1-what-ollama-is)
2. [Installation](#2-installation)
3. [Local Model Usage](#3-local-model-usage)
4. [Cloud API Usage](#4-cloud-api-usage)
5. [API Reference](#5-api-reference)
6. [Model Management](#6-model-management)
7. [Streaming](#7-streaming)
8. [Thinking (Reasoning Traces)](#8-thinking-reasoning-traces)
9. [Structured Outputs](#9-structured-outputs)
10. [Vision (Multimodal)](#10-vision-multimodal)
11. [Embeddings](#11-embeddings)
12. [Tool Calling (Function Calling)](#12-tool-calling-function-calling)
13. [Web Search API](#13-web-search-api)
14. [CLI Commands](#14-cli-commands)
15. [Configuration](#15-configuration)
16. [Limits and Constraints](#16-limits-and-constraints)
17. [Security Notes](#17-security-notes)

---

## 1. What Ollama Is

Ollama is a runtime and API server for running large language models (LLMs) locally or via Ollama's cloud infrastructure. Ollama provides:

- Local model execution on macOS, Windows, and Linux
- Cloud-hosted model execution via API for larger models
- REST API compatible with OpenAI's API format
- Official Python and JavaScript SDKs
- CLI for model management and interactive chat
- Support for vision models, embeddings, tool calling, and structured outputs

**Supported Model Types**:
- Text generation models (Gemma 3, DeepSeek-R1, Qwen3, GPT-OSS, etc.)
- Vision/multimodal models
- Embedding models
- Thinking/reasoning models

**Model Library URL**: https://ollama.com/models

---

## 2. Installation

### Download

Download Ollama from: https://ollama.com/download

**Supported Platforms**:
- macOS
- Windows
- Linux

### Python SDK Installation

```bash
pip install ollama
```

Or using uv:
```bash
uv add ollama
```

### JavaScript SDK Installation

```bash
npm i ollama
```

Or using bun:
```bash
bun i ollama
```

---

## 3. Local Model Usage

Local usage requires Ollama to be installed and running. The Ollama server runs on `http://localhost:11434` by default.

### Running a Model via CLI

```bash
ollama run gemma3
```

This command:
1. Downloads the model if not present locally
2. Loads the model into memory
3. Opens an interactive chat session

### Running a Model via REST API

First, pull the model:
```bash
ollama pull gemma3
```

Then make a chat request:
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "gemma3",
  "messages": [{
    "role": "user",
    "content": "Hello there!"
  }],
  "stream": false
}'
```

### Running a Model via Python SDK

```python
from ollama import chat
from ollama import ChatResponse

response: ChatResponse = chat(model='gemma3', messages=[
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
])
print(response.message.content)
```

### Running a Model via JavaScript SDK

```javascript
import ollama from 'ollama'

const response = await ollama.chat({
  model: 'gemma3',
  messages: [{ role: 'user', content: 'Why is the sky blue?' }],
})
console.log(response.message.content)
```

### Coding Use Case

Recommended model for coding: `glm-4.7-flash`

**Requirements**: 23 GB VRAM with 64000 tokens context length

```bash
ollama pull glm-4.7-flash
```

### Launch Command

Use `ollama launch` to configure and launch coding tools with Ollama models:

```bash
ollama launch
```

Launch with a specific model:
```bash
ollama launch claude --model glm-4.7-flash
```

Configure without launching:
```bash
ollama launch claude --config
```

**Supported Coding Integrations**:
- OpenCode
- Claude Code (Anthropic)
- Codex (OpenAI)
- Droid (Factory)

---

## 4. Cloud API Usage

Ollama Cloud API allows access to larger models hosted by Ollama without requiring local GPU resources. Cloud models are identified by the `:cloud` suffix in their name (e.g., `gpt-oss:120b-cloud`).

### Cloud vs Local Comparison

| Aspect | Local | Cloud |
|--------|-------|-------|
| Execution Location | User's machine | Ollama servers |
| GPU Requirements | Required | None |
| Model Size Limit | Hardware-dependent | Larger models available |
| Authentication | None | API key required |
| Base URL | `http://localhost:11434` | `https://ollama.com` |
| Model Name Format | `model_name` | `model_name:cloud` or `model_name` |

### Cloud Model List

View available cloud models: https://ollama.com/search?c=cloud

### Authentication

**Step 1**: Create an API key at https://ollama.com/settings/keys

**Step 2**: Set the environment variable:
```bash
export OLLAMA_API_KEY=your_api_key
```

### Method 1: Cloud via Local Ollama Client (Recommended)

This method uses the local Ollama server as a proxy. Cloud models are offloaded automatically.

**Step 1**: Sign in to Ollama:
```bash
ollama signin
```

**Step 2**: Pull the cloud model:
```bash
ollama pull gpt-oss:120b-cloud
```

**Step 3**: Use via CLI:
```bash
ollama run gpt-oss:120b-cloud
```

**Step 3 (Alternative)**: Use via API:
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "gpt-oss:120b-cloud",
  "messages": [{
    "role": "user",
    "content": "Why is the sky blue?"
  }],
  "stream": false
}'
```

**Python Example (Local Client to Cloud)**:
```python
from ollama import Client

client = Client()

messages = [
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
]

for part in client.chat('gpt-oss:120b-cloud', messages=messages, stream=True):
  print(part['message']['content'], end='', flush=True)
```

**JavaScript Example (Local Client to Cloud)**:
```typescript
import { Ollama } from "ollama";

const ollama = new Ollama();

const response = await ollama.chat({
  model: "gpt-oss:120b-cloud",
  messages: [{ role: "user", content: "Explain quantum computing" }],
  stream: true,
});

for await (const part of response) {
  process.stdout.write(part.message.content);
}
```

### Method 2: Direct Cloud API Access

This method connects directly to `https://ollama.com` without requiring local Ollama installation.

**Base URL**: `https://ollama.com`

**Authentication Header**: `Authorization: Bearer $OLLAMA_API_KEY`

**List Available Models**:
```bash
curl https://ollama.com/api/tags
```

**Chat Request via cURL**:
```bash
curl https://ollama.com/api/chat \
  -H "Authorization: Bearer $OLLAMA_API_KEY" \
  -d '{
    "model": "gpt-oss:120b",
    "messages": [{
      "role": "user",
      "content": "Why is the sky blue?"
    }],
    "stream": false
  }'
```

**Python Example (Direct Cloud)**:
```python
import os
from ollama import Client

client = Client(
    host="https://ollama.com",
    headers={'Authorization': 'Bearer ' + os.environ.get('OLLAMA_API_KEY')}
)

messages = [
  {
    'role': 'user',
    'content': 'Why is the sky blue?',
  },
]

for part in client.chat('gpt-oss:120b', messages=messages, stream=True):
  print(part['message']['content'], end='', flush=True)
```

**JavaScript Example (Direct Cloud)**:
```typescript
import { Ollama } from "ollama";

const ollama = new Ollama({
  host: "https://ollama.com",
  headers: {
    Authorization: "Bearer " + process.env.OLLAMA_API_KEY,
  },
});

const response = await ollama.chat({
  model: "gpt-oss:120b",
  messages: [{ role: "user", content: "Explain quantum computing" }],
  stream: true,
});

for await (const part of response) {
  process.stdout.write(part.message.content);
}
```

### Cloud API Endpoints Summary

| Endpoint | Method | Description |
|----------|--------|-------------|
| `https://ollama.com/api/tags` | GET | List available cloud models |
| `https://ollama.com/api/chat` | POST | Chat completion |
| `https://ollama.com/api/generate` | POST | Text generation |
| `https://ollama.com/api/embed` | POST | Generate embeddings |
| `https://ollama.com/api/web_search` | POST | Web search |
| `https://ollama.com/api/web_fetch` | POST | Fetch web page content |

---

## 5. API Reference

### Base URL

- **Local**: `http://localhost:11434`
- **Cloud**: `https://ollama.com`

### Chat Endpoint

**Endpoint**: `POST /api/chat`

**Request Body**:
```json
{
  "model": "string (required)",
  "messages": [
    {
      "role": "user|assistant|system|tool",
      "content": "string",
      "images": ["base64_string or path (optional)"],
      "thinking": "string (optional, for assistant role)",
      "tool_calls": ["array (optional, for assistant role)"]
    }
  ],
  "stream": "boolean (default: true for REST, false for SDKs)",
  "format": "string ('json') or object (JSON schema)",
  "think": "boolean or string ('low'|'medium'|'high' for GPT-OSS)",
  "tools": ["array of tool definitions"],
  "options": {
    "temperature": "float (0.0-2.0)",
    "num_ctx": "integer (context length)"
  }
}
```

**Response (non-streaming)**:
```json
{
  "model": "string",
  "created_at": "timestamp",
  "message": {
    "role": "assistant",
    "content": "string",
    "thinking": "string (if think=true)",
    "tool_calls": ["array (if tools provided)"]
  },
  "done": true,
  "total_duration": "integer (nanoseconds)",
  "load_duration": "integer",
  "prompt_eval_count": "integer",
  "prompt_eval_duration": "integer",
  "eval_count": "integer",
  "eval_duration": "integer"
}
```

### Generate Endpoint

**Endpoint**: `POST /api/generate`

**Request Body**:
```json
{
  "model": "string (required)",
  "prompt": "string (required)",
  "stream": "boolean",
  "format": "string or object",
  "think": "boolean or string",
  "options": {}
}
```

**Response (non-streaming)**:
```json
{
  "model": "string",
  "created_at": "timestamp",
  "response": "string",
  "thinking": "string (if think=true)",
  "done": true
}
```

### Embed Endpoint

**Endpoint**: `POST /api/embed`

**Request Body**:
```json
{
  "model": "string (required)",
  "input": "string or array of strings (required)"
}
```

**Response**:
```json
{
  "embeddings": [
    [0.123, 0.456, ...]
  ]
}
```

**Note**: Returns L2-normalized (unit-length) vectors.

### Tags Endpoint

**Endpoint**: `GET /api/tags`

**Response**:
```json
{
  "models": [
    {
      "name": "string",
      "modified_at": "timestamp",
      "size": "integer"
    }
  ]
}
```

---

## 6. Model Management

### Pull a Model

Downloads a model from the Ollama library.

```bash
ollama pull gemma3
```

### List Local Models

```bash
ollama list
```

### Remove a Model

```bash
ollama rm gemma3
```

### Show Model Information

```bash
ollama show gemma3
```

### Copy a Model

```bash
ollama cp gemma3 my-gemma3
```

---

## 7. Streaming

Streaming returns partial responses as they are generated.

**Default Behavior**:
- REST API: Streaming enabled by default
- SDKs: Streaming disabled by default

### Enable Streaming

Set `stream: true` in the request.

### Streaming Response Format

Each chunk contains partial content:
```json
{
  "message": {
    "role": "assistant",
    "content": "partial_text",
    "thinking": "partial_thinking (if applicable)"
  },
  "done": false
}
```

Final chunk:
```json
{
  "done": true
}
```

### Python Streaming Example

```python
from ollama import chat

stream = chat(
  model='qwen3',
  messages=[{'role': 'user', 'content': 'What is 17 × 23?'}],
  stream=True,
)

content = ''
thinking = ''
for chunk in stream:
  if chunk.message.thinking:
    thinking += chunk.message.thinking
    print(chunk.message.thinking, end='', flush=True)
  elif chunk.message.content:
    content += chunk.message.content
    print(chunk.message.content, end='', flush=True)
```

### JavaScript Streaming Example

```javascript
import ollama from 'ollama'

const stream = await ollama.chat({
  model: 'qwen3',
  messages: [{ role: 'user', content: 'What is 17 × 23?' }],
  stream: true,
})

let content = ''
let thinking = ''

for await (const chunk of stream) {
  if (chunk.message.thinking) {
    thinking += chunk.message.thinking
    process.stdout.write(chunk.message.thinking)
  } else if (chunk.message.content) {
    content += chunk.message.content
    process.stdout.write(chunk.message.content)
  }
}
```

---

## 8. Thinking (Reasoning Traces)

Thinking-capable models emit a `thinking` field containing the reasoning trace separate from the final answer.

### Supported Thinking Models

- Qwen 3 (`qwen3`)
- GPT-OSS (`gpt-oss`) - uses levels: `low`, `medium`, `high`
- DeepSeek-v3.1 (`deepseek-v3.1`)
- DeepSeek R1 (`deepseek-r1`)
- Browse more: https://ollama.com/search?c=thinking

### Enable Thinking

**For most models**: Set `think: true`

**For GPT-OSS**: Set `think: "low"`, `think: "medium"`, or `think: "high"`

### Response Fields

- `message.thinking` (chat) or `thinking` (generate): Contains reasoning trace
- `message.content` (chat) or `response` (generate): Contains final answer

### cURL Example

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3",
  "messages": [{
    "role": "user",
    "content": "How many letter r are in strawberry?"
  }],
  "think": true,
  "stream": false
}'
```

### Python Example

```python
from ollama import chat

response = chat(
  model='qwen3',
  messages=[{'role': 'user', 'content': 'How many letter r are in strawberry?'}],
  think=True,
  stream=False,
)

print('Thinking:\n', response.message.thinking)
print('Answer:\n', response.message.content)
```

### CLI Thinking Commands

Enable thinking for a single run:
```bash
ollama run deepseek-r1 --think "Where should I visit in Lisbon?"
```

Disable thinking:
```bash
ollama run deepseek-r1 --think=false "Summarize this article"
```

Hide thinking trace while using thinking model:
```bash
ollama run deepseek-r1 --hidethinking "Is 9.9 bigger or 9.11?"
```

GPT-OSS with levels:
```bash
ollama run gpt-oss --think=low "Draft a headline"
```

Interactive session toggle:
```
/set think
/set nothink
```

**Note**: Thinking is enabled by default in CLI and API for supported models.

---

## 9. Structured Outputs

Structured outputs enforce JSON schema on model responses.

### Basic JSON Output

Set `format: "json"`:

```python
from ollama import chat

response = chat(
  model='gpt-oss',
  messages=[{'role': 'user', 'content': 'Tell me about Canada.'}],
  format='json'
)
print(response.message.content)
```

### JSON Schema Output

Pass a JSON schema to `format`:

**cURL Example**:
```bash
curl -X POST http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "gpt-oss",
  "messages": [{"role": "user", "content": "Tell me about Canada."}],
  "stream": false,
  "format": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "capital": {"type": "string"},
      "languages": {
        "type": "array",
        "items": {"type": "string"}
      }
    },
    "required": ["name", "capital", "languages"]
  }
}'
```

**Python with Pydantic**:
```python
from ollama import chat
from pydantic import BaseModel

class Country(BaseModel):
  name: str
  capital: str
  languages: list[str]

response = chat(
  model='gpt-oss',
  messages=[{'role': 'user', 'content': 'Tell me about Canada.'}],
  format=Country.model_json_schema(),
)

country = Country.model_validate_json(response.message.content)
print(country)
```

**JavaScript with Zod**:
```javascript
import ollama from 'ollama'
import { z } from 'zod'
import { zodToJsonSchema } from 'zod-to-json-schema'

const Country = z.object({
  name: z.string(),
  capital: z.string(),
  languages: z.array(z.string()),
})

const response = await ollama.chat({
  model: 'gpt-oss',
  messages: [{ role: 'user', content: 'Tell me about Canada.' }],
  format: zodToJsonSchema(Country),
})

const country = Country.parse(JSON.parse(response.message.content))
console.log(country)
```

### Structured Output Tips

1. Define schemas with Pydantic (Python) or Zod (JavaScript) for reusable validation
2. Lower temperature (e.g., `0`) for deterministic completions
3. Include the JSON schema as a string in the prompt to ground the model's response
4. Structured outputs work through OpenAI-compatible API via `response_format`

---

## 10. Vision (Multimodal)

Vision models accept images alongside text.

### CLI Usage

```bash
ollama run gemma3 ./image.png whats in this image?
```

### Image Input Formats

- **SDKs**: Accept file paths, URLs, or raw bytes
- **REST API**: Requires base64-encoded image data

### cURL Example

```bash
# 1. Download a sample image
curl -L -o test.jpg "https://upload.wikimedia.org/wikipedia/commons/3/3a/Cat03.jpg"

# 2. Encode the image
IMG=$(base64 < test.jpg | tr -d '\n')

# 3. Send to Ollama
curl -X POST http://localhost:11434/api/chat \
-H "Content-Type: application/json" \
-d '{
    "model": "gemma3",
    "messages": [{
    "role": "user",
    "content": "What is in this image?",
    "images": ["'"$IMG"'"]
    }],
    "stream": false
}'
```

### Python Example

```python
from ollama import chat

path = '/path/to/image.jpg'

response = chat(
  model='gemma3',
  messages=[
    {
      'role': 'user',
      'content': 'What is in this image? Be concise.',
      'images': [path],
    }
  ],
)

print(response.message.content)
```

### JavaScript Example

```javascript
import ollama from 'ollama'

const imagePath = '/absolute/path/to/image.jpg'
const response = await ollama.chat({
  model: 'gemma3',
  messages: [
    { role: 'user', content: 'What is in this image?', images: [imagePath] }
  ],
  stream: false,
})

console.log(response.message.content)
```

### Vision with Structured Outputs

```python
from ollama import chat
from pydantic import BaseModel
from typing import Literal, Optional

class Object(BaseModel):
  name: str
  confidence: float
  attributes: str

class ImageDescription(BaseModel):
  summary: str
  objects: list[Object]
  scene: str
  colors: list[str]
  time_of_day: Literal['Morning', 'Afternoon', 'Evening', 'Night']
  setting: Literal['Indoor', 'Outdoor', 'Unknown']
  text_content: Optional[str] = None

response = chat(
  model='gemma3',
  messages=[{
    'role': 'user',
    'content': 'Describe this photo and list the objects you detect.',
    'images': ['path/to/image.jpg'],
  }],
  format=ImageDescription.model_json_schema(),
  options={'temperature': 0},
)

image_description = ImageDescription.model_validate_json(response.message.content)
print(image_description)
```

---

## 11. Embeddings

Embeddings convert text into numeric vectors for semantic search, retrieval, and RAG pipelines.

### Recommended Embedding Models

- `embeddinggemma`
- `qwen3-embedding`
- `all-minilm`

### Generate Single Embedding

**CLI**:
```bash
ollama run embeddinggemma "Hello world"
```

Or via pipe:
```bash
echo "Hello world" | ollama run embeddinggemma
```

**cURL**:
```bash
curl -X POST http://localhost:11434/api/embed \
  -H "Content-Type: application/json" \
  -d '{
    "model": "embeddinggemma",
    "input": "The quick brown fox jumps over the lazy dog."
  }'
```

**Python**:
```python
import ollama

single = ollama.embed(
  model='embeddinggemma',
  input='The quick brown fox jumps over the lazy dog.'
)
print(len(single['embeddings'][0]))  # vector length
```

**JavaScript**:
```javascript
import ollama from 'ollama'

const single = await ollama.embed({
  model: 'embeddinggemma',
  input: 'The quick brown fox jumps over the lazy dog.',
})
console.log(single.embeddings[0].length) // vector length
```

### Generate Batch Embeddings

Pass an array of strings to `input`:

**Python**:
```python
import ollama

batch = ollama.embed(
  model='embeddinggemma',
  input=[
    'The quick brown fox jumps over the lazy dog.',
    'The five boxing wizards jump quickly.',
    'Jackdaws love my big sphinx of quartz.',
  ]
)
print(len(batch['embeddings']))  # number of vectors
```

### Embedding Tips

- Use cosine similarity for semantic search
- Use the same embedding model for indexing and querying
- Vectors are L2-normalized (unit-length)

---

## 12. Tool Calling (Function Calling)

Tool calling allows models to invoke functions and incorporate results into responses.

### Tool Definition Format

```json
{
  "type": "function",
  "function": {
    "name": "function_name",
    "description": "Description of what the function does",
    "parameters": {
      "type": "object",
      "required": ["param1"],
      "properties": {
        "param1": {
          "type": "string",
          "description": "Description of param1"
        }
      }
    }
  }
}
```

### Single Tool Call

**cURL - Initial Request**:
```bash
curl -s http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "qwen3",
  "messages": [{"role": "user", "content": "What is the temperature in New York?"}],
  "stream": false,
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_temperature",
        "description": "Get the current temperature for a city",
        "parameters": {
          "type": "object",
          "required": ["city"],
          "properties": {
            "city": {"type": "string", "description": "The name of the city"}
          }
        }
      }
    }
  ]
}'
```

**Response with Tool Call**:
```json
{
  "message": {
    "role": "assistant",
    "tool_calls": [
      {
        "type": "function",
        "function": {
          "index": 0,
          "name": "get_temperature",
          "arguments": {"city": "New York"}
        }
      }
    ]
  }
}
```

**cURL - Follow-up with Tool Result**:
```bash
curl -s http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "qwen3",
  "messages": [
    {"role": "user", "content": "What is the temperature in New York?"},
    {
      "role": "assistant",
      "tool_calls": [
        {
          "type": "function",
          "function": {
            "index": 0,
            "name": "get_temperature",
            "arguments": {"city": "New York"}
          }
        }
      ]
    },
    {"role": "tool", "tool_name": "get_temperature", "content": "22°C"}
  ],
  "stream": false
}'
```

### Python Tool Calling

The Python SDK automatically parses functions as tool schemas:

```python
from ollama import chat

def get_temperature(city: str) -> str:
  """Get the current temperature for a city
  
  Args:
    city: The name of the city

  Returns:
    The current temperature for the city
  """
  temperatures = {
    "New York": "22°C",
    "London": "15°C",
    "Tokyo": "18°C",
  }
  return temperatures.get(city, "Unknown")

messages = [{"role": "user", "content": "What is the temperature in New York?"}]

# Pass functions directly as tools
response = chat(model="qwen3", messages=messages, tools=[get_temperature], think=True)

messages.append(response.message)
if response.message.tool_calls:
  call = response.message.tool_calls[0]
  result = get_temperature(**call.function.arguments)
  messages.append({"role": "tool", "tool_name": call.function.name, "content": str(result)})

  final_response = chat(model="qwen3", messages=messages, tools=[get_temperature], think=True)
  print(final_response.message.content)
```

### Parallel Tool Calling

Models can request multiple tool calls simultaneously. Execute all tools and return all results:

```python
from ollama import chat

def get_temperature(city: str) -> str:
  temperatures = {"New York": "22°C", "London": "15°C", "Tokyo": "18°C"}
  return temperatures.get(city, "Unknown")

def get_conditions(city: str) -> str:
  conditions = {"New York": "Partly cloudy", "London": "Rainy", "Tokyo": "Sunny"}
  return conditions.get(city, "Unknown")

messages = [{'role': 'user', 'content': 'What are the current weather conditions and temperature in New York and London?'}]

response = chat(model='qwen3', messages=messages, tools=[get_temperature, get_conditions], think=True)

messages.append(response.message)
if response.message.tool_calls:
  for call in response.message.tool_calls:
    if call.function.name == 'get_temperature':
      result = get_temperature(**call.function.arguments)
    elif call.function.name == 'get_conditions':
      result = get_conditions(**call.function.arguments)
    else:
      result = 'Unknown tool'
    messages.append({'role': 'tool', 'tool_name': call.function.name, 'content': str(result)})

  final_response = chat(model='qwen3', messages=messages, tools=[get_temperature, get_conditions], think=True)
  print(final_response.message.content)
```

### Multi-Turn Tool Calling (Agent Loop)

Implement an agent loop for iterative tool calling:

```python
from ollama import chat, ChatResponse

def add(a: int, b: int) -> int:
  """Add two numbers"""
  return a + b

def multiply(a: int, b: int) -> int:
  """Multiply two numbers"""
  return a * b

available_functions = {
  'add': add,
  'multiply': multiply,
}

messages = [{'role': 'user', 'content': 'What is (11434+12341)*412?'}]
while True:
    response: ChatResponse = chat(
        model='qwen3',
        messages=messages,
        tools=[add, multiply],
        think=True,
    )
    messages.append(response.message)
    
    if response.message.tool_calls:
        for tc in response.message.tool_calls:
            if tc.function.name in available_functions:
                result = available_functions[tc.function.name](**tc.function.arguments)
                messages.append({'role': 'tool', 'tool_name': tc.function.name, 'content': str(result)})
    else:
        # Exit loop when no more tool calls
        break

print(response.message.content)
```

### Tool Calling with Streaming

Accumulate partial fields during streaming:

```python
from ollama import chat

def get_temperature(city: str) -> str:
  temperatures = {'New York': '22°C', 'London': '15°C'}
  return temperatures.get(city, 'Unknown')

messages = [{'role': 'user', 'content': "What is the temperature in New York?"}]

while True:
  stream = chat(
    model='qwen3',
    messages=messages,
    tools=[get_temperature],
    stream=True,
    think=True,
  )

  thinking = ''
  content = ''
  tool_calls = []

  for chunk in stream:
    if chunk.message.thinking:
      thinking += chunk.message.thinking
    if chunk.message.content:
      content += chunk.message.content
    if chunk.message.tool_calls:
      tool_calls.extend(chunk.message.tool_calls)

  # Append accumulated fields
  if thinking or content or tool_calls:
    messages.append({'role': 'assistant', 'thinking': thinking, 'content': content, 'tool_calls': tool_calls})

  if not tool_calls:
    break

  for call in tool_calls:
    if call.function.name == 'get_temperature':
      result = get_temperature(**call.function.arguments)
    else:
      result = 'Unknown tool'
    messages.append({'role': 'tool', 'tool_name': call.function.name, 'content': result})
```

---

## 13. Web Search API

Ollama provides web search and web fetch APIs for augmenting models with current information.

**Authentication Required**: API key from https://ollama.com/settings/keys

### Web Search Endpoint

**Endpoint**: `POST https://ollama.com/api/web_search`

**Request Body**:
```json
{
  "query": "string (required)",
  "max_results": "integer (optional, default: 5, max: 10)"
}
```

**Response**:
```json
{
  "results": [
    {
      "title": "string",
      "url": "string",
      "content": "string"
    }
  ]
}
```

**cURL Example**:
```bash
curl https://ollama.com/api/web_search \
  --header "Authorization: Bearer $OLLAMA_API_KEY" \
  -d '{
    "query":"what is ollama?"
  }'
```

**Python Example**:
```python
import ollama
response = ollama.web_search("What is Ollama?")
print(response)
```

**JavaScript Example**:
```typescript
import { Ollama } from "ollama";

const client = new Ollama();
const results = await client.webSearch("what is ollama?");
console.log(JSON.stringify(results, null, 2));
```

### Web Fetch Endpoint

**Endpoint**: `POST https://ollama.com/api/web_fetch`

**Request Body**:
```json
{
  "url": "string (required)"
}
```

**Response**:
```json
{
  "title": "string",
  "content": "string",
  "links": ["array of URLs"]
}
```

**cURL Example**:
```bash
curl --request POST \
  --url https://ollama.com/api/web_fetch \
  --header "Authorization: Bearer $OLLAMA_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
      "url": "ollama.com"
  }'
```

**Python Example**:
```python
from ollama import web_fetch

result = web_fetch('https://ollama.com')
print(result)
```

**JavaScript Example**:
```typescript
import { Ollama } from "ollama";

const client = new Ollama();
const fetchResult = await client.webFetch("https://ollama.com");
console.log(JSON.stringify(fetchResult, null, 2));
```

### Building a Search Agent

```python
from ollama import chat, web_fetch, web_search

available_tools = {'web_search': web_search, 'web_fetch': web_fetch}

messages = [{'role': 'user', 'content': "what is ollama's new engine"}]

while True:
  response = chat(
    model='qwen3:4b',
    messages=messages,
    tools=[web_search, web_fetch],
    think=True
  )
  
  messages.append(response.message)
  
  if response.message.tool_calls:
    for tool_call in response.message.tool_calls:
      function_to_call = available_tools.get(tool_call.function.name)
      if function_to_call:
        args = tool_call.function.arguments
        result = function_to_call(**args)
        # Truncate result for limited context
        messages.append({
          'role': 'tool',
          'content': str(result)[:2000 * 4],
          'tool_name': tool_call.function.name
        })
  else:
    break

print(response.message.content)
```

### MCP Server Integration

Ollama web search can be used as an MCP server:

**Cline Configuration** (`~/.cline/mcp_servers.json`):
```json
{
  "mcpServers": {
    "web_search_and_fetch": {
      "type": "stdio",
      "command": "uv",
      "args": ["run", "path/to/web-search-mcp.py"],
      "env": { "OLLAMA_API_KEY": "your_api_key_here" }
    }
  }
}
```

**Codex Configuration** (`~/.codex/config.toml`):
```toml
[mcp_servers.web_search]
command = "uv"
args = ["run", "path/to/web-search-mcp.py"]
env = { "OLLAMA_API_KEY" = "your_api_key_here" }
```

---

## 14. CLI Commands

### Core Commands

| Command | Description |
|---------|-------------|
| `ollama run <model>` | Run a model interactively |
| `ollama pull <model>` | Download a model |
| `ollama push <model>` | Push a model to the registry |
| `ollama list` | List downloaded models |
| `ollama rm <model>` | Remove a model |
| `ollama cp <source> <dest>` | Copy a model |
| `ollama show <model>` | Show model information |
| `ollama serve` | Start the Ollama server |
| `ollama signin` | Sign in to Ollama account |
| `ollama launch` | Launch coding tool integration |

### Run Command Options

```bash
ollama run <model> [prompt] [options]
```

**Options**:
- `--think` / `--think=false`: Enable/disable thinking
- `--think=low|medium|high`: Set thinking level (GPT-OSS)
- `--hidethinking`: Hide thinking trace
- `./path/to/image`: Include image for vision models

### Interactive Session Commands

| Command | Description |
|---------|-------------|
| `/set think` | Enable thinking |
| `/set nothink` | Disable thinking |
| `/exit` | Exit session |
| `/help` | Show help |

### Launch Command Options

```bash
ollama launch [tool] [options]
```

**Options**:
- `--model <model>`: Specify model to use
- `--config`: Configure without launching

**Supported Tools**:
- `claude`: Claude Code
- `opencode`: OpenCode
- `codex`: OpenAI Codex
- `droid`: Factory Droid

---

## 15. Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OLLAMA_API_KEY` | API key for cloud access | None |
| `OLLAMA_HOST` | Server host address | `http://localhost:11434` |

### Request Options

Pass via `options` field in API requests:

```json
{
  "options": {
    "temperature": 0.7,
    "num_ctx": 32000,
    "top_p": 0.9,
    "top_k": 40
  }
}
```

| Option | Type | Description |
|--------|------|-------------|
| `temperature` | float | Sampling temperature (0.0-2.0) |
| `num_ctx` | integer | Context window size |
| `top_p` | float | Top-p sampling |
| `top_k` | integer | Top-k sampling |

---

## 16. Limits and Constraints

### Context Length

- Context length varies by model
- Increase context for search agents: recommend ~32000 tokens minimum
- Cloud models run at full context length

### Web Search Limits

- `max_results`: Default 5, maximum 10

### Embedding Vectors

- Vector dimensions: typically 384-1024 depending on model
- Vectors are L2-normalized

### Cloud API Rate Limits

- Specific rate limits depend on account tier
- API key required for all cloud endpoints

---

## 17. Security Notes

### API Key Management

- Create API keys at: https://ollama.com/settings/keys
- Store API keys securely in environment variables
- Do not commit API keys to version control

### Local Server Security

- Default server binds to localhost only
- External access requires explicit configuration
- Consider firewall rules for production deployments

### Authentication Headers

For cloud API access, always include:
```
Authorization: Bearer $OLLAMA_API_KEY
```

---

## Quick Reference

### Endpoint Summary

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/chat` | POST | Chat completion |
| `/api/generate` | POST | Text generation |
| `/api/embed` | POST | Generate embeddings |
| `/api/tags` | GET | List models |
| `/api/pull` | POST | Download model |
| `/api/push` | POST | Upload model |
| `/api/delete` | DELETE | Remove model |
| `/api/show` | POST | Model details |
| `/api/copy` | POST | Copy model |
| `/api/web_search` | POST | Web search (cloud only) |
| `/api/web_fetch` | POST | Fetch webpage (cloud only) |

### SDK Quick Reference

**Python**:
```python
from ollama import chat, embed, web_search, web_fetch, Client

# Basic chat
response = chat(model='gemma3', messages=[...])

# With client configuration
client = Client(host="https://ollama.com", headers={...})
response = client.chat(model='gpt-oss:120b', messages=[...])

# Embeddings
embeddings = embed(model='embeddinggemma', input='text')

# Web search
results = web_search("query")
```

**JavaScript**:
```javascript
import ollama from 'ollama'
import { Ollama } from 'ollama'

// Basic chat
const response = await ollama.chat({ model: 'gemma3', messages: [...] })

// With client configuration
const client = new Ollama({ host: 'https://ollama.com', headers: {...} })
const response = await client.chat({ model: 'gpt-oss:120b', messages: [...] })

// Embeddings
const embeddings = await ollama.embed({ model: 'embeddinggemma', input: 'text' })

// Web search
const results = await client.webSearch("query")
```

---

**Document Version**: Based on Ollama documentation as of January 2026  
**Source**: https://docs.ollama.com
