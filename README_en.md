<h1 align="center">
  <img src="docs/assets/banner.svg" width="100%" alt="GraphRAG Agent">
</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <strong>Ask a question about a PDF and trace the answer back to the page.</strong><br>
  Explore entities and relationships beside the chat. Open a source to check the numbers and units.
</p>

<p align="center">
  <a href="#check-an-answer"><strong>Example</strong></a> ·
  <a href="#start-the-app">Start</a> ·
  <a href="#index-your-first-pdf">Index</a> ·
  <a href="#follow-a-question-through-the-code">Code</a>
</p>

## Check an answer

Open [sample.pdf](mineru_mvp/sample.pdf) and find the quarterly revenue table (季度营收数据表). The sample and interface are in Chinese. Try the following questions in sequence to check whether the agent keeps track of the quarter, the metric and the unit.

> What was revenue in the first quarter of fiscal 2024? What unit does the table use?<br>
> 2024 财年第一季度的营业收入是多少？表里的单位是什么？
>
> What about net profit for the same quarter?<br>
> 同一季度的净利润呢？

| Q1 metric | Value in the PDF |
| --- | ---: |
| Revenue (营业收入) | 1,280.50 |
| Net profit (净利润) | 210.30 |

The table reports both amounts in **millions of Chinese yuan** (百万元人民币). Check the [script that generates the PDF](mineru_mvp/make_sample_pdf.py) for the original values. If the answer includes a source, open it and compare the column heading, row label and unit. For a question across quarters, try “How did gross margin (毛利率) change from Q1 to Q4?”

## Start the app

These commands use Git, uv, Python 3.11, Node.js 24 and pnpm 10. You can explore the interface before setting up the model and document services. If you plan to index a PDF, start on **Linux or Windows Subsystem for Linux (WSL)** so all components run in the same environment.

```bash
git clone https://github.com/xukache/graphragAgent.git
cd graphragAgent
```

**Terminal 1** · Start the FastAPI backend from the repository root.

```bash
cd backend
uv sync --python 3.11 --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Terminal 2** · Open a second terminal at the repository root and start the React frontend.

```bash
cd frontend
npx --yes pnpm@10 install --frozen-lockfile
npx --yes pnpm@10 dev
```

Open the local URL that Vite prints, usually [localhost:5173](http://localhost:5173). Look for the document library (文档库), the prompt to select a document (选择一个文档开始问答) and the knowledge graph (知识图谱). Vite forwards `/api` requests to `127.0.0.1:8000`.

> [!TIP]
> **Seeing 服务异常 in the top right?** Open the [health endpoint](http://127.0.0.1:8000/api/health). A missing interpreter or model key can leave the service in the `degraded` state. Complete the setup below before uploading a document.

## Index your first PDF

The backend's [indexing job](backend/app/orchestrator/job.py) passes a pipe to subprocesses with `pass_fds` to report progress. Use Linux or WSL for the full web workflow.

**1. Install the parser and extractor.** Run these commands from the repository root. Each component has its own Python environment.

```bash
uv sync --project mineru_mvp --python 3.11 --locked
uv sync --project langextract_src --python 3.11 --extra openai --locked
```

**2. Configure the services.** Create or edit `backend/.env` and replace each placeholder, including the angle brackets, with the corresponding value.

```dotenv
QWEN_API_KEY=<your model API key>
QWEN_API_BASE=<your OpenAI-compatible API base URL>
QWEN_LLM_MODEL=<a model available to your account>
MINERU_VENV_PYTHON=../mineru_mvp/.venv/bin/python
LANGEXTRACT_VENV_PYTHON=../langextract_src/.venv/bin/python
```

Save the parser token separately in `mineru_mvp/.env`.

```dotenv
MINERU_API_TOKEN=<your MinerU token>
```

**3. Restart the backend and check its health.** Both interpreter paths are relative to `backend/`. The health endpoint checks local paths and a few settings. Only a real request can verify your token and access to the model.

> [!IMPORTANT]
> MinerU receives the original file. Extraction and question answering also call external models and may incur charges. Start with the sample PDF. Only upload documents you have permission to share with those services. Keep `.env`, private documents and generated data out of Git.

**4. Upload the sample and ask a question.** In the document library (文档库), click Upload (上传) and choose [sample.pdf](mineru_mvp/sample.pdf). Wait for parsing, extraction and graph construction to finish. Select the document and try the [sample questions](#check-an-answer). The default graph location is `backend/data/documents/<document ID>/kg/knowledge_graph.json`.

## Follow a question through the code

| Question | Source |
| --- | --- |
| How does a PDF become page text and tables? | [MinerU parser](mineru_mvp/mineru_pipeline.py) |
| How do metrics and relationships enter the graph? | [LangExtract and graph construction](langextract_src/examples/mineru_to_kg/pipeline.py) |
| How does the agent find entities, neighbors and metrics? | [Question answering](graphrag_pipeline/agent.py) · [Graph tools](graphrag_pipeline/tools.py) |
| Where can I see the streamed answer and its sources? | [Chat panel](frontend/src/app/components/ChatPanel.tsx) · [Graph panel](frontend/src/app/components/KGPanel.tsx) · [Source drawer](frontend/src/app/components/SourceDrawer.tsx) |

<details>
<summary>Inspect tool calls in the terminal with an existing graph</summary>

The standalone CLI has its own environment and configuration. In `graphrag_pipeline/.env`, set `QWEN_API_KEY`, `QWEN_API_BASE` and `QWEN_LLM_MODEL` to the same values you used for the backend. Set `KG_JSON_PATH` to the absolute path of the generated `knowledge_graph.json`. Run these commands from the repository root.

```bash
uv run --project graphrag_pipeline --locked --python 3.11 python -m graphrag_pipeline.cli --help
uv run --project graphrag_pipeline --locked --python 3.11 python -m graphrag_pipeline.cli -q "Q1 的营业收入是多少？"
```

The example asks for Q1 revenue using the Chinese wording from the sample. The output includes the tools called, their arguments and the answer. Replace `-q "…"` with `--interactive` for a conversation, or pass `--kg` to select a graph for one run.

</details>

[Indexing design (Chinese)](docs/index_pipeline_specification-v1.0.md) · [QA architecture (Chinese)](docs/agentic_rag_architecture-v1.0.md) · [Frontend and backend integration (Chinese)](docs/frontend_backend_integration-v1.0.md) · [Local API docs](http://127.0.0.1:8000/docs)
