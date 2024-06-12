Useful links for artificial intelligence services, text, code and research / analysis.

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

## A.I. Models

_Used when locally hosting AI LLMs._

| AI MODEL              | DESCRIPTION | URL                                           |
| --------------------- | ----------- | ----------------------------------------------|
| llama3:instruct *     | Model       |                                               |
| CodeQwen 1.5          | Code (JS)   | https://ollama.com/library/codeqwen           |
| Phi 3 *               | Model       | Microsoft, small, 3.8B param (equiv. GPT 3.5) |
| Autocoder small 6.7B  | Code (Py)   | https://ollama.com/rouge/autocoder-s-6.7b     |
| Yi v1.5               | Model       | 6B parameters                                 |
| mistral:7B instruct   | Model       |                                               |
| deepseek-coder:6.7b * | Model       |                                               |
| codegemma:7b-instruct | Model       |                                               |
| openhermes:v2.5       | Model       | I have now deleted                            |
| Wizard LM2            | Model       | I have now deleted                            |


## Embedding AI Models

_These are specialist AI models dedicated to creating embeddings. Used with Vector databases and the RAG process._

_N.B. mxbai needs a custom system prompt 'Represent this sentence for searching relevant passages: A man is eating a piece of bread'._

| System                 | DESCRIPTION                           | URL                                                            |
| ---------------------- | --------------------------------------| ---------------------------------------------------------------|
| mxbai-embed-large-v1 * | SOTA, uses a custom sys.prompt        | https://www.mixedbread.ai/docs/embeddings/mxbai-embed-large-v1 |
| text-embedding-ada-002 | By OpenAI, 90% cheaper to run         | https://openai.com/index/new-and-improved-embedding-model/     |                                   
| nomic-embed-text *     | Small embed size, better than ada-002 | https://blog.nomic.ai/posts/nomic-embed-text-v1                |                                   

## Vector Databases

_Used in the RAG methodology._

| System           | DESCRIPTION                        | URL                                           |
| ---------------- | ---------------------------------- | ----------------------------------------------|
| Chroma Db        | OSS local bare-metal or container  | https://www.trychroma.com/                    |
| Pinecone         | OSS                                | https://www.pinecone.io/                      |
| LanceDb          | OSS embeddable vector db           | https://lancedb.com/                          |      
| PgVector         | Vector model addon to PostgreSQL   | https://github.com/pgvector/pgvector          |

## AI Coding Assistants

_Standalone or as extensions within IDE (e.g. for code autocompletion)._

| System         | DESCRIPTION                           | URL                                     |
| -------------- | ------------------------------------- | ----------------------------------------|
| Tabnine        | Coding                                | https://www.tabnine.com/                |
| Code Whisperer | by Amazon                             | https://aws.amazon.com/codewhisperer/   |
| Co-Pilot       | by Git / Microsoft                    | https://github.com/github-copilot       |
| Cody           | by Sourcegraph                        | https://sourcegraph.com/cody            |
| Continue       | Open-source IDE extension             | https://www.continue.dev/               |

## AI / LLM Agents

_All entries are open-source unless indicated._

| System         | DESCRIPTION                  | URL                                     |
| -------------- | ---------------------------- | ----------------------------------------|
| OpenDevin      | Autonomous app.dev agent     | https://opendevin.github.io/OpenDevin/  |
| CodeAct Agent  | Coding agent, uses Mistral   | https://github.com/xingyaoww/code-act   |
| CrewAI         | Multi-agent automation       | https://www.crewai.com/                 |

## A.I. Platforms (Remote Access)

| AI                      | USECASE    | URL                                       |
| ----------------------- | ---------- | ----------------------------------------- |
| ChatGPT (OpenAI)        | Text       | https://chat.openai.com/                  |
| Gemma (Google)          | Various    | https://gemini.google.com/app             |
| Claude (Anthropic)      | Research   | https://claude.ai/chats                   |
| Co-Pilot (Bing)         | Various    | https://copilot.microsoft.com/            |
| Perplexity (Perplexity) | Text       | https://www.perplexity.ai/                |
| Pi (Inflection AI)      | Research   | https://pi.ai/                            |
| Mistral AI (Mistral)    | Various    | https://chat.mistral.ai/chat              |
| Humata (Tilda)          | Data       | https://www.humata.ai/                    |
| HuggingFace Chat        | Playground | https://huggingface.co/chat/              |
| GroqAI                  | Playground | https://console.groq.com/playground       |

## To-do List

- [ ] Add [CodeAct](https://github.com/xingyaoww/code-act)
- [ ] Add table for AI related libraries e.g. https://pypi.org/project/semantic-text-splitter/
- [ ] Regroup by: Information System, and Information Technology
- [ ] Add smith.langchain.com, promptmetheus.com, promptchainer.io, lightening ai studios, Groq 
- [ ] Add table on local hosting backend: llama.cpp, gpt4all.cpp

### Completed To-do

- [x] ~~Add coding / IDE assistant table, reallocate other table entries~~
- [x] ~~Add table on local hosting models: Llama3, Mistral, Gemma, and Phi 3~~
- [x] ~~Add link to HuggingFace site list~~
- [x] ~~Add RAG supporting tools, such as embedded databases: Nomic-embed-text / mxbai-embed-large~~
- [x] ~~Add another vector db: Lance~~