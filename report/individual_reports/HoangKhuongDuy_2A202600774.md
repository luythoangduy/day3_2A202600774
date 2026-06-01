# Individual Report: Lab 3 - Chatbot vs ReAct Agent

- **Student Name**: Hoang Khuong Duy
- **Student ID**: 2A202600774
- **Date**: 2026-06-01

---

## I. Technical Contribution (15 Points)

My main contribution was implementing and improving the product-grounded ReAct agent workflow for the retail shopping assistant. The goal was to make the agent answer product questions using real catalog data instead of hallucinating product names, prices, stock, or categories.

- **Modules Implemented / Updated**:
  - `src/agent/agent.py`
  - `src/tools/product_tools.py`
  - `src/product_chat.py`
  - `src/core/factory.py`
  - `src/core/gemini_provider.py`
  - `src/chatbot/tool_aware.py`
  - `web_demo.py`
  - `web/app.js`
  - `tests/test_product_tools.py`

- **Product Tooling**:
  - Added product tools backed by the public DummyJSON API.
  - Cached products locally in SQLite.
  - Implemented read-only SQL querying through `query_products_sql`.
  - Added product search with heuristic expansion for vague user needs such as:
    - `looks young`
    - `bright color`
    - `garment for woman`
  - Ensured product responses include Markdown image syntax so the web chat can render product images directly.
  - Limited product display to at most 5 products.

- **Relaxed Search Tool**:
  - Added `relaxed_search_products` as a fallback when exact search fails.
  - The tool broadens the query using related terms, for example:

```python
"furnitures" -> ["furniture", "chair", "sofa", "table"]
"garment" -> ["clothing", "dress", "shirt", "top"]
"woman" -> ["women", "womens", "dress", "beauty"]
```

  - The loop tries up to 10 relaxed query candidates and stops early once enough products are found.
  - The final output clearly says when results are related alternatives rather than exact matches.

- **ReAct Agent Integration**:
  - Updated the agent system prompt so product facts must come from tools.
  - Added instruction for the agent to call `relaxed_search_products` when `search_products` returns no exact match.
  - Prevented arbitrary tool execution through a whitelist-based tool registry.

- **Web and Gemini Fixes**:
  - Fixed a web demo issue where Flask returned HTML errors and the frontend tried to parse them as JSON.
  - Added JSON error handlers in `web_demo.py`.
  - Updated `web/app.js` to check response content type before parsing.
  - Updated Gemini handling so empty Gemini responses no longer crash the app.

---

## II. Debugging Case Study (10 Points)

- **Problem Description**:

During live testing, the web demo showed this frontend error:

```text
Network error: Unexpected token '<', "<!doctype "... is not valid JSON
```

The issue happened when the frontend called `/api/compare`. Instead of receiving JSON, it received an HTML Flask error page.

- **Log Source**:

From `logs/2026-06-01.log`, the related failure involved Gemini returning no valid text part:

```text
ValueError: Invalid operation: The response.text quick accessor requires the response
to contain a valid Part, but none were returned.
```

The log also showed repeated `/api/compare` failures while running Gemini live mode.

- **Diagnosis**:

The root cause had two layers:

1. `GeminiProvider.generate()` directly accessed `response.text`. When Gemini returned an empty or blocked candidate, this raised an exception.
2. Flask returned its default HTML error page. The frontend still called `res.json()`, which failed because HTML starts with `<!doctype>`.

This was not a product tool bug. It was an error-handling bug across the LLM provider, Flask API, and frontend parser.

- **Solution**:

I fixed it by:

1. Adding safer Gemini text extraction in `src/core/gemini_provider.py`.
2. Returning a fallback message when Gemini returns no text.
3. Adding Flask JSON error handlers in `web_demo.py`.
4. Updating `web/app.js` to check `content-type` before parsing JSON.

After the fix, server errors are returned as JSON, and the frontend shows a useful error message instead of a JSON parse crash.

---

## III. Personal Insights: Chatbot vs ReAct (10 Points)

1. **Reasoning**

The `Thought` block made the agent's reasoning visible and debuggable. A normal chatbot gives a direct answer even when it does not know the catalog. The ReAct agent first decides whether it needs a tool, then calls the tool, then uses the observation to answer. This made it easier to catch whether the model was grounded in data or just guessing.

2. **Reliability**

The agent was more reliable for product facts such as price, stock, category, and product availability. However, it can perform worse than a chatbot when the model fails to follow the required format. For example, in the furniture query, Gemini produced a useful natural-language answer but forgot the `Final Answer:` label. The parser treated that as an error and continued the loop. This shows that strict ReAct formatting improves control but can reduce robustness if the model does not follow the protocol exactly.

3. **Observation**

Observations are the key difference between a tool-aware chatbot and a real agent. The tool-aware chatbot only sees tool descriptions and may still guess. The ReAct agent receives actual tool output, such as:

```text
Observation: No matching products found.
```

or a list of real products from SQLite. This feedback changes the next step. For example, if `search_products("toys")` returns no result, the agent can query categories or tell the user that toys are not available. Without observations, the model might invent toy products.

---

## IV. Future Improvements (5 Points)

- **Scalability**:
  - Add async tool execution for slower APIs.
  - Cache repeated product queries with Redis or another lightweight cache.
  - Separate product ingestion from chat runtime so the API is not refreshed inside user-facing flows unless needed.

- **Safety**:
  - Keep SQL read-only.
  - Replace raw SQL strings with parameterized query builders for common operations.
  - Add stricter validation for tool arguments before execution.
  - Log hallucinated tool names and invalid arguments as first-class failure types.

- **Performance**:
  - Add an empty-result recovery budget so Agent v2 does not spend too many LLM calls on missing products.
  - Add fallback parsing for unlabeled final answers after successful tool observations.
  - Use semantic search or embeddings if the product catalog grows beyond simple SQLite `LIKE` search.

- **Product Quality**:
  - Improve relaxed search using category metadata, synonym dictionaries, and spelling correction.
  - Make the agent clearly distinguish between exact matches and related alternatives.
  - Add more tests for no-result cases, typo cases, and heuristic shopping requests.

---

## Submission Note

This report was written based on the implemented product agent, relaxed search tool, web demo debugging, and telemetry observations from `logs/2026-06-01.log`.

