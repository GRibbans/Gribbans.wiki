![image](images\gith-wiki-header-img4.jpg)

Wiki page for useful links on Generative A.I. technology, systems, tools, and research & analysis.

'*' = current favourites

## UI for LLM Interaction

| AI               | USECASE                    | URL                                           |
| -----------------| -------------------------  | ----------------------------------------------|
| Msty *           | Desktop UI                 | https://msty.app/                             |
| PromptMixer *    | Desktop UI                 | https://www.promptmixer.dev/                  |
| Open WebUI       | Web UI                     | https://github.com/open-webui/open-webui      | 
| LibreChatAI      | Desktop, Web UI            | https://librechat.ai/                         |

## LLM Application Development

_Unless indicated, entries are open source, free and locally hosted._

| AI               | USECASE                                      | URL                                           |
| -----------------| -------------------------------------------  | ----------------------------------------------|
| AnythingLLM *    | Adds RAG capability to AI                    | https://github.com/Mintplex-Labs/anything-llm |
| ChainForge *     | LLM prompt engineering                       | https://chainforge.ai/                        |
| Verba *          | The Golden RAGtriever. Local LLM RAG chat    | https://github.com/weaviate/Verba             |
| Vector Admin *   | Manage datasets within LLM RAG db instances  | https://github.com/Mintplex-Labs/vector-admin |
| Flowise          | Low code LLM app. builder                    | https://github.com/FlowiseAI/Flowise          |
| Smith.LangChain  | Build LLM powered applications               | https://smith.langchain.com/                  |
| Tasking AI       | LLM application development                  | https://www.tasking.ai/                       |

## A.I. Platforms (Local Host)

| AI             | USECASE                                      | URL                                                |
| ---------------| -------------------------------------------- | -------------------------------------------------- |
| Ollama *       | OSS backend                                  | https://ollama.com/                                |
| LM Studio *    | OSS backend                                  | https://lmstudio.ai/                               |
| Oobabooga      | OSS backend                                  | https://github.com/oobabooga/text-generation-webui |
| LocalAI        | OSS backend                                  | https://localai.io                                 |
| NVIDIA ChatRTX | LLM on a GFX card                            | https://www.nvidia.com/en-gb/ai-on-rtx/chatrtx/    |
| OpenLLM        | Run OSS LLM, OpenAI-compatible API endpoints | https://github.com/bentoml/OpenLLM                 |

## Self-hosted A.I. and Embedding Models

_Embedding models are specialist AI models dedicated to creating embeddings. Used with Vector databases and the RAG process._

_Used when locally hosting AI LLMs._

