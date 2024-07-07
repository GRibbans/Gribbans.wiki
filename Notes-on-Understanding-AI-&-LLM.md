[[/images/ghwiki-header-img13.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

## Academic Articles on AI and LLM 

Collection of journal articles, mainly found across HuggingFace posts, and certain YouTube channels.

### ARXIV

> [!NOTE]  
> Find the journal article on extended training to form geometric learning and recall.

- Demystifying Prompts in Language Models via Perplexity Estimation
- QLoRA Efficient Finetuning of Quantized LLMs
- Scaling Instructable Agents Across Many Simulated Worlds
- LLM In-Context Recall is Prompt Dependent
- Hard Prompts Made Easy: Gradient-Based Discrete Optimization for Prompt Tuning and Discovery
- Faults in Deep Reinforcement Learning Programs: a Taxonomy and a Detection Approach
- A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT
- AutoCoder Enhancing Code Large Language Model with AIEV-I NSTRUCT
- LLM In-Context Recall is Prompt Dependent
- Emergent Tool Use from Multi-Agent Autocurricula
- Chain-of-Note -Enhancing robustness in Retrieval Augmented Large Language Models
- How to Prompt? Opportunities and Challenges of Zero and Few-shot Learning for Human-AI Interaction in Creative Applications of Generative Models
- A Taxonomy of Prompt Modifiers for Text-to-Image Generation

A few from left-fieldish, as programming for ontology, reasoning, evaluation etc. are the hard part still being worked on.
 
- Continual Learning, Fast and Slow
- Events as Entities in Ontology-Driven Conceptual Modeling
- Types and taxonomic structures in conceptual modeling - A novel ontological theory and engineering support
- 'The Role of the Systemic View in Foundational Ontologies' by Riichiro Mizoguchi and Stefano Borgo

## Best Practice Methods

> [!IMPORTANT]  
> For techniques and ideas on Prompt Engineering, see wiki page __TBC__.

A collection of best practices, advice and hopefully a few State-of-the-art (SOTA) ideas.


## Approaches and Techniques 

> [!NOTE]  
> Approach aka theoretical Method, a set of procedures based on the theories.
> Techniques aka strategy used for a specific goal, including overcoming expected obstacles. 

### Finance, Cost and VFM

#### Context caching

[Context Caching by Google AI](https://ai.google.dev/gemini-api/docs/caching?lang=python)

Using _Context Caching_ feature, you can pass content to the model , it then will cache the input tokens and then refer to the cached tokens for subsequent requests. 

Context caching is particularly well suited to scenarios where a substantial initial context is referenced repeatedly by shorter requests. Consider using context caching for use cases such as:

- Chatbots with extensive system instructions
- Repetitive analysis of lengthy video files
- Recurring queries against large document sets
- Frequent code repository analysis or bug fixing

For Google AI offerings, you can set a "_new ttl_" or "_expire_time_" for a cache. The minimum input token count for context caching is 32,768,

The model doesn't make any distinction between cached tokens and regular input tokens. __Cached content is simply a prefix to the prompt__.