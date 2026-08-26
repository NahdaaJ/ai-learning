# Week 2 — Context Engineering & Production Prompting

- **Why it matters:** "Prompt engineering" as a hobby skill is dying; **context engineering** (what info/tools/memory you feed the model, how you structure it, how you manage token budget) is the actual 2026 skill.
- **Research:** context windows & degradation, structured prompting (XML/JSON schemas), system vs user prompt separation, few-shot vs zero-shot tradeoffs.
- **Build:** Take a real feature idea from work (or a C# service) and build a small .NET or Python wrapper around an LLM call with: system prompt template, structured output (JSON schema), retry/fallback logic for bad output.
- **Demo:** Before/after — a naive prompt vs. your engineered version, with failure cases you fixed.


## LLM vs AI
Artificial Intelligence (AI) is the broad category of science behind building smart machines. Large Language Models (LLMs) is one specifictype of AI tool focused on human language. LLMs are specialised subset of generative AI for language-related tasks. [1]

### Generative AI
AI systems capable of creating entirely new content - text, images, audio, video and code. Does not predict or classify from past data. [1]

**Issues with generative AI**:
- **Massive Carbon Footprint** - training Gen AI requires  huge amounts of power, which indirectly generates huge amouunts of carbon. 

- **Lack of trust and authenticity** - GenAI can generate information that appears factual but is often inaccurate, called _hallucinations_.

- **Feedback Loop** - newer models of GenAI will eventually be trained on the outputs of older GenAI models. This will create biases and errors in response. A model collapse occurs where the models forget most of the original data they learnt from. [2]

## Context Windows & Degradation
### What is a "Context Window"?
The context window of a LLM is the amount of text, in tokens, that the model can consider or "remember" at any one time. A larger context window allows ai to incorporate a larger amount of information into each decision and output. It determines how long of a conversation it can carry out without forgetting details from earlier in the conversation.

Generally, increased context window = increased accuracy, fewer hallucinations, more coherent model responses [3].

### Tokens
Context length is measured in tokens. Tokens are the smallest unit of language that ai models use (humans use characters).
- each token is assinged an ID number
- these ID numbers are used to train the model
- tokenisation of language significantly reduces the computational power to process and learn from text
- a token can be a single character, a part of a word (e.g. suffix, prefix) or a whole word.

`Jeff drove *a* car.` - "a" is a whole word, has its own token
`Jeff is *a*moral.` - "a" is a prefix, so one token for "a" and one token for "moral"
`Jeff loves his c*a*t.` - "a" is part of a word, so only "cat" has a token, not just "a" [3]

## Degradation
Degradation, AKA **context rot**, is when there is a measurable decline in the accuracy of an LLM's output as it's input grows longer. This is different from hitting a hard token limit [4].
![Graph of Context Rot, portraying how accuracy drops as input length increases for various models. ](https://www.lyzr.ai/wp-content/uploads/2026/08/context-rot.webp)

### How does context rot affect enterprise deployments?
- **Long-running agent sessions** - An agent that plans, searches, and calls tools adds every intermediate result back into its own context. The model is often smart enough to solve the task if its context stays clean, but context does not stay clean: agents accumulate noise during search, exploration, and backtracking, and that noise directly degrades every subsequent output.
- **Multi-turn support and research threads** - a conversation that runs for dozens of turns accumulates history. If an answer depends on connecting two facts introduced far apart in the conversation, the failure gets worse and more likely.
- **Document-heavy research tasks** - feeding a model an entire multi-document set can cause it to miss important information buried somewhere in the middle, refered to as "lost in the middle" [4].

### Preventing Context Rot
- **RAG** - a Retrieval-Augmented Generation (RAG) system searches through all documents and only pulls out relative sections, which it then gives to the AI.
- **Summarisation** - periodically compress conversation history, or get your agent to output a shorter, more concise output with only facts.
- **Iterative prompting** - re-inject specific facts relevant to the current step.
- **Structured memory** - Store state (user preferences, prior decisions etc) outside the raw prompt in some format [4]:
    - json/context file
    - database
    - vectory store
    - key-value store
    - dedicated memory service.

## Structured Prompting
Structured prompting is a technique in prompt engineering that uses defined, often machine-readable formats—like XML or JSON—to organize a prompt’s components. 

## Citations
[1] https://www.databricks.com/blog/llm-vs-ai
[2] https://generative-ai.leeds.ac.uk/intro-gen-ai/strengths-and-weaknesses/
[3] https://www.ibm.com/think/topics/context-window
[4] https://www.lyzr.ai/blog/context-rot/
[5] https://codeconductor.ai/blog/structured-prompting-techniques-xml-json/