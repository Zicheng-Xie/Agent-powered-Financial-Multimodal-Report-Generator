<div align="center">

<a href="https://tianchi.aliyun.com/specials/promotion/afac2025"><img src="docs/assets/tianchi-logo.png" width="270" alt="Tianchi / 天池" /></a>

<br/><br/>

<img src="docs/assets/research-banner.svg" width="100%" alt="Financial Report Agent — Alibaba Tianchi AFAC2025 competition project, June–August 2025" />

# Financial Report Agent

### Agent-powered Financial Multimodal Report Generator

**From public financial data to analysis, charts, and structured research reports.**

<p>
  <a href="https://tianchi.aliyun.com/specials/promotion/afac2025"><img src="https://img.shields.io/badge/Alibaba%20Tianchi-AFAC%202025-FF6A00?style=flat-square" alt="Alibaba Tianchi AFAC2025" /></a>
  <img src="https://img.shields.io/badge/Project%20Period-Jun%E2%80%93Aug%202025-34465D?style=flat-square" alt="Project period June–August 2025" />
  <img src="https://img.shields.io/badge/Python-Research%20Agents-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python research agents" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-52647A?style=flat-square" alt="MIT license" /></a>
</p>

[Competition](#competition) · [Quick start](#quick-start) · [Architecture](#architecture) · [Research workflows](#research-workflows) · [Engineering notes](#engineering-notes)

[中文说明](README.zh-CN.md) · [Agent API guide](financial_reports/agents/data_analysis_agent/README.md) · [Repository map](docs/REPOSITORY_STRUCTURE.md)

</div>

---

## Competition

Developed during **June–August 2025** for the **Alibaba Tianchi 2025 competition**, this repository focuses on agent-powered financial multimodal report generation. It brings public data collection, iterative code execution, quantitative charts, and long-form writing into one research workflow.

The related **AFAC2025 Challenge Track 4** is titled **智能体赋能的金融多模态报告自动化生成**. Its research setting spans company, industry, and macroeconomic reports. The integrated company pipeline and standalone industry/macro scripts implement those research directions through distinct entry points.

[AFAC2025 event](https://tianchi.aliyun.com/specials/promotion/afac2025) · [Track 4](https://tianchi.aliyun.com/competition/entrance/532354/information)

<table>
<tr>
<td align="center" width="33%"><strong>3 research directions</strong><br/><sub>Company · Industry · Macro</sub></td>
<td align="center" width="34%"><strong>2 company-pipeline stages</strong><br/><sub>Collection &amp; analysis → in-depth writing</sub></td>
<td align="center" width="33%"><strong>20-round analysis budget</strong><br/><sub>Configurable agent iteration limit</sub></td>
</tr>
</table>

## What the system does

Move from a company identifier or a research question to a structured draft with supporting analysis and charts. The integrated company pipeline collects public information, analyzes individual companies and peers through an LLM-assisted Python agent, and develops the resulting Markdown into an in-depth report with optional Word export.

Separate industry and macro workflows support search-driven research. A backend toolkit provides embedding retrieval, model requests, and plotting utilities for further integration.

<table>
<tr>
<td width="33%" valign="top">
<strong>01 / Collect the context</strong><br/><br/>
Financial statements, company profiles, shareholder information, peer candidates, and web search results.<br/><br/>
<sub>AKShare · DuckDuckGo · pandas</sub>
</td>
<td width="34%" valign="top">
<strong>02 / Analyze with feedback</strong><br/><br/>
Generate Python, execute it, inspect the returned results, and iterate. Collect chart artifacts inside an analysis session.<br/><br/>
<sub>LLM API · CodeExecutor · Matplotlib</sub>
</td>
<td width="33%" valign="top">
<strong>03 / Shape the report</strong><br/><br/>
Combine company and peer analysis, generate an outline, develop sections, and prepare Markdown and Word deliverables.<br/><br/>
<sub>Prompt orchestration · Markdown · Pandoc</sub>
</td>
</tr>
</table>

## Quick start

### 1. Install

Use a Python environment compatible with the repository's [requirements](requirements.txt). Run commands from the repository root.

```bash
git clone https://github.com/Zicheng-Xie/Agent-powered-Financial-Multimodal-Report-Generator.git
cd Agent-powered-Financial-Multimodal-Report-Generator
python -m pip install -r requirements.txt
cp .env.example .env
```

Set the provider variables used by your entry point in `.env`.

```dotenv
OPENAI_API_KEY=your_api_key
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=your_model_name

DEEPSEEK_API_KEY=your_deepseek_api_key
DEEPSEEK_BASE_URL=https://api.deepseek.com
```

The report generators and research workflows use the OpenAI-compatible settings. The DeepSeek key is used by the backend and standalone LLM service. Backend embeddings use a local Ollama service at `http://localhost:11434` with `bge-m3:latest`. Install Pandoc separately for Word export.

### 2. Generate a company report

```python
from financial_reports.generators.integrated_research_report_generator import (
    IntegratedResearchReportGenerator,
)

generator = IntegratedResearchReportGenerator(
    target_company="SenseTime",
    target_company_code="00020",
    target_company_market="HK",
)
basic_report, deep_report = generator.run_full_pipeline()
```

Or run the existing example, which defaults to SenseTime (`00020`, `HK`).

```bash
python -m financial_reports.generators.integrated_research_report_generator
```

### 3. Analyze your own data

```python
from financial_reports.agents.data_analysis_agent import LLMConfig, quick_analysis

result = quick_analysis(
    query="Analyze revenue trends and generate charts.",
    files=["path/to/financial_data.csv"],
    llm_config=LLMConfig(),
)
```

For the analysis interface and session behavior, see the [agent guide](financial_reports/agents/data_analysis_agent/README.md).

## Architecture

The company pipeline is the primary end-to-end entry point. Industry/macro flows and the retrieval toolkit have their own entry points. The diagram follows those code boundaries.

![Architecture — collection, iterative analysis, synthesis, and export](docs/assets/research-architecture.svg)

<details>
<summary><strong>Explore the editable Mermaid architecture</strong></summary>

```mermaid
flowchart TB
    IN["Research input<br/>Company · ticker · market · question"]

    subgraph CORE["COMPANY RESEARCH / integrated generator"]
        direction TB
        COL["01 · Collect context<br/>Statements · company data · peers · web search"]
        ANA["02 · Analyze companies and peers<br/>DataAnalysisAgent"]
        CODE["Generate Python → Execute → Inspect<br/>CodeExecutor · session artifacts"]
        BASE["03 · Assemble basic research<br/>Merge individual and comparative analysis"]
        DEEP["04 · Develop in-depth report<br/>Background → outline → sections"]
        COL --> ANA
        ANA --> CODE
        CODE -->|"execution feedback"| ANA
        ANA --> BASE --> DEEP
    end

    IN --> COL
    API["OpenAI-compatible LLM API"] -.-> ANA
    API -.-> DEEP
    CODE --> IMG["Chart images"]
    DEEP --> MD["Markdown report"]
    DEEP --> DOC["Word document<br/>Pandoc executable required"]

    subgraph EXT["INDEPENDENT WORKFLOWS & TOOLKIT"]
        direction LR
        FLOW["Industry / macro research<br/>PocketFlow · search · LLM → Markdown"]
        RAG["Embedding retrieval<br/>SQLite · NumPy L2 search"]
        LLM["Model adapters<br/>DeepSeek · local Ollama"]
        TMP["Prompt libraries<br/>Analysis · structure · content"]
        RAG --> LLM
    end

    classDef input fill:#edf3fb,stroke:#647b9d,color:#23334b
    classDef core fill:#e5f5f0,stroke:#268576,color:#124d43
    classDef agent fill:#eaeafa,stroke:#7971b5,color:#373269
    classDef output fill:#fff4dc,stroke:#b68e49,color:#67501e
    classDef toolkit fill:#f1f4f8,stroke:#8c9aaf,color:#36465b
    class IN,API input
    class COL,BASE,DEEP core
    class ANA,CODE agent
    class IMG,MD,DOC output
    class FLOW,RAG,LLM,TMP toolkit
    style CORE fill:#f8fcfb,stroke:#97c8bd,stroke-width:2px
    style EXT fill:#fafbfe,stroke:#c3cddd,stroke-width:1px
```

</details>

## Research workflows

| Research direction | Starting point | Analysis path | Deliverable |
| :--- | :--- | :--- | :--- |
| **Company / equity** | Company name, ticker, market | Collect statements and company context → analyze companies and peers → build an outline and sections | Basic and in-depth company reports, figures, optional Word export |
| **Industry / subsector** | Topic configured in the industry script | Search → research decisions → section generation via PocketFlow nodes | Industry research Markdown |
| **Macroeconomics / strategy** | Topic configured in the macro script | Search and LLM-assisted research through the macro workflow | Macro research Markdown |
| **Your own dataset** | Research question plus supplied file paths | Iterative Python analysis through `quick_analysis` | Analysis result and collected chart artifacts |

The core engineering pattern is the **execution-feedback loop**. The agent produces Python, inspects execution output, and uses that feedback in subsequent rounds before assembling the report. The retrieval backend and prompt libraries are available as separate integration components.

## Module reference

<details>
<summary><strong>Responsibilities, technology stack, and implementation scope</strong></summary>

| Layer | What it does | Implementation / stack | Current scope |
| :--- | :--- | :--- | :--- |
| **Company orchestration** | Runs collection, company/peer analysis, report merging, and deeper report development | [Integrated generator](financial_reports/generators/integrated_research_report_generator.py) · Python · LLM requests | Two-stage company pipeline with programmatic constructor |
| **Financial collection** | Collects statements and company information, including shareholder and competitor discovery utilities | [Collectors](financial_reports/collectors/) · AKShare · pandas · web search | Provider-backed collection; availability depends on market and source |
| **Analysis agent** | Iterates between generated code, execution results, and final analysis; collects figures | [DataAnalysisAgent](financial_reports/agents/data_analysis_agent/data_analysis_agent.py) · OpenAI-compatible client | Configurable round budget and session outputs |
| **Code and charts** | Executes generated Python in a reusable environment and captures figures and tabular results | [CodeExecutor](financial_reports/agents/data_analysis_agent/utils/code_executor.py) · Matplotlib · pandas · NumPy · DuckDB | Local execution with code checks; review the execution policy before running untrusted inputs |
| **Industry / macro research** | Searches for information and develops research sections through flow nodes | [Workflows](financial_reports/workflows/) · bundled PocketFlow engine · DuckDuckGo | Standalone entry points with topics set in the scripts |
| **Retrieval toolkit** | Stores embeddings and metadata and ranks results by L2 distance | [RAG utilities](financial_reports/backend/utils/RAG.py) · SQLite · NumPy · Ollama embeddings | Independent backend utility; default top-k is 5 |
| **Model adapters** | Supports provider API requests and local model calls | [Backend utilities](financial_reports/backend/utils/) · [LLM service](financial_reports/services/llm.py) | DeepSeek requests, local Ollama embeddings, and a local chat request method |
| **Report export** | Writes Markdown, handles report images, and invokes Word conversion | Integrated generator · Pandoc | Word export requires Pandoc on `PATH` |


</details>

## Configuration

<details>
<summary><strong>Model settings, search limits, and retrieval parameters</strong></summary>

These values are **code defaults or call-site settings**. They describe the current execution budget and model behavior.

| Setting | Value in the repository | Where to adjust it |
| :--- | :--- | :--- |
| Analysis round limit | **20 rounds** | Agent constructor `max_rounds`; integrated analysis calls also pass 20 |
| Base agent temperature | **0.1** | [LLMConfig](financial_reports/agents/data_analysis_agent/config/llm_config.py) |
| Base agent output budget | **16,384 tokens** | `LLMConfig.max_tokens`; actual provider/model limits still apply |
| Integrated generator LLM configuration | **0.7 temperature**, **16,384 output tokens** | Integrated generator |
| In-depth outline | **0.3 temperature**, **4,096 output tokens** | `generate_outline` |
| In-depth sections | **0.5 temperature**, **16,384 output tokens** | `generate_section` |
| Integrated web search | **Up to 10 results** per configured call | Integrated generator search calls |
| Industry workflow search | **Up to 20 results** per query | `industry_workflow.search_web` |
| Embedding retrieval | **top-k = 5**, L2 distance | `VectorDatabase.search` / `RAG.search_by_embedding` |
| Local embedding model | **bge-m3:latest** | Backend Ollama requests |

Set `OPENAI_MODEL` explicitly. The integrated generator and base agent currently have different fallback model names. The standalone LLM service also exposes a local `qwen2:0.5b` request method.


</details>

## Outputs and research artifacts

| Artifact | How it is produced |
| :--- | :--- |
| **Basic research** | Merged individual-company and peer-comparison analysis |
| **In-depth research** | Background-informed outline followed by section generation |
| **Chart images** | Python analysis and figure collection within agent sessions |
| **Markdown / Word** | Report writing and optional Pandoc conversion |
| **Collected source files** | Runtime company, industry, and financial-statement directories |

The original entry points write paths relative to the working directory, including `download_financial_statement_files/`, `company_info/`, `industry_info/`, and `outputs/`. Some reports and image files may also be written at the repository root.

The committed [industry search sample](data/samples/industry/all_search_results.json) is historical. The banner's chart is an illustration. Live research results depend on the configured data sources and model providers.

## Engineering notes

### Validation scope

```bash
python -m unittest discover -s tests -v
```

The [offline suite](tests/test_repository_layout.py) covers four areas—Python/notebook syntax, internal module references, provider-free prompt imports, and successor execution in the bundled workflow engine. Live data collection, LLM analysis quality, and full report generation require separate integration runs. For reproducible runs, record the model identifier, provider, source-data date, configuration, and generated artifacts together.

### Entry points

<details>
<summary><strong>All runnable examples and integration notes</strong></summary>

| Purpose | Command |
| :--- | :--- |
| Integrated company pipeline | `python -m financial_reports.generators.integrated_research_report_generator` |
| Original basic research script | `python -m financial_reports.generators.research_report_generator` |
| In-depth report from existing Markdown | `python -m financial_reports.generators.in_depth_research_report_generator` |
| Industry research example | `python -m financial_reports.workflows.industry_workflow` |
| Macro research example | `python -m financial_reports.workflows.macro_workflow` |
| Annual-report crawler | `python -m scripts.crawlers.scrape` |
| Backend import example | `python -m examples.backend_imports` |

Configure the company or topic inside the corresponding script. The in-depth script sets its Markdown input filename in `main()`. The crawler exposes year, market, and industry settings in its entry point. The basic script performs external work at module load, so use the integrated class for programmatic integration. The backend example loads utility classes.

</details>

### Code map

```text
financial_reports/
├── generators/                 # Basic → integrated → in-depth report orchestration
├── agents/data_analysis_agent/ # Analysis loop, code execution, session figures
├── collectors/                 # Statements, company information, shareholders, peers
├── workflows/                  # Standalone industry and macro research
├── backend/                    # Retrieval, model requests, plotting, prompt copies
├── services/                   # Standalone LLM request methods
├── templates/                  # Analysis, content, and structure prompt libraries
├── config/                     # Provider configuration
└── vendor/pocketflow/           # Bundled workflow engine

scripts/crawlers/               # Annual-report scraping
notebooks/                     # Exploratory crawling notebook
examples/                      # Backend import example
data/samples/                  # Historical sample data
tests/                         # Offline repository-layout checks
docs/                          # Architecture, migration records, references, visuals
```

Backend prompt copies live in `backend/templates/`; reusable prompt libraries live in `templates/` and are available to integrate as needed. The [repository guide](docs/REPOSITORY_STRUCTURE.md) describes the layout. The [migration inventory](docs/reorganization-manifest.json) maps original paths to current files, while the [local integration record](docs/history/LOCAL_INTEGRATION.md) retains the earlier layout's history.

## Design acknowledgments

README presentation draws on the navigation and onboarding patterns of [Dify](https://github.com/langgenius/dify), the runnable examples and component boundaries of [AutoGen](https://github.com/microsoft/autogen), and the workflow-oriented organization of [ChatDev](https://github.com/OpenBMB/ChatDev). The diagrams and project wording here describe this repository's implementation.

The Tianchi platform logo is sourced from the [official Tianchi site](https://tianchi.aliyun.com/). Its use identifies the competition context. This repository is a participant project, independently maintained by its author.

## License and research use

Released under the [MIT license](LICENSE), with existing source attribution retained. Review generated financial analysis against original disclosures before using it in a decision.

---

<div align="center">
<sub>COLLECT CONTEXT · EXECUTE ANALYSIS · DEVELOP THE REPORT</sub><br/>
<sub><a href="README.zh-CN.md">中文说明</a> · <a href="docs/REPOSITORY_STRUCTURE.md">Explore the repository</a> · <a href="#quick-start">Get started</a></sub>
</div>
