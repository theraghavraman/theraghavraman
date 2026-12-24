<p align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/v3/banner-mobile.svg" />
    <img src="./assets/v3/banner.svg" width="100%" alt="Raghav Raman, Senior Software Engineer at Capgemini, Navi Mumbai. I build ETL pipelines at work, and open-source data tools and apps in my own time." />
  </picture>
</p>

<p align="center">
  <a href="https://theraghavraman.github.io/the_raghav_raman/"><img src="./assets/v3/button-portfolio.svg" height="44" alt="Portfolio" /></a>
  <a href="https://theraghavraman.github.io/the_raghav_raman/assets/Raghav-Raman-Resume.pdf?v=2026-12-24-js"><img src="./assets/v3/button-resume.svg" height="44" alt="Résumé (PDF)" /></a>
  <a href="https://linkedin.com/in/theraghavraman"><img src="./assets/v3/button-linkedin.svg" height="44" alt="LinkedIn" /></a>
  <a href="https://orcid.org/0009-0006-6026-0674"><img src="./assets/v3/button-orcid.svg" height="44" alt="ORCID" /></a>
</p>

At work I build and maintain ETL pipelines: scheduled loads, file processing, hierarchy parsing and slowly changing dimensions (Types 1 and 2), on Informatica IICS/IDMC, PowerCenter, SSIS, Azure Synapse, Snowflake, Oracle and DB2. In my own time I build the projects below. Click a poster to open it.

## Data and retrieval

<p align="center">
  <a href="https://theraghavraman.github.io/dataforge/"><img src="./assets/v3/cards/dataforge.webp" width="418" alt="DataForge: draw ETL pipelines and run them in the browser" /></a>
  <a href="https://theraghavraman.github.io/redata/"><img src="./assets/v3/cards/redata.webp" width="418" alt="ReData: syncs that copy only what changed into DuckDB" /></a>
  <a href="https://theraghavraman.github.io/etl-validation-toolkit/"><img src="./assets/v3/cards/etlguard.webp" width="418" alt="ETLGuard: stops bad rows before they load" /></a>
  <a href="https://github.com/theraghavraman/graph-rag-model"><img src="./assets/v3/cards/graph-rag.webp" width="418" alt="Graph RAG: exactly right on 53 to 72% of answers, against 19 to 35% for BM25 and vector retrieval" /></a>
</p>

