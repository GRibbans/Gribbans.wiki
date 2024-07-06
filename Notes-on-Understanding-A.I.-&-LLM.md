[[/images/ghwiki-header-img9.jpg|Image at the top of each wiki page, all Header Images use abstract geometric motifs]]

## Best practices

A collection of best practices, advice and hopefully a few State-of-the-art (SOTA) ideas.

- Start by making a list.

## Long-form Guides 

- Add details from Obsidian PKMS here.


### Context Caching

[Context Caching by Google AI](https://ai.google.dev/gemini-api/docs/caching?lang=python)

context caching feature, you can pass some content to the model once, cache the input tokens, and then refer to the cached tokens for subsequent requests. At certain volumes, using cached tokens is lower cost than passing in the same corpus of tokens repeatedly.

Context caching is particularly well suited to scenarios where a substantial initial context is referenced repeatedly by shorter requests. Consider using context caching for use cases such as:

Chatbots with extensive system instructions
Repetitive analysis of lengthy video files
Recurring queries against large document sets
Frequent code repository analysis or bug fixing

You can set a new ttl or expire_time for a cache. 


The minimum input token count for context caching is 32,768,

The model doesn't make any distinction between cached tokens and regular input tokens. Cached content is simply a prefix to the prompt.