| AI MODEL NAME | PARAMETER | SIZE | DESCRIPTION |
| ------------- | --------- | ---- | ----------- |
| [Autocoder](https://ollama.com/rouge/autocoder-s-6.7b) | 6.7B | 7.2GB | Python coding |
| [Codegemma instruct](https://ollama.com/library/codegemma) | 7B | 5.0GB | - |
| [CodeQwen 2.0](https://ollama.com/library/codeqwen) | 7B | 4.4GB | Code (best at JS) |
| [Deepseek-coder](https://ollama.com/library/deepseek-coder) | 6.7B | 3.8 GB | - |
| [Llama3 instruct](https://ollama.com/library/llama3) | 8B | 4.7GB | - |
| [Mistral](https://ollama.com/library/mistral) | 7B | 4.1GB | - |
| [Phi 3 small](https://ollama.com/library/phi3) | 3.8B | 2.3GB * | Microsofts small, 3.8B param (equiv. GPT 3.5) |
| ------------- | --------- | ---- | ----------- |
| [~~Openhermes v2.5~~](https://ollama.com/library/openhermes) | - | - | - |
| [~~Wizard LM2~~](https://ollama.com/library/wizardlm2) | - | - | - |
| [~~Yi v1.5~~ ](https://ollama.com/library/yi) | - | - | - |
| ------------- | --------- | ---- | ----------- |
| [All-minilm](https://ollama.com/library/all-minilm) | 22M | 45MB | Embedding (RAG) model |
| [Mxbai-embed-large](https://ollama.com/library/mxbai-embed-large) | 335M | 669 MB | Embedding (RAG) model |
| [Nomic-embed-text](https://ollama.com/library/nomic-embed-text) | 137M | 274 MB | Embedding (RAG) model |
| [~~text-embedding-ada-002~~]() | - | - | OpenAIs now dethroned 2,046 token state-of-the-art (SotA) embedding model |
| [text-embedding-3-small](https://openai.com/index/new-embedding-models-and-api-updates/) | - | - | OpenAIs new 8,191 token embedding model |
| [text-embedding-3-large](https://openai.com/index/new-embedding-models-and-api-updates/) | - | - | OpenAIs 8,191 token embedding model |

_N.B. mxbai needs a custom system prompt 'Represent this sentence for searching relevant passages: A man is eating a piece of bread'._

## Vector Databases

_Used in the RAG methodology, stores data created by embedding models processing documents / files._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Chroma Db](https://www.trychroma.com) | OSS local bare-metal or container  |
| [Pinecone](https://www.pinecone.io) | OSS |
| [LanceDb](https://lancedb.com) | OSS embeddable vector db |
| [PgVector](https://github.com/pgvector/pgvector) | Vector model addon to PostgreSQL |

## AI Coding Assistants

_Standalone or as extensions within IDE (e.g. for code autocompletion)._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Tabnine](https://www.tabnine.com) | Coding |
| [CodeWhisperer](https://aws.amazon.com/codewhisperer) | by Amazon |
| [Co-Pilot](https://github.com/github-copilot) | by Git / Microsoft |
| [Cody](https://sourcegraph.com/cody) | by Sourcegraph |
| [Continue](https://www.continue.dev) | Open-source IDE extension |
| [Gemini UI-to-Code](https://github.com/Doriandarko/gemini-ui-to-code) | Streamlit app to convert images of UI designs into code |

## AI / LLM Agents

_All entries are open-source unless indicated._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [OpenDevin](https://opendevin.github.io/OpenDevin) | Autonomous app.dev agent |
| [CodeAct Agent](https://github.com/xingyaoww/code-act) | Coding agent, uses Mistral |
| [CrewAI](https://www.crewai.com) | Multi-agent automation |

## A.I. Platforms (Remote Access)

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [ChatGPT (OpenAI)](https://chat.openai.com) | THe famous one |
| [Gemma (Google)](https://gemini.google.com/app) | Latest model offers image understanding and creation. |
| [Claude (Anthropic)](https://claude.ai/chats) | One of the best models for natural and original text. |
| [Co-Pilot (Bing)](https://copilot.microsoft.com) | Integration with MS tooling |
| [Perplexity (Perplexity)](https://www.perplexity.ai) | Solid AI offering |
| [Pi (Inflection AI)](https://pi.ai) | Interesting and original text analysis ability |
| [Mistral AI (Mistral)](https://chat.mistral.ai/chat) | Very competant model |
| [Humata (Tilda)](https://www.humata.ai) | Model focused on the person, natural and realistic text. |
| [HuggingFace Chat](https://huggingface.co/chat) | Playground allowing access to a wide range of hosted models. |
| [GroqAI](https://console.groq.com/playground) | Playground allowing access to a wide range of hosted models. |

## To-do List

- [ ] Rearchitect the page - new structure and groupings
- [ ] Option: Add table for AI related libraries e.g. [semantic-text-splitter](https://pypi.org/project/semantic-text-splitter/)
- [ ] Option: add table on local hosting backend: llama.cpp, gpt4all.cpp
- [ ] Add [CodeAct](https://github.com/xingyaoww/code-act) - ?
- [ ] Add [Google Code Transformer](https://labs.google.com/code/transformer) - ?
- [ ] Add [Gemini UI to Code](https://github.com/Doriandarko/gemini-ui-to-code) - ?
- [ ] Add [Smith.Langchain.com](https://smith.langchain.com) - ?
- [ ] Add [Promptmetheus.com](https://promptmetheus.com) - ?
- [ ] Add [Promptchainer.io](https://promptchainer.io) - ?
- [ ] Add [Lightning AI Studio](https://lightning.ai/) - ?
- [ ] Add [RAG App](https://github.com/ragapp/ragapp) - OSS self-hosted AI Agents over a RAG embedded vector database
- [ ] Add [Llama Parse](https://github.com/run-llama/llama_parse) - Chunking of documents ahead of embedding in RAG database.
- [ ] Add [Llama Index](https://www.llamaindex.ai) - Python-enabled LLM data frameworks

### Completed To-do

- [x] ~~Add coding / IDE assistant table, reallocate other table entries~~
- [x] ~~Add table on local hosting models: Llama3, Mistral, Gemma, and Phi 3~~
- [x] ~~Add link to HuggingFace site list~~
- [x] ~~Add RAG supporting tools, such as embedded databases: Nomic-embed-text / mxbai-embed-large~~
- [x] ~~Add another vector db: Lance~~