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

| AI MODEL NAME        | PARAMETER | SIZE    | STAND-OUT USECASE  | WEB URL                                       |
| -------------------- | --------- | ------- | ------------------ | ----------------------------------------------|
| All-minilm           | 22M       | 45MB    | Embedding (RAG)    |  |
| Autocoder            | 6.7B      | 7.2GB   | Python coding      | https://ollama.com/rouge/autocoder-s-6.7b |
| Codegemma instruct   | 7B        | 5.0GB   |                    |  |
| CodeQwen 2.0         | 7B        | 4.4GB   | Code (best at JS)  | https://ollama.com/library/codeqwen |
| Deepseek-coder       | 6.7B      | 3.8 GB  |                    |  |
| Llama3 instruct      | 8B        | 4.7GB   |                    |  |
| Mistral              | 7B        | 4.1GB   |                    |  |
| Mxbai-embed-large ?? | 335M      | 669 MB  |                    | https://ollama.com/library/mxbai-embed-large |
| Nomic-embed-text ??  | 137M      | 274 MB  |                    |  |
| Phi 3 small          | 3.8B      | 2.3GB * | Model              | Microsoft, small, 3.8B param (equiv. GPT 3.5) |
| -------------------- | --------- | ------- | ------------------ | ----------------------------------------------|
| ~~Openhermes v2.5~~  | ?         |         |                    |  |
| ~~Wizard LM2~~       | ?         |         |                    |  |
| ~~Yi v1.5~~          | 6B        |         |                    |  |

## Embedding AI Models

_These are specialist AI models dedicated to creating embeddings. Used with Vector databases and the RAG process._

_N.B. mxbai needs a custom system prompt 'Represent this sentence for searching relevant passages: A man is eating a piece of bread'._

| SYSTEM NAME            | DESCRIPTION                           | URL                                                            |
| ---------------------- | --------------------------------------| ---------------------------------------------------------------|
| mxbai-embed-large-v1 * | SOTA, uses a custom sys.prompt        | https://www.mixedbread.ai/docs/embeddings/mxbai-embed-large-v1 |
| text-embedding-ada-002 | By OpenAI, 90% cheaper to run         | https://openai.com/index/new-and-improved-embedding-model/     |
| nomic-embed-text-v1 *  | Small embed size, better than ada-002 | https://blog.nomic.ai/posts |

## Vector Databases

_Used in the RAG methodology._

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

## AI / LLM Agents

_All entries are open-source unless indicated._

| SYSTEM NAME    | DESCRIPTION                  | URL                                     |
| -------------- | ---------------------------- | ----------------------------------------|
| OpenDevin      | Autonomous app.dev agent     | https://opendevin.github.io/OpenDevin/  |
| CodeAct Agent  | Coding agent, uses Mistral   | https://github.com/xingyaoww/code-act   |
| CrewAI         | Multi-agent automation       | https://www.crewai.com/                 |

## A.I. Platforms (Remote Access)

| AI                      | USECASE    | URL                                       |
| ----------------------- | ---------- | ----------------------------------------- |
| [ChatGPT (OpenAI)](https://chat.openai.com) | Text  | addurl |
| [Gemma (Google)](https://gemini.google.com/app) | Various | addurl |
| [Claude (Anthropic)](https://claude.ai/chats) | Research | addurl |
| [Co-Pilot (Bing)](https://copilot.microsoft.com) | Various | addurl |
| [Perplexity (Perplexity)](https://www.perplexity.ai) | Text | addurl |
| [Pi (Inflection AI)](https://pi.ai) | Text research | addurl |
| [Mistral AI (Mistral)](https://chat.mistral.ai/chat) | Various | addurl |
| [Humata (Tilda)](https://www.humata.ai) | Data | addurl |
| [HuggingFace Chat](https://huggingface.co/chat) | Playground | addurl |
| [GroqAI](https://console.groq.com/playground) | Playground | addurl |

## To-do List

- [ ] Rearchitect the page - new structure and groupings
- [ ] Option: Add table for AI related libraries e.g. [semantic-text-splitter](https://pypi.org/project/semantic-text-splitter/)
- [ ] Option: add table on local hosting backend: llama.cpp, gpt4all.cpp
- [ ] Add [CodeAct](https://github.com/xingyaoww/code-act)
- [ ] Add [Google Code Transformer](https://labs.google.com/code/transformer)
- [ ] Add [Gemini UI to Code](https://github.com/Doriandarko/gemini-ui-to-code)
- [ ] Add [Smith.Langchain.com](https://smith.langchain.com)
- [ ] Add [Promptmetheus.com](https://promptmetheus.com])
- [ ] Add [Promptchainer.io](https://promptchainer.io)
- [ ] Add [Lightening AI Studio](https://lightning.ai/)
- [ ] Add [RAG App](https://github.com/ragapp/ragapp) - Self-hosted AI Agents over RAG embedded vector database

### Completed To-do

- [x] ~~Add coding / IDE assistant table, reallocate other table entries~~
- [x] ~~Add table on local hosting models: Llama3, Mistral, Gemma, and Phi 3~~
- [x] ~~Add link to HuggingFace site list~~
- [x] ~~Add RAG supporting tools, such as embedded databases: Nomic-embed-text / mxbai-embed-large~~
- [x] ~~Add another vector db: Lance~~