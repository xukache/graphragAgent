<h1 align="center">
  <img src="docs/assets/banner.svg" width="100%" alt="GraphRAG Agent">
</h1>

<p align="center"><strong>简体中文</strong> · <a href="README_en.md">English</a></p>

<p align="center">
  <strong>向 PDF 提问，沿图谱核对原文。</strong><br>
  在对话旁查看实体和关系，点开来源，核对答案里的数字和单位。
</p>

<p align="center">
  <a href="#用样例核对答案"><strong>看样例</strong></a> ·
  <a href="#启动界面">启动</a> ·
  <a href="#处理第一份文档">建图</a> ·
  <a href="#追踪一次提问">源码</a>
</p>

## 用样例核对答案

打开仓库里的 [sample.pdf](mineru_mvp/sample.pdf)，找到「季度营收数据表」。可以先问一句，再追问一次，看看系统有没有把不同季度、指标和单位混在一起。

> 2024 财年第一季度的营业收入是多少？表里的单位是什么？
>
> 同一季度的净利润呢？

| Q1 指标 | 原表金额 |
| --- | ---: |
| 营业收入 | 1,280.50 |
| 净利润 | 210.30 |

原表的单位是**百万元人民币**。可以在[样例生成脚本](mineru_mvp/make_sample_pdf.py)中核对这两个数值。若回答附带来源，点开后对照表头、行名和单位。也可以继续问「从 Q1 到 Q4，毛利率是怎样变化的？」

## 启动界面

以下示例使用 Git、uv、Python 3.11 和 Node.js 24。前端按锁文件使用 pnpm 10。只浏览界面时可以先跳过模型和解析服务的配置。

```bash
git clone https://github.com/xukache/graphragAgent.git
cd graphragAgent
```

**终端一** · 从仓库根目录启动 FastAPI。

```bash
cd backend
uv sync --python 3.11 --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**终端二** · 从仓库根目录启动 React 界面。

```bash
cd frontend
npx --yes pnpm@10 install --frozen-lockfile
npx --yes pnpm@10 dev
```

打开 Vite 打印的本地地址，通常是 [localhost:5173](http://localhost:5173)。看到「文档库」「选择一个文档开始问答」和「知识图谱」，说明页面已加载。Vite 把 `/api` 请求转发给 `127.0.0.1:8000`。

> [!TIP]
> **页面能打开，右上角却显示「服务异常」？** 查看 [健康检查](http://127.0.0.1:8000/api/health)。未配置两个子进程或模型密钥时，状态会是 `degraded`。要实际上传文档，继续下一步。

## 处理第一份文档

完整的 Web 索引流程建议在 **Linux 或 WSL** 中运行。后端的[索引任务](backend/app/orchestrator/job.py)使用 `pass_fds` 和管道传递进度。Windows 用户要跑完整流程，可以从一开始就在 WSL 内安装并启动各组件。

**1. 安装解析和抽取组件。** 从仓库根目录执行。每个组件有自己的 Python 环境。

```bash
uv sync --project mineru_mvp --python 3.11 --locked
uv sync --project langextract_src --python 3.11 --extra openai --locked
```

**2. 在本地配置服务。** 新建或编辑 `backend/.env`，把尖括号中的内容换成自己的服务配置。

```dotenv
QWEN_API_KEY=<模型服务密钥>
QWEN_API_BASE=<兼容 OpenAI 的 API 基础地址>
QWEN_LLM_MODEL=<账号可用的模型名称>
MINERU_VENV_PYTHON=../mineru_mvp/.venv/bin/python
LANGEXTRACT_VENV_PYTHON=../langextract_src/.venv/bin/python
```

在 `mineru_mvp/.env` 中另存解析服务的令牌。

```dotenv
MINERU_API_TOKEN=<MinerU 令牌>
```

**3. 重启后端，检查配置。** 两个解释器路径相对于 `backend/`。健康检查只确认本地路径和部分配置是否存在，令牌和模型权限需要实际调用才能验证。

> [!IMPORTANT]
> 原始文件会发送给 MinerU，抽取和问答还会调用外部模型，可能产生费用。先用仓库样例测试，只上传获准交给这些服务处理的内容。请勿提交 `.env`、原始文件或生成的数据。

**4. 上传样例并提问。** 点击「文档库」里的「上传」，选择 [sample.pdf](mineru_mvp/sample.pdf)。等待解析、抽取和建图完成，选中文档，再试试[开头的问题](#用样例核对答案)。默认图谱保存在 `backend/data/documents/<文档 ID>/kg/knowledge_graph.json`。

## 追踪一次提问

| 想看哪一步 | 源码入口 |
| --- | --- |
| PDF 怎样变成页面文本和表格？ | [MinerU 解析](mineru_mvp/mineru_pipeline.py) |
| 怎样把指标和关系写入图谱？ | [LangExtract 抽取与建图](langextract_src/examples/mineru_to_kg/pipeline.py) |
| Agent 怎样查找实体、邻居和指标？ | [问答流程](graphrag_pipeline/agent.py) · [图谱工具](graphrag_pipeline/tools.py) |
| 流式回答和出处怎样呈现？ | [对话面板](frontend/src/app/components/ChatPanel.tsx) · [图谱](frontend/src/app/components/KGPanel.tsx) · [来源抽屉](frontend/src/app/components/SourceDrawer.tsx) |

<details>
<summary>已有图谱，在终端查看工具调用</summary>

在 `graphrag_pipeline/.env` 中填写同样的 `QWEN_API_KEY`、`QWEN_API_BASE` 和 `QWEN_LLM_MODEL`。将 `KG_JSON_PATH` 设为已生成的 `knowledge_graph.json` 的绝对路径。独立 CLI 有自己的配置和环境，从仓库根目录运行。

```bash
uv run --project graphrag_pipeline --locked --python 3.11 python -m graphrag_pipeline.cli --help
uv run --project graphrag_pipeline --locked --python 3.11 python -m graphrag_pipeline.cli -q "Q1 的营业收入是多少？"
```

输出包括调用的工具、参数和回答。把 `-q "…"` 换成 `--interactive` 进入交互模式。也可以用 `--kg` 单次指定图谱路径。

</details>

[索引流程设计](docs/index_pipeline_specification-v1.0.md) · [问答架构](docs/agentic_rag_architecture-v1.0.md) · [前后端联调](docs/frontend_backend_integration-v1.0.md) · [本地 API 文档](http://127.0.0.1:8000/docs)
