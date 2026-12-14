# Project map

This repository is a Streamlit application for interactive fiction. It generates story turns, extracts facts, and checks each draft against the established story world.

```mermaid
flowchart TD
    UI[Streamlit chat] --> Engine[StoryEngine]
    Engine --> Retrieval[FAISS, knowledge graph, and world state]
    Retrieval --> Draft[LLM drafts a story turn]
    Draft --> Facts[LLM extracts JSON facts]
    Facts --> Verifier[Symbolic consistency checks]
    Verifier -->|Error and attempts remain| Draft
    Verifier -->|Pass or attempts exhausted| Save[Update the graph, world state, and FAISS]
    Save --> Views[Chat, graph, world state, metrics, and violations]
```

Each Streamlit session holds its own engine and chat history in `st.session_state`. The retriever uses `all-MiniLM-L6-v2` embeddings and FAISS to find related passages. It adds relevant graph facts and constraints from the current world state to the model prompt. The same chat model drafts the narrative and extracts subject–relation–object facts in JSON mode. The verifier can request another draft, up to three attempts in total. If errors remain, the app displays an inconsistency warning with the final draft. Live story state is stored in memory.

| File | Responsibility |
| --- | --- |
| [`app.py`](app.py) | Streamlit entry point, session state, chat, knowledge graph, world state, metrics, and violation views |
| [`src/story_engine.py`](src/story_engine.py) | Retrieval, drafting, extraction, verification, rewrites, and state updates |
| [`src/llm_manager.py`](src/llm_manager.py) | Ollama, Groq, and OpenAI model configuration, prompts, and JSON parsing |
| [`src/hybrid_retriever.py`](src/hybrid_retriever.py) | Sentence-transformer embeddings, FAISS search, graph recall, and prompt assembly |
| [`src/kg_manager.py`](src/kg_manager.py) | NetworkX historical and current-state graphs, queries, and archives |
| [`src/world_state.py`](src/world_state.py) | Character, item, event, and location state, plus generation constraints |
| [`src/verifier.py`](src/verifier.py) | Character, inventory, temporal, and other world-rule checks |
| [`src/schema.py`](src/schema.py) | Pydantic models for facts, world entities, and violations |
| [`src/visualization.py`](src/visualization.py) | Graph filtering, layouts, and Matplotlib/PyVis rendering |
| [`src/evaluator.py`](src/evaluator.py), [`src/benchmark.py`](src/benchmark.py) | Baseline versus neuro-symbolic evaluation and CSV, JSON, and chart exports |
| [`tests/test_consistency.py`](tests/test_consistency.py) | CLI for the death, item transfer, travel, and relationship benchmark scenarios |
| [`.env.example`](.env.example), [`.streamlit/secrets.toml.example`](.streamlit/secrets.toml.example) | Local environment and Streamlit Cloud settings templates |

## Run and configure

Install the dependencies with `python -m pip install -r requirements.txt` and start the dashboard with `python -m streamlit run app.py`. Run a live evaluation with `python -m tests.test_consistency --scenario death_barrier --scale 10`. Evaluation files are written under `reports/`.

For Groq, set the following in `.env` alongside your existing `GROQ_API_KEY`. In Streamlit Cloud, use the equivalent settings from the secrets template.

```dotenv
LLM_PROVIDER=groq
LLM_MODEL=openai/gpt-oss-20b
```

GPT-OSS 20B is Groq's recommended replacement for `llama-3.1-8b-instant`. The app requests low reasoning effort for faster drafts and fact extraction. Each draft is extracted once, and the resulting facts are used for verification and the final state update. [Groq deprecations](https://console.groq.com/docs/deprecations) · [Groq reasoning settings](https://console.groq.com/docs/reasoning)

An existing Groq configuration with `LLM_MODEL=llama-3.1-8b-instant` resolves to GPT-OSS 20B at startup. If story generation or fact extraction fails, Streamlit shows the model error and you can retry the prompt. Failed model requests leave the story and its step count unchanged.

To try Qwen on the same provider, set `LLM_MODEL=qwen/qwen3.8-27b`. Groq lists it as a preview model with JSON mode support. Restart Streamlit to apply a model change. [Groq Qwen model card](https://console.groq.com/docs/model/qwen/qwen3.8-27b)
