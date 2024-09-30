[[/images/ghwiki-header-img4.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

This wiki page for useful links on Generative A.I. technology, systems, tools, and research & analysis.

Unless stated, all detailed are Open-source software (OSS/FOSS)

```
'*' = marks those I use and would recommend taking a look at.
```

## Table of Contents

- [Table of Contents](#table-of-contents)
- [AI Models](#ai-models)
- [LLM Leader-boards](#llm-leader-boards)
  - [Table of LLM Models](#table-of-llm-models)
- [End-User Applications (LLM Interaction)](#end-user-applications-llm-interaction)
  - [Desktop](#desktop)
  - [Web App](#web-app)
  - [Coding Assistants](#coding-assistants)
- [Application Development Platforms with LLM](#application-development-platforms-with-llm)
  - [Locally Hosted](#locally-hosted)
  - [3rd Party Hosted](#3rd-party-hosted)
- [LLM Training and Fine-tuning](#llm-training-and-fine-tuning)
- [LLM Infrastructure](#llm-infrastructure)
  - [System Development (Local Host)](#system-development-local-host)
  - [Systems Development (Remote Host)](#systems-development-remote-host)
  - [Local LLM Server Hosting](#local-llm-server-hosting)
  - [Remote LLM Server Hosting](#remote-llm-server-hosting)
  - [Vector Databases (for RAG)](#vector-databases-for-rag)
- [To-do List](#to-do-list)
  - [Completed To-do](#completed-to-do)
 
***

## AI Models

## LLM Leader-boards

- [Aider Leader-board](https://aider.chat/docs/leaderboards) Aider is a well regarded code assistant; the ranking table is focused towards this use case.
- [LMSYS Leader-board](https://chat.lmsys.org/?leaderboard) Ranking is based of blind side-bys-de human evaluation. So is a good ranking of purely human opinion, so covers intrinsically, many aspects which we value in an AI model.
- [Bigcode Bench](https://bigcode-bench.github.io) Evaluates LLMs with practical and challenging programming tasks.

### Table of LLM Models

Below is a list of models which I have come across that have been noted by others (usually from Huggingface or Reddit). All LLM models below have been released to the public, and can be hosted locally.

_Embedding models_ are specialist AI models dedicated to creating embeddings. They are used with Vector databases and the RAG process._

| LLM NAME                                                              | PARAMETER | FILE SIZE | CONTEXT SIZE | RELEASE DATE | DESCRIPTION                                                                    |
| :-------------------------------------------------------------------- | --------- | --------- | ------------ | ------------ | :----------------------------------------------------------------------------- |
| [Granite Code 3B](https://ollama.com/library/granite-code:3b)         | 3B        | 2.0GB     | 2K           | May-24       | By IBM. Best for code completion tasks                                         |
| [Granite](https://github.com/ibm-granite/granite-code-models)         | 8B        | 4.6GB     | 8.192K       | May-24       | By IBM. For code generation, code explanation, code fixing etc.                | 
| [Llama3.1](https://ollama.com/library/llama3.1)                       | 8B        | 4.7GB     | 128K         | Jul-24       | By Meta. 70B (40GB) and 405B (231GB) also available                            |
| [Llama3 Instruct](https://ollama.com/library/llama3)                  | 8B        | 4.7GB     | -            | -            | By Meta. 8B is the budget mode from its latest release                         |
| [Mistral 7B](https://ollama.com/library/mistral)                      | 7.3B      | 4.1GB     | 4k           | Sep-23       | General purpose AI                                                             |
| [Mistral NeMo](https://ollama.com/library/mistral-nemo)               | 12B       | 7.1GB     | 128K         | Jul-24       | General purpose AI                                                             |
| [Openhermes v2.5](https://ollama.com/library/openhermes)              | 7.24B     | 4.1GB     | 8.192K       | Feb-23       | Fine-tuned by Teknium on Mistral with fully open datasets                      |
| [Phi 3.5](https://ollama.com/library/phi3.5)                          | 3.82B     | 2.2GB     | 128K         | Aug-24       | By Microsoft. Very safe. Lightweight, state-of-the-art open model              |
| [Phi 3.1 Mini 128K](https://huggingface.co/lmstudio-community/Phi-3.1-mini-128k-instruct-GGUF) | 3.8B | 1.8GB | 128K | July-24 | By Microsoft. Additional post-training data massive improvements across a range of benchmarks |
| [~~Phi 3 Mini 4K~~](https://ollama.com/library/phi3)                  | 3.8B      | 2.3GB     | 4K           | -            | By Microsoft. Update to the Phi 3 model.                                       |
| [~~Phi 3 Small~~](https://ollama.com/library/phi3)                    | 3.8B      | 2.3GB     | -            | -            | Microsofts new small, but powerful (equiv. GPT 3.5)                            |
| [Qwen2](https://github.com/QwenLM/Qwen2)                              | 7B / 1.5B | 4.4GB     | -            | July-24      | Range of models. 1.5B model suitable for IDE code completion                   |
| [Wizard LM2](https://ollama.com/library/wizardlm2)                    | 7B        | 4.1GB     | -            | May-24       | By Microsoft. Previous fastest model (worst reasoning in WLM2 range)           |
| [Yi Coder](https://ollama.com/library/yi-coder)                       | 8.83B     | 5.0GB     | 128K         | Sep-24       | Current no.1, state-of-the-art coding performance, fewer than 10 b parameters  |
| [Yi v1.5](https://ollama.com/library/yi)                              | 6B        | 3.5GB     | -            | May-24       | OSS LLM from 01.AI, it was trained on 3 trillion tokens of data                |
| :-------------------------------------------------------------------- | --------- | --------- | ------------ | ------------ | :----------------------------------------------------------------------------- |
| [Autocoder](https://ollama.com/rouge/autocoder-s-6.7b)                | 6.7B      | 7.2GB     | -            | -            | Its highest test score is for coding in: Python                                |
| [CodeGeex4](https://huggingface.co/THUDM/codegeex4-all-9b)            | 9B        | 5.5GB     | 128k         | Jul-24       | Currently it is highest scoring sub 10B param model for coding                 | 
| [CodeGemma 2B](https://ollama.com/library/codegemma:2b)               | 2B        | 1.6GB     | 8K           | May-24       | By Google. 2B model is ideal for IDE code auto-completion                      |
| [Codegemma Instruct](https://ollama.com/library/codegemma)            | 7B        | 5.0GB     | -            | -            | -                                                                              | 
| [CodeQwen 2.0](https://ollama.com/library/codeqwen)                   | 7B        | 4.4GB     | -            | -            | Its highest test score is for coding in: _JS_                                  |
| [Codestral](https://mistral.ai/news/codestral/)                       | 22B       | 13GB      | -            | -            | VG for Python. Mistrals first model focused on code gen. N.B. needs GPU        |
| [Deepseek v2.5](https://huggingface.co/deepseek-ai/DeepSeek-V2.5)     | 236B      | N/A       | 128K         | Sept-24      | NOT LOCAL HOST. Best value, low cost and top tier for coding                   |
| ~~DeepSeek-Coder-V2.1(0724)~~                                         | 16B       | 8.9GB     | 128k         | June-24      | Aider.chat ranks it second best model for coding related tasks. as at release  |
| [~~Deepseek-coder v2~~](https://ollama.com/library/deepseek-coder-v2) | 16B       | 8.9GB     | -            | July-24      | Now former best coding model (July 2024), requires a large capacity GPU        |
| [~~Deepseek-coder~~](https://ollama.com/library/deepseek-coder)       | 6.7B      | 3.8GB     | -            | -            | -                                                                              | 
| :-------------------------------------------------------------------- | --------- | --------- | ------------ | ------------ | :----------------------------------------------------------------------------- |
| [MiniCPM v2.6](https://huggingface.co/openbmb/MiniCPM-V-2_6)          | 8B        | 5.5GB     | N/A          | Aug-24       | Vision model. Multimodal LLMs (MLLMs) designed for vision-language             |
| :-------------------------------------------------------------------- | --------- | --------- | ------------ | ------------ | :----------------------------------------------------------------------------- |
| [All-minilm](https://ollama.com/library/all-minilm)                   | 22M       | 45MB      | -            | -            | Embedding (RAG) model                                                          |
| [Mxbai-embed-large](https://ollama.com/library/mxbai-embed-large)     | 335M      | 669MB     | -            | -            | Embedding (RAG) model                                                          |
| [Nomic-embed-text](https://ollama.com/library/nomic-embed-text)       | 137M      | 274MB     | -            | -            | Embedding (RAG) model                                                          |

_N.B. mxbai needs a custom system prompt 'Represent this sentence for searching relevant passages: A man is eating a piece of bread'._

## End-User Applications (LLM Interaction)

### Desktop

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [AI Chat](https://github.com/sigoden/aichat) | CLI tool featuring Chat-REPL, Shell Assistant, RAG, AI tools & agents |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) * | Desktop UI with RAG capabilities for local LLM |
| [ChatGPTerminator](https://github.com/AineeJames/ChatGPTerminator) | - |
| [Danswer AI](https://www.danswer.ai) | Self hostable AI assistant (OSS) |
| [Fabric](https://github.com/danielmiessler/fabric) | AI assistant with crowd sourced prompt patterns |
| [Kotaemon](https://github.com/Cinnamon/kotaemon) | RAG-based (load your own documents to embed ready for AI use) chat app. Supports local LLM. |
| [Msty](https://msty.app) | Top tier. Desktop app for LLM chat, add documents, transcribe audio to text.z |
| [PromptMixer](https://www.promptmixer.dev) * | Desktop UI with decent prompt text management |
| [ShellGPT](https://github.com/TheR1D/shell_gpt) | Add LLM access and use within the terminal |
| [Verba](https://github.com/weaviate/Verba) | Desktop UI with RAG capabilities to local LLM chat |

### Web App

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [ChatGPT (OpenAI)](https://chat.openai.com) | No.2  |
| [Claude (Anthropic)](https://claude.ai/chats) * | v3.5 is the new leader, especially for code gen. |
| [Codestral Mamba](https://mistral.ai/news/codestral-mamba) | Model is using a different technique to current, much smaller size |
| [Google AI Studio](https://aistudio.google.com) * | Prototype text-based prompts, access v.2.0 Gemma |
| [Gemma (Google)](https://gemini.google.com/app) | v1.5 models, ability to analyse / create images. |
| [GroqAI](https://console.groq.com/playground) * | AI Playground with fast inferrence. |
| [Humata (Tilda)](https://www.humata.ai) | Model focused on the person, natural and realistic text. |
| [HuggingFace Chat](https://huggingface.co/chat) * | Playground allowing access to a wide range of hosted models. |
| [HuggingFace Spaces: Whisper Web](https://huggingface.co/spaces/Xenova/whisper-web) | Voice transcription from mic, file or url |
| [Perplexity (Perplexity)](https://www.perplexity.ai) | Solid AI offering |
| [Pi (Inflection AI)](https://pi.ai) | Interesting and original text analysis ability |
| [Mistral AI (Mistral)](https://chat.mistral.ai/chat) | Very competant model |

### Coding Assistants

_Standalone tools, and IDE extensions (code autocompletion) etc.._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Aider](https://aider.chat) | A Tier. Terminal CLI, pair program with LLMs, builds a tree map of the repo to improve AI responses |
| [Amazon Q Developer](https://aws.amazon.com/q/developer) | Amazons developer assistant, use in VSCodium and derivatives |
| [CodeGPT](https://codegpt.co) | Extension for VSCode allows code with AI |
| [CodiumAI](https://www.codium.ai) | Spidermen 👇 pointing meme. Different companies, very similarly named |
| [Codeium](https://codeium.com) | Spidermen 👆 pointing meme. Different companies, very similarly named |
| [Git Co-Pilot](https://github.com/github-copilot) | by Git and Microsoft |
| Claude Dev | A Tier |
| [Cody](https://sourcegraph.com/cody) | by Sourcegraph |
| [Continue Dev](https://www.continue.dev) * | A Tier. IDE extension. Use local LLM e.g. Ollama, and remote LLMs |
| [Cursor IDE](https://www.cursor.com) * | Inbuild AI for autocomplete, access external AI via API including Ollama local models |
| Devika | |
| [Gemini UI-to-Code](https://github.com/Doriandarko/gemini-ui-to-code) | Streamlit app to convert images of UI designs into code |
| [Google Code Transformer](https://labs.google.com/code/transformer) | Very competant model, free access level is generous |
| Omni Engineer | |
| [Pear AI](https://trypear.ai) | IDE with built-in AI interaction |
| RapidPages | - |
| [Sourcery ](https://sourcery.ai/)| Python, JS and TS AI code assistant, free for public open source |
| [Tabby](https://github.com/TabbyML/tabby) | Self-hosted AI coding assistant (OSS) |
| [Tabnine](https://www.tabnine.com) * | Independent company, one of the first. Free autocompletion functionality for public repos |
| [Twinny](https://github.com/rjmacarthy/twinny) * | A Tier. Private, code-completion plugin for VSCode, only uses local hosted LLMs (OSS)  |
| [Vanna](https://vanna.ai) | Python RAG (Retrieval-Augmented Generation) framework for SQL generation (OSS) |
| [Zed AI](https://zed.dev) |  |

## Application Development Platforms with LLM

### Locally Hosted

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Agenta](https://agenta.ai) | LLM development platform, docker hostable |
| [AgentScope](https://github.com/modelscope/agentscope) | Build multi-agent applications (OSS) |
| [ChainForge](https://chainforge.ai) * | LLM prompt engineering tool (OSS) |
| [CodeAct Agent](https://github.com/xingyaoww/code-act) | Coding agent, uses Mistral |
| [Cognita](https://github.com/truefoundry/cognita) | RAG framework for building modular applications (OSS) |
| [CoPilotKit](https://github.com/CopilotKit/CopilotKit) | Incorporate AI into custom applications (OSS) |
| [CrewAI](https://www.crewai.com) | Multi-agent automation |
| [DSpy](https://github.com/stanfordnlp/dspy) | Python framework for algorithmically optimizing LM prompts and weights |  
| [Flowise](https://github.com/FlowiseAI/Flowise) | Low code LLM application builder (OSS) |
| [GorillaLLM](https://github.com/ShishirPatil/gorilla) | API 'link list' for LLM and Agents to access as 'function calls' |
| [GPTCache](https://github.com/zilliztech/GPTCache) | Semantic cache for LLMs |
| [LAgent](https://github.com/InternLM/lagent) | Lightweight framework for LLM-based agent development |
| [Ollama Grid Search](https://github.com/dezoito/ollama-grid-search) | Desktop app supporting LLM evaluation of models, prompts, inferencing |
| [OpenAOE](https://github.com/InternLM/OpenAOE) | Chat with multiple LLMs at the same time aka _LLM group chat_ | 
| [OpenDevin](https://opendevin.github.io/OpenDevin) | Autonomous app.dev agent |
| [OpenPrompt](https://github.com/thunlp/OpenPrompt) | Add Python library |
| [Promptflow](https://github.com/microsoft/promptflow) | Dev tools for E2E creation of LLM-based AI apps |
| [PromptFoo](https://www.promptfoo.dev) | Testing system inc. triggered in CI/CD, for the process of LLM evaluation (OSS) | 
| [Phidata](https://pypi.org/project/phidata) | framework for building AI Agents with memory storage, contextual knowledge |
| [Tasking AI](https://www.tasking.ai) | LLM application development |

### 3rd Party Hosted

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Amazon Bedrock](https://aws.amazon.com/bedrock) | Build with foundation models |
| [Dify.ai](https://www.dify.ai) | LLM app dev platform with RAG, Agents, and LLMOps process |
| [Klu](https://klu.ai) | Collaborative prompt engineering |
| [Lambda AI Stack](https://lambdalabs.com/) | AI training envs, managed upgrades for: PyTorch®, TensorFlow, CUDA, cuDNN etc. |
| [LangChain](https://www.langchain.com)| A framework to easily construct LLM‑powered apps. |
| [LangSmith](https://www.langchain.com/langsmith) | Build LLM powered applications |
| [Lightning AI Studio](https://lightning.ai) |  Run AI from external resource, zero setup, 22 Free GPU hours/month  |
| [LLMOPS](https://www.comet.com/site/products/llmops) | Evaluate LLM output |
| [Nebius](https://nebius.ai/) | - |
| [Promptchainer](https://promptchainer.io) | Visual flow builder for AI flow creation, chain prompts |
| [Promptmetheus.com](https://promptmetheus.com) | - |
| [Promptlayer](https://promptlayer.com) | Manage prompts, evaluate models and oversight of chat usage |
| [Release.ai](https://release.ai) | AI Development and Deployment platform for private AI apps |
| [Restack](https://www.restack.io/) | - |
| [Together AI](https://www.together.ai) | - |
| [VectorShift](https://vectorshift.ai) | No-Low Code to build AI focused apps and workflows |

## LLM Training and Fine-tuning

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Amazon SageMaker](https://aws.amazon.com/sagemaker) | Build, train, and deploy machine learning models at scale |
| [Lightning AI Studio](https://lightning.ai) |  Cloud hosted e2e AI services, training to LLMApp dev. Zero setup, 22 Free GPU hours/month  |
| [NanoGPT](https://github.com/karpathy/nanoGPT) | Lightweight system for training and fine-tuning up to medium size GPT |
| [NVIDIA AI Workbench](https://www.nvidia.com/en-us/deep-learning-ai/solutions/data-science/workbench/) | Free to access LLMApp development, AI training/tuning |

## LLM Infrastructure

### System Development (Local Host)

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Autogen](https://github.com/microsoft/autogen) | Microsoft framework to create multiple agents with LLM access |
| [LMDeploy](https://github.com/InternLM/lmdeploy) | Deploy and serve LLMs. Test data faster than vLLM |
| [Ollama Python library](https://github.com/ollama/ollama-python) | Integrate Python 3.8+ projects with Ollama |
| [RouteLLM](https://github.com/lm-sys/RouteLLM) | Framework for serving and evaluating LLM routers  |
| [Semantic text splitter](https://pypi.org/project/semantic-text-splitter/) | Python chunking by semantics, for RAG method |
| [Semchunk](https://github.com/umarbutler/semchunk) | Semantic chunking of text (used in LLM RAG method) |
| [Text-splitter](https://github.com/benbrandt/text-splitter) | Semantic chunking of text (used in LLM RAG method) |
| [Vector Admin](https://github.com/Mintplex-Labs/vector-admin) * | Manage datasets within LLM RAG db instances |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput, memory-efficient inference engine. [Journal Paper](https://arxiv.org/abs/2309.06180) |

### Systems Development (Remote Host)

| SYSTEM NAME                          | DESCRIPTION                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| [Embedchain](https://embedchain.ai/) | Supports creation of RAG LLMApp. Create embedded data 'chunking', stores in vector db |

### Local LLM Server Hosting

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Gollama](https://github.com/sammcj/gollama) | Dashboard for managing local hosted Ollama models |
| [gpt4all.cpp](https://github.com/zanussbaum/gpt4all.cpp) | Run "Assistant-Tuned Chat-Style LLM". I have not used. |
| [LocalAI](https://localai.io) | OSS backend |
| [llama.cpp](https://github.com/ggerganov/llama.cpp) | For models coming from Meta, and its fine-tuned derivatives.  |
| [LM Studio](https://lmstudio.ai) * | OSS backend |
| [NVIDIA ChatRTX](https://www.nvidia.com/en-gb/ai-on-rtx/chatrtx) | LLM on a GFX card |
| [Oobabooga](https://github.com/oobabooga/text-generation-webui) | OSS backend |
| [Ollama](https://ollama.com) * | LLM host backend, as of v0.2 (July) concurrency is enabled! Run multiple models in parallel, great for agentic setup (OSS) |
| [OpenLLM](https://github.com/bentoml/OpenLLM) | Run OSS LLM, OpenAI-compatible API endpoints |

### Remote LLM Server Hosting

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Anyscale](https://www.anyscale.com/) | AI compute platform |
| [Paperspace](https://www.paperspace.com) | AI GPU platform |
| [Run Diffusion](https://rundiffusion.com) | AI compute platform for Stable Diffusion (image) models |
| [Vast AI](https://vast.ai) | AI compute hosting |

### Vector Databases (for RAG)

_Vector databases_ are required for _Retrieval-Augmentation-Generation (RAG)_, this methodology uses embedding models to processing documents/files, with the resulting file stored in Vector databases._

N.B. LLMs using RAG, are called _Retrieval-augmented language models (RALMs)_

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Chroma Db](https://www.trychroma.com) | Local bare-metal or container (OSS) |
| [Pinecone](https://www.pinecone.io) |(OSS) |
| [LanceDb](https://lancedb.com) | Embedded vector db (OSS), good for local storage by a LLMApp |
| [Milvus](https://milvus.io/) | Easily installed (via PIP) vector database (OSS) |
| [OpenSearch](https://opensearch.org/platform/search/vector-database.html) | Combines vector with traditional lexical, and hybrid search and analytic (OSS) |
| [PgVector](https://github.com/pgvector/pgvector) | Vector model addon to PostgreSQL |
| [Vespa](https://github.com/vespa-engine/vespa) | Db allows distributed inference, plus organize vectors, tensors, text, and structured data. |

***

## To-do List

- [ ] [OpenRouter](https://openrouter.ai/) -  unified interface for leveraging various Large Language Models (LLMs)
- [ ] Add [TLDRaw](https://makereal.tldraw.com) - Converts drawings / images to HTML
- [ ] Add [LangFlow](https://www.langflow.org) - LangChain GUI, designed with react-flow for prototyping AI flows
- [ ] Add [LangFuse](https://github.com/langfuse) - LLM engineering platform, Docker-ready (OSS)
- [ ] Add [LangGraph](https://langchain-ai.github.io/langgraph) - Build language agents as graphs
- [ ] Add [Plandex](https://github.com/plandex-ai/plandex) - Terminal-based AI programming engine (OSS)
- [ ] Add [IllaBuilder](https://github.com/illacloud/illa-builder) -
- [ ] Add [OpenUI](https://github.com/wandb/openui)
- [ ] Add [OpenAgents](https://github.com/xlang-ai/OpenAgents)
- [ ] Add [Firecrawl](https://github.com/mendableai/firecrawl) - Convert any website into LLM-ready markdown or structured data
- [ ] Add [Draw-a-UI](https://www.draw-a-ui.com) - convert image to code
- [ ] Add [Agentic] - ?
- [ ] Add [Autogen] - ?
- [ ] Add [TinyStories](https://huggingface.co/datasets/roneneldan/TinyStories). It is a data set, new table?
- [ ] Add [Claude-engineer](https://github.com/Doriandarko/claude-engineer)

### Completed To-do

- [x] ~~Add [ShellGPT](https://github.com/TheR1D/shell_gpt)~~
- [x]~~Add [GorillaLLM](https://github.com/ShishirPatil/gorilla)~~
- [x] ~~Add [Promptmetheus.com](https://promptmetheus.com)~~
- [x] ~~Add [Lightning AI Studio](https://lightning.ai)~~
- [x] ~~Add [Gollama](https://github.com/sammcj/gollama) - used to manage Ollama models more easily.~~
- [x] ~~Add [Ollama Grid Search](https://github.com/dezoito/ollama-grid-search) - desktop app to evaluate and compare LLM models~~
- [x] ~~[LocalAI](https://github.com/mudler/LocalAI)~~
- [x] ~~Add [NanoGPT](https://github.com/karpathy/nanoGPT)~~
- [X] ~~Option: Add table for AI related libraries e.g. [semantic-text-splitter]~~
- [x] ~~Add [Google Code Transformer](https://labs.google.com/code/transformer) - ?~~
- [x] ~~Add [Smith.Langchain.com](https://smith.langchain.com) - ?~~
- [x] ~~Add [Promptchainer.io](https://promptchainer.io) - ?~~
- [x] ~~Rearchitect the page - new structure and groupings~~
- [X] ~~Add n8n as it now added AI Agent capability~~
- [x] ~~Add coding / IDE assistant table, reallocate other table entries~~
- [x] ~~Add table on local hosting models: Llama3, Mistral, Gemma, and Phi 3~~
- [x] ~~Add link to HuggingFace site list~~
- [x] ~~Add RAG supporting tools, such as embedded databases: Nomic-embed-text / mxbai-embed-large~~
- [x] ~~Add another vector db: Lance~~
