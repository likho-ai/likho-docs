- How Likho uses AI models, which tools fit and which do not (yet), and the plan to make the application more accurate, faster and cheaper to run. The work list with steps is [[Roadmap]] phase 2; the decision on where call text may go is [[adr___0005 Model providers and where call text goes]].
- ## 1. The rules
	- **In-house first (the company's priority).** Everything runs on our own machines and servers whenever a local option exists and is good enough: local models, local databases, local vector search, a local tracer. An outside service is used only when there is no local option, or the local one is clearly not good enough on the gold set; it is then set up on its own, deliberately, with the internet access it needs written down, and it is switched off by default. Tools that need the internet only once (downloading model weights from the Hugging Face Hub) count as local at run time.
	- **Measure first.** No model, prompt or tool is chosen on a feeling. A *gold set* (calls a person checked line by line, in the admin screen) gives a word error rate for the speech models and a rubric for the summaries. A change that does not beat the current one on the gold set does not ship.
	- **Outside on purpose.** The default keeps all call data on our machines. A model that sends text or audio to a company is a named choice in Admin, shown with a "sends text" mark, off until the company allows it. Audio is a bigger step than text and is decided on its own.
	- **One provider layer.** Every model (local, Anthropic, OpenAI, later others) sits behind the same small interface in the service that uses it. Changing a model is a setting, not a rewrite. The call's answer is stored with the model's name, so every result can be traced to what made it.
	- **Keep the original.** Whisper's text is never replaced. A correction by a model or a person is a new layer or version ([[adr___0003 Two-layer transcripts]]), so it can be compared, undone and used as training data.
	- **Cheap by default.** Results are cached per transcript version; a budget per workspace stops a loop from spending; the small model does the easy work, the large one the hard work.
- ## 2. What runs today
	- | Job | Model | Where | Notes |
	  | --- | --- | --- | --- |
	  | Speech to text | faster-whisper large-v3 (CTranslate2), int8 on CPU | likho-transcription | about 4× real time on this machine; a GPU would be 20× or more; hotwords and spellings from the vocabulary |
	  | Hinglish layer | rules and the spelling table | likho-language | rebuilt for old calls without running the speech model again |
	  | Summary, mood, score | local qwen2.5:7b (Ollama), or OpenAI GPT-4o / GPT-4o mini, or Anthropic Claude | likho-insights | the workspace picks in Admin → AI models; the service reads the choice for every call |
	  | Model registry, gold set, evaluations | speech models by name | likho-ml | needs a real gold set and a GPU to be useful |
	- Measured on 3 real calls (15 December 2026): GPT-4o named the agent and the customer correctly in all 3; GPT-4o mini got one wrong; each call took about 9 seconds against minutes on the local model. A text-correction test with GPT-4o changed 0.4% of the words, all of them real mishearings (`खटारी`→`खटाई`, `हल्लो प्लस`→`हल्दी प्लस`, `अराज`→`आराम`) and rewrote nothing; about 3 cents for the 3 calls.
- ## 3. The tools, and where each fits
	- The question for each: what problem of ours does it solve, and is it cheaper than what we have?
	- | Tool | Fit | Use it for | Not for |
	  | --- | --- | --- | --- |
	  | **Hugging Face Hub, `transformers`, `datasets`, `evaluate`, `peft`** | **Yes, next** | evaluating other speech models on our gold set (Whisper sizes, Indic-language models); fine-tuning with LoRA on a GPU; the Hub as the private store of model files; the WER metric | running every call through `transformers` on CPU: faster-whisper is already faster |
	  | **faster-whisper / CTranslate2** | Keep | the production speech engine; batching and a GPU build make it much faster | - |
	  | **Tokenizers** (the model's own, `tiktoken` for OpenAI) | **Yes, small** | counting tokens before a call is sent: cut or split a long call properly, price a batch before it runs, keep the hotword list inside Whisper's limit (already done) | - |
	  | **Ollama, llama.cpp** | Keep for the PC | the local model for development | production load |
	  | **vLLM** | When a GPU exists | serving a local LLM to many calls at once (batching), same OpenAI-style interface as today | a CPU machine |
	  | **Frontier APIs** (OpenAI, Anthropic, Google) | Yes, behind the layer | summaries and QA today; correction and audio-in later; choose per task on the gold set | anything the company has not allowed; never as a hidden default |
	  | **Multimodal / audio-native models** (GPT-4o audio, Gemini audio) | Test, with a rule | one pass that hears the voice: transcript plus tone, hesitation, anger, silence that text cannot show | production before the company agrees to audio leaving, and before it beats Whisper + vocabulary on the gold set |
	  | **Speaker separation** (the recordings are mono, 8 kHz, so a channel split is not possible: a diarization model such as pyannote or SpeechBrain, run locally after a one-time weight download) | **Yes, high value** | knowing who is the agent and who the customer: fixes the one weakness seen in summaries, makes mood and score about the right person, lets the vocabulary treat the two voices differently | - |
	  | **LangGraph** | Yes, for flows with branches | a review flow with retries and a person in the loop: transcript → correct → analyse → check → send doubtful ones to a human | a single prompt: that is one function call |
	  | **LangChain** | Not now | its text splitters and parsers if they save code | the provider layer (ours is 200 lines and typed), and it adds a large dependency tree to a service that today has none |
	  | **LangSmith** | Only with consent | tracing prompts and scoring runs; but it stores call text in LangChain's cloud | the default: choose a self-hosted tracer (Langfuse) or plain OpenTelemetry, which Likho already exports |
	  | **Embeddings + a vector index** (a multilingual embedding model; Meilisearch hybrid search or pgvector) | Yes, later | search by meaning ("customer unhappy about the price"), "ask your calls", finding similar calls | exact word search: Meilisearch already does it |
- ## 4. Architecture it grows into
	- ```
	  audio ──▶ likho-media ──▶ speaker split ──▶ likho-transcription (Whisper, GPU when we have one)
	                                                   │ lines, both layers
	                                                   ▼
	                              likho-language (spellings, vocabulary)  ◀── vocabulary rounds
	                                                   │
	                                                   ▼
	                       likho-insights  ── provider layer ──▶ local │ OpenAI │ Anthropic │ …
	                         (correction layer, summary, mood, score, QA flow)
	                                                   │ results + model name + tokens
	                                                   ▼
	               likho-search (words + meaning) · likho-analytics · likho-ml (gold set, evaluations)
	  ```
	- Every arrow is an event or a call that exists or is described in [[Services]]; the new pieces are the speaker split, the correction layer, the QA flow, the embeddings, and a tracer.
- ## 5. Speed, scale and cost
	- **Speech is the slow part** (about 4× real time on this CPU). Order of effect: a GPU (20× or more) → batched decoding → skipping silence (done) → a smaller model only where the gold set says it is as good. The worker already scales on queue depth with KEDA ([[Roadmap]] step 11).
	- **LLM calls are cheap and fast if done once.** Cache by (transcript version, model, prompt version); never analyse a call twice by accident; send the Hinglish layer only, cut by tokens, not characters.
	- **Cost control:** log tokens per call (already in the insights document), a monthly budget per workspace with a hard stop, and the small model for first passes.
	- **Quality control:** the evaluation runs in CI on a fixed set of ten calls; a prompt or model change that lowers the score fails the build.
- ## 6. Privacy checklist for any new tool
	- What leaves the machine: text, audio, or nothing? Who stores it, for how long, and is it used for training? Is there an off switch, and is it off by default? Can the answer be reproduced from stored data? Does the log contain call text? If any answer is unknown, the tool waits.