- **DataForge** compiles visual mappings to SQL and runs them on DuckDB-WASM, with column lineage and export to Snowflake SQL, PySpark or dbt. A FastAPI team server adds shared projects and schedules. [Studio](https://theraghavraman.github.io/dataforge/) · [Source](https://github.com/theraghavraman/dataforge) · [Team server](https://github.com/theraghavraman/dataforge#running-the-team-server)
- **ReData** syncs databases, files and APIs into DuckDB, remembers where each run stopped and adapts when a schema changes. [Workspace](https://theraghavraman.github.io/redata/) · [Source](https://github.com/theraghavraman/redata) · [Cite](https://doi.org/10.5281/zenodo.23314956)
- **ETLGuard** validates CSV, Excel and API feeds before they reach MySQL, and gives the field and reason for every rejected row. [Demo](https://theraghavraman.github.io/etl-validation-toolkit/) · [Source](https://github.com/theraghavraman/etl-validation-toolkit) · [Design decisions](https://github.com/theraghavraman/etl-validation-toolkit/blob/main/docs/design-decisions.md)
- **Graph RAG** answers lineage questions over a data catalog, benchmarked on 1,080 scored answers with two local models. [Source](https://github.com/theraghavraman/graph-rag-model) · [Results](https://github.com/theraghavraman/graph-rag-model/blob/main/results/model-runs/COMPARISON.md)
- **RAG Document Q&A** combines FAISS and BM25 retrieval in a FastAPI service that cites its sources. [Source](https://github.com/theraghavraman/rag-document-qa-production) · [Setup](https://github.com/theraghavraman/rag-document-qa-production#running-it)

## Apps to install

<p align="center">
  <a href="https://theraghavraman.github.io/flexplayer/"><img src="./assets/v3/cards/flexplayer.webp" width="418" alt="FlexPlayer: a video and music player for Android, Mac, Windows and Linux" /></a>
  <a href="https://theraghavraman.github.io/leafcog/"><img src="./assets/v3/cards/leafcog.webp" width="418" alt="Leafcog: a PDF workbench with exact page capture for Mac, Windows and Linux" /></a>
  <a href="https://theraghavraman.github.io/omni-suite/"><img src="./assets/v3/cards/omni-suite.webp" width="418" alt="Omni Suite: 28 offline file tools for Android and Mac" /></a>
  <a href="https://theraghavraman.github.io/IDRA/"><img src="./assets/v3/cards/idra.webp" width="418" alt="IDRA: records tasks and exports clean datasets, locally" /></a>
</p>

- **FlexPlayer** has a folder library, subtitles, DLNA media servers, network streams, chapters and an equalizer. Flutter and mpv. [Website](https://theraghavraman.github.io/flexplayer/) · [Snap Store](https://snapcraft.io/flexplayer) · [Source](https://github.com/theraghavraman/flexplayer)
- **Leafcog** is built on the open-source [PDFKraft](https://github.com/kompheak7711/PDFKraft). I added exact-resolution capture of pages and regions, and a browser extension that captures web pages. Rust. [Website](https://theraghavraman.github.io/leafcog/) · [Snap Store](https://snapcraft.io/leafcog) · [Source](https://github.com/theraghavraman/leafcog)
- **Omni Suite** handles PDF, Office, photo, video, audio, ebooks, data, QR codes and archives on native engines, with no uploads. Flutter. [Website](https://theraghavraman.github.io/omni-suite/) · [Source](https://github.com/theraghavraman/omni-suite)
- **IDRA** records consented desktop sessions, lines up the video with input events, and exports task datasets for computer-use research. Python. [Website](https://theraghavraman.github.io/IDRA/) · [Source](https://github.com/theraghavraman/IDRA)
- **CoGgg** is a small desktop browser with its own rendering engine. Its inspector explains which CSS rule won and how each box got its size. Rust. [Download](https://github.com/theraghavraman/coggg/releases/latest) · [Source](https://github.com/theraghavraman/coggg)
- **CoGgg JS** is the engine inside it. It runs JavaScript, TypeScript and WebAssembly, and compiles busy functions to machine code. It passes 82,499 of the 82,500 test262 runs it attempts. Rust. [Source](https://github.com/theraghavraman/coggg-js)

## Learn and play

<p align="center">
  <a href="https://theraghavraman.github.io/wayword/"><img src="./assets/v3/cards/wayword.webp" width="418" alt="Wayword: 13 languages, one stop at a time" /></a>
  <a href="https://theraghavraman.github.io/sixfold/"><img src="./assets/v3/cards/sixfold.webp" width="418" alt="Sixfold: 61 short brain-training games" /></a>
  <a href="https://theraghavraman.github.io/riya/"><img src="./assets/v3/cards/riya.webp" width="418" alt="Riya: chess with ten bots and 100,000 puzzles" /></a>
  <a href="https://theraghavraman.github.io/mindgames/"><img src="./assets/v3/cards/mindgames.webp" width="418" alt="Mind Games: 54 puzzles, from Sudoku variants to word games" /></a>
</p>

- **Wayword** teaches 13 languages from A1 to B2, offline. [Website](https://theraghavraman.github.io/wayword/) · [Source](https://github.com/theraghavraman/wayword)
- **Sixfold** trains seven skills with 61 short games. [Website](https://theraghavraman.github.io/sixfold/) · [Source](https://github.com/theraghavraman/sixfold)
- **Riya** has ten chess bots, twelve variants, 100,000 puzzles and game review. [Play](https://theraghavraman.github.io/riya/) · [Source](https://github.com/theraghavraman/riya)
- **Mind Games** has 54 games: Sudoku variants, logic puzzles and brain training. [Play](https://theraghavraman.github.io/mindgames/) · [Source](https://github.com/theraghavraman/mindgames)
- **Stillspace** is a quiet Android app for meditation, breathing and sleep sounds. [Website](https://theraghavraman.github.io/stillspace/) · [Source](https://github.com/theraghavraman/stillspace)

<details>
  <summary><strong>Three more to poke at</strong></summary>

- **CodeProof** runs static checks and sandboxed tests in the browser, and generates software bills of materials. [Open](https://theraghavraman.github.io/codeproof/) · [Source](https://github.com/theraghavraman/codeproof)
- **SPACE** is an interactive observatory for space-mission datasets. [Open](https://theraghavraman.github.io/space/) · [Source](https://github.com/theraghavraman/space)
- **Redmark Forge Sandbox** covers steganography, cryptography and data encoding. [Open](https://theraghavraman.github.io/sandbox/) · [Source](https://github.com/theraghavraman/sandbox)

</details>

## Toolkit

<p><strong>Data engineering</strong><br />
  <img src="./assets/v3/tools/informatica.svg" height="32" alt="Informatica IICS" />
  <img src="./assets/v3/tools/ssis.svg" height="32" alt="SSIS" />
  <img src="./assets/v3/tools/synapse.svg" height="32" alt="Azure Synapse" />
  <img src="./assets/v3/tools/talend.svg" height="32" alt="Talend" />
  <img src="./assets/v3/tools/snowflake.svg" height="32" alt="Snowflake" />
  <img src="./assets/v3/tools/databricks.svg" height="32" alt="Databricks" />
  <img src="./assets/v3/tools/kafka.svg" height="32" alt="Kafka" />
  <img src="./assets/v3/tools/duckdb.svg" height="32" alt="DuckDB" />
</p>

<p><strong>Databases</strong><br />
  <img src="./assets/v3/tools/oracle.svg" height="32" alt="Oracle" />
  <img src="./assets/v3/tools/ibm.svg" height="32" alt="IBM DB2" />
  <img src="./assets/v3/tools/sqlserver.svg" height="32" alt="SQL Server" />
  <img src="./assets/v3/tools/postgres.svg" height="32" alt="PostgreSQL" />
  <img src="./assets/v3/tools/mysql.svg" height="32" alt="MySQL" />
</p>

<p><strong>Python and AI</strong><br />
  <img src="./assets/v3/tools/python.svg" height="32" alt="Python" />
  <img src="./assets/v3/tools/fastapi.svg" height="32" alt="FastAPI" />
  <img src="./assets/v3/tools/pydantic.svg" height="32" alt="Pydantic" />
  <img src="./assets/v3/tools/langchain.svg" height="32" alt="LangChain" />
  <img src="./assets/v3/tools/faiss.svg" height="32" alt="FAISS" />
  <img src="./assets/v3/tools/pytest.svg" height="32" alt="Pytest" />
</p>

<p><strong>Cloud and delivery</strong><br />
  <img src="./assets/v3/tools/aws.svg" height="32" alt="AWS" />
  <img src="./assets/v3/tools/gcp.svg" height="32" alt="Google Cloud" />
  <img src="./assets/v3/tools/docker.svg" height="32" alt="Docker" />
  <img src="./assets/v3/tools/git.svg" height="32" alt="Git" />
  <img src="./assets/v3/tools/linux.svg" height="32" alt="Linux" />
  <img src="./assets/v3/tools/actions.svg" height="32" alt="GitHub Actions" />
  <img src="./assets/v3/tools/servicenow.svg" height="32" alt="ServiceNow" />
</p>

## Certifications

- **AI:** Oracle Cloud Infrastructure 2024 Generative AI Certified Professional · AMD ROCm Certified Associate · DeepLearning.AI Deep Learning Specialization · Databricks Generative AI Fundamentals
- **Data:** Informatica IDMC Foundation · Snowflake Data Warehousing Workshop · Confluent Fundamentals: Apache Kafka · Google Advanced Data Analytics
- **Cloud:** AWS Cloud Quest: Cloud Practitioner

<p align="center">
  <br />
  Got a data problem or an idea worth building? <a href="https://linkedin.com/in/theraghavraman">Say hi on LinkedIn.</a>
</p>
