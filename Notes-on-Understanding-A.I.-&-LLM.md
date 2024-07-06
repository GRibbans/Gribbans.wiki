[[/images/ghwiki-header-img9.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

## A.I. and LLM Academic Articles

AvX

## Best Practice Methods (Short-form Guides)

A collection of best practices, advice and hopefully a few State-of-the-art (SOTA) ideas.

For techniques and ideas affecting prompting aka Prompt Engineering, see wiki page ~~TBC~~.

## Approaches and Techniques Long-form Guides 

### Context caching

[Context Caching by Google AI](https://ai.google.dev/gemini-api/docs/caching?lang=python)

Using _Context Caching_ feature, you can pass content to the model , it then will cache the input tokens and then refer to the cached tokens for subsequent requests. 

Context caching is particularly well suited to scenarios where a substantial initial context is referenced repeatedly by shorter requests. Consider using context caching for use cases such as:

- Chatbots with extensive system instructions
- Repetitive analysis of lengthy video files
- Recurring queries against large document sets
- Frequent code repository analysis or bug fixing

For Google AI offerings, you can set a _new ttl_ or _expire_time_ for a cache. The minimum input token count for context caching is 32,768,

The model doesn't make any distinction between cached tokens and regular input tokens. _Cached content is simply a prefix to the prompt_.