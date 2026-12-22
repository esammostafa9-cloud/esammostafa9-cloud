<div align="center">

<img src="assets/header.svg" width="100%" alt="Esam Alareqi, AI Engineering, Agentic AI Workflows, Automation Developer">

</div>

<!-- The portrait floats left; the card is right-aligned beside it. Both are 48%
     wide so their frames line up with the header's at any width. The card is
     sliced so its buttons can be links: the pieces stack with align="top" (no
     line gaps) and must stay on these lines with no spaces. -->
<div align="right">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/portrait-dark.svg"><img src="assets/portrait-light.svg" width="48%" align="left" alt="ASCII art portrait of Esam Alareqi"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/card-top-dark.svg"><img src="assets/intro/card-top-light.svg" width="48%" align="top" alt="Focus: AI Engineering, RAG, Agentic AI and Automation, Model Evaluation and Policies. Open to work and industrial training. Taylor's University, third-year BCS."></picture><br>
<a href="https://www.linkedin.com/in/esam-alareqi9027b230a"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/link-linkedin-dark.svg"><img src="assets/intro/link-linkedin-light.svg" width="10.7485%" align="top" alt="LinkedIn"></picture></a><a href="mailto:esammostafa9@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/link-gmail-dark.svg"><img src="assets/intro/link-gmail-light.svg" width="8.8344%" align="top" alt="Email"></picture></a><a href="https://www.kaggle.com/esamalareqi"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/link-kaggle-dark.svg"><img src="assets/intro/link-kaggle-light.svg" width="8.8344%" align="top" alt="Kaggle"></picture></a><a href="https://www.credly.com/users/esam-mustafa-ali-abduljalil-al-areqi"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/link-credly-dark.svg"><img src="assets/intro/link-credly-light.svg" width="8.8344%" align="top" alt="Credly"></picture></a><a href="https://github.com/esammostafa9-cloud?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/link-github-dark.svg"><img src="assets/intro/link-github-light.svg" width="10.7485%" align="top" alt="GitHub repositories"></picture></a><br>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/intro/card-bottom-dark.svg"><img src="assets/intro/card-bottom-light.svg" width="48%" align="top" alt=""></picture>
</div>

<br clear="left">

<img src="assets/divider.svg" width="100%" alt="">

## About

I am an AI engineer in training, focused on building agentic systems that hold up in production. My work centres on multi-agent workflows, retrieval-augmented generation and model evaluation: designing agents that plan, use tools and work with external services, grounding them in reliable retrieval, and measuring how they behave so that their outputs can be trusted.

I am in my third year of a Bachelor of Computer Science, specialising in Artificial Intelligence and Data Science, at Taylor's University in Kuala Lumpur, with a solid foundation in machine learning, deep learning and computer vision. I am currently seeking industrial training or an internship in AI engineering, where I can contribute to real products and keep growing alongside experienced engineers.

## Featured Projects

<table>
<tr><th width="18%"><img src="assets/table/th-project.svg" width="100%" height="32" alt="Project"></th><th width="62%"><img src="assets/table/th-what-it-is.svg" width="100%" height="32" alt="What it is"></th><th width="20%"><img src="assets/table/th-stack.svg" width="100%" height="32" alt="Stack"></th></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/nabily-explanation-">Nabily</a> <i>(co-founder, pre-launch)</i></td><td>Startup helping students find local offers and understand the fine print before using them. A LangGraph workflow finds public promotion pages, extracts offer terms with their source quotations, checks eligibility, branches, dates and hours, and sends every offer to a human reviewer before it is published. In private beta.</td><td>Python, LangGraph, OpenRouter, PostgreSQL + PostGIS</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/Varro-Agentic-RAG-System2">Varro RAG</a><br><sub><a href="https://esammostafa9-cloud.github.io/Varro-Agentic-RAG-System2/">Live site</a></sub></td><td>Research assistant for your own documents, run on your own machine. Every answer cites its passages, and a citation opens the PDF page with the passage highlighted. Hybrid BM25 and BGE search with a cross-encoder reranker, an agent that drafts tasks for a person to approve, and prompt-injection screening. In testing it cited every needed page on 51 of 51 answerable questions, refused 11 of 11 unanswerable ones and resisted 34 of 34 planted injections.</td><td>Python, FastAPI, LangChain, Chroma, BGE, Groq (GPT-OSS 120B)</td></tr>
<tr><td><b>Collabwisely</b> <i>(group capstone, private)</i></td><td>Multiplayer AI workspace where a team and its AI agents plan, build and review together, with a verifiable record of who did what. In active development.</td><td>Next.js, FastAPI, LangGraph, PostgreSQL</td></tr>
<tr><td><a href="https://github.com/6rzan/The-Council">The Council</a> <i>(team of 4)</i></td><td>Google and Kaggle AI Agents capstone. Recruits an expert panel, runs a structured debate, fact-checks claims through MCP and synthesizes a verdict.</td><td>Python, Google ADK, Gemini, MCP, FastAPI</td></tr>
<tr><td><b>Hypothena</b> <i>(private, in planning)</i></td><td>AI copilot that investigates service incidents the way a junior SRE would: it gathers metrics, logs, traces and deploys, tests candidate root causes against the data, cites its evidence, and waits for a person before running a fix from an allowlist. Research and roadmap are done; the build is starting.</td><td>Python, LangGraph, FastAPI, pgvector, scikit-learn (planned)</td></tr>
<tr><td><b>Hotel Booking Cancellation Predictor</b> <i>(private)</i></td><td>Leakage-aware model that scores a booking's cancellation risk when it is made and turns it into a cost-optimal action. Tested out of time on the latest four months: a calibrated Random Forest reached ROC-AUC 0.807 and cut expected cost by 70% against doing nothing. Every score comes with SHAP reasons, and the model is fairness-audited and served through a web app and REST API in Docker, with 96% test coverage.</td><td>Python, scikit-learn, LightGBM, SHAP, FastAPI, Streamlit</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/floravision-flower-classification">FloraVision</a></td><td>ResNet-50 transfer learning on five flower species from tf_flowers, trained in two stages to 92.55% accuracy on 550 held-out photos. Packaged as a tested Python module and served through a Gradio web app.</td><td>TensorFlow, Keras, Gradio</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/resisc45-scene-classification">Satellite Image Classification</a></td><td>Fine-tuned ResNet-50 that sorts satellite images into the 45 land-use classes of NWPU-RESISC45, at 94.41% test accuracy.</td><td>Python, TensorFlow, Keras</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/wate-classification-">EcoClean Waste Classifier</a></td><td>Sorts waste photos into organic and recyclable with VGG16 transfer learning and fine-tuning, at 83% test accuracy.</td><td>Python, TensorFlow, Keras</td></tr>
</table>

## Hackathons

<table>
<tr><th width="18%"><img src="assets/table/th-project.svg" width="100%" height="32" alt="Project"></th><th width="62%"><img src="assets/table/th-what-it-is.svg" width="100%" height="32" alt="What it is"></th><th width="20%"><img src="assets/table/th-stack.svg" width="100%" height="32" alt="Stack"></th></tr>
<tr><td><a href="https://github.com/6rzan/larp-factory">Larp Factory</a> <i>(team of 3)</i><br><sub><a href="https://youtu.be/dpCslY6mDQI">Film</a></sub></td><td><b>Dark Factory hackathon, Exposure track · Dec 2026.</b> Three AI agents that build software from one human message per stage: an Architect plans and reviews, a Builder codes, and an Examiner tests and rejects. The final version passes the sample checks of all four stages. I contributed to the early design and ran the first end-to-end tests of the setup.</td><td>TypeScript, Claude Code, Codex, BAND, Docker</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/hackerrank-orchestrate-dec26">Campaign Budget Agent</a> <i>(solo)</i><br><sub><a href="https://github.com/interviewstreet/hackerrank-orchestrate-december26">Challenge brief</a></sub></td><td><b>HackerRank Orchestrate · Dec 2026.</b> LLM agent that decides which ads to fund, where and for how much, using only the evidence available on the decision date. The model reasons, while Python computes every metric and rejects any plan that breaks a rule. All 500 submitted rows pass the rule checks, and 36 of 37 sample allocations match the worked plans exactly.</td><td>Python, Gemma, Gemini, Pydantic, SQLite, OpenCV</td></tr>
<tr><td><a href="https://github.com/esammostafa9-cloud/trident-event-planner">Trident</a> <i>(solo)</i></td><td><b>PromptWars x Syntax Squad · Dec 2026.</b> Three AI agents plan an event and check each other's work. One assigns the steps, one builds the schedule, budget and checklist, and one sends mistakes back using seven code checks and an AI risk review. Built in a single four-hour session.</td><td>TypeScript, Next.js, Groq, Zod, Tailwind CSS</td></tr>
<tr><td><a href="https://github.com/6rzan/StaleGuard">StaleGuard</a> <i>(team lead, team of 4)</i><br><sub><a href="https://youtu.be/an9OuJ4WdCw">Demo video</a></sub></td><td><b>Global AI Hackathon 2026, Tavily and Bifrost problem statement · Nov 2026.</b> Finds the time-sensitive claims in an LLM answer, checks each one against the live web, and marks it current, outdated or unverified, with dated sources and a corrected answer.</td><td>Python, FastAPI, Tavily, Bifrost, Groq, Docker</td></tr>
</table>

## Experience, Leadership & Education

### Experience

**Co-founder** · Nabily · *Sep 2026 – present*<br>
Architected the agent-based backend: a LangGraph workflow that discovers public promotion pages, extracts offer terms with source evidence, checks them with fixed rules and hands them to human reviewers, on PostgreSQL with PostGIS for location-aware checks. Nabily is in private beta.

### Leadership

**Hackathon Team Lead** · Team of 4<br>
Led a four-person team through AI hackathons, from idea to working submission:

- [The Council](https://github.com/6rzan/The-Council) *(co-led)*: Google and Kaggle AI Agents Intensive capstone.
- [StaleGuard](https://github.com/6rzan/StaleGuard): Global AI Hackathon 2026 (HackCulture), Tavily and Bifrost problem statement.

**Group Leader** · University projects and assignments · *2 years*<br>
Led student groups on university projects and assignments at Taylor's University, dividing the work and coordinating each group through to submission.

### Education

**Bachelor of Computer Science (Artificial Intelligence & Data Science)** · Taylor's University, Kuala Lumpur · *Third year* <!-- TODO: add expected graduation year -->

- Coursework in machine learning, deep learning, computer vision, databases and software engineering.
- Group capstone: Collabwisely, a multiplayer AI workspace.

## Tech Stack

<div align="center">

<table>
<tr><th width="19%"><img src="assets/table/th-domain.svg" width="100%" height="32" alt="Domain"></th><th width="81%"><img src="assets/table/th-technologies.svg" width="100%" height="32" alt="Technologies"></th></tr>
<tr><td><b>Languages</b><br><sub>Core programming</sub></td><td>
<a href="https://www.python.org"><img src="https://skillicons.dev/icons?theme=dark&i=py" width="48" height="48" title="Python" alt="Python"></a>
<a href="https://developer.mozilla.org/docs/Web/JavaScript"><img src="https://skillicons.dev/icons?theme=dark&i=js" width="48" height="48" title="JavaScript" alt="JavaScript"></a>
<a href="https://www.java.com"><img src="https://skillicons.dev/icons?theme=dark&i=java" width="48" height="48" title="Java" alt="Java"></a>
<a href="https://www.r-project.org"><img src="https://skillicons.dev/icons?theme=dark&i=r" width="48" height="48" title="R" alt="R"></a>
</td></tr>
<tr><td><b>Machine Learning</b><br><sub>Training and evaluation</sub></td><td>
<a href="https://pytorch.org"><img src="https://skillicons.dev/icons?theme=dark&i=pytorch" width="48" height="48" title="PyTorch" alt="PyTorch"></a>
<a href="https://www.tensorflow.org"><img src="https://skillicons.dev/icons?theme=dark&i=tensorflow" width="48" height="48" title="TensorFlow" alt="TensorFlow"></a>
<a href="https://scikit-learn.org"><img src="https://skillicons.dev/icons?theme=dark&i=sklearn" width="48" height="48" title="scikit-learn" alt="scikit-learn"></a>
<a href="https://opencv.org"><img src="https://skillicons.dev/icons?theme=dark&i=opencv" width="48" height="48" title="OpenCV" alt="OpenCV"></a>
</td></tr>
<tr><td><b>AI Engineering</b><br><sub>LLMs, agents and RAG</sub></td><td>
<a href="https://www.llama.com"><img src="assets/stack/icons/llama.svg" width="48" height="48" title="Llama" alt="Llama"></a>
<a href="https://mistral.ai"><img src="assets/stack/icons/mistral.svg" width="48" height="48" title="Mistral" alt="Mistral"></a>
<a href="https://openrouter.ai"><img src="assets/stack/icons/openrouter.svg" width="48" height="48" title="OpenRouter" alt="OpenRouter"></a>
<a href="https://groq.com"><img src="assets/stack/icons/groq.svg" width="48" height="48" title="Groq" alt="Groq"></a><br>
<a href="https://www.langchain.com"><img src="assets/stack/icons/langchain.svg" width="48" height="48" title="LangChain" alt="LangChain"></a>
<a href="https://www.langchain.com/langgraph"><img src="assets/stack/icons/langgraph.svg" width="48" height="48" title="LangGraph" alt="LangGraph"></a>
<a href="https://n8n.io"><img src="assets/stack/icons/n8n.svg" width="48" height="48" title="n8n" alt="n8n"></a>
<a href="https://www.langchain.com/langsmith"><img src="assets/stack/icons/langsmith.svg" width="48" height="48" title="LangSmith" alt="LangSmith"></a>
<a href="https://openclaw.ai"><img src="assets/stack/icons/openclaw.svg" width="48" height="48" title="OpenClaw" alt="OpenClaw"></a>
<a href="https://www.trychroma.com"><img src="assets/stack/icons/chromadb.svg" width="48" height="48" title="ChromaDB" alt="ChromaDB"></a>

</td></tr>
<tr><td><b>AI Coding Tools</b><br><sub>Agentic development</sub></td><td>
<a href="https://code.visualstudio.com"><img src="assets/stack/icons/vs-code.svg" width="48" height="48" title="VS Code" alt="VS Code"></a>
<a href="https://www.anthropic.com/claude-code"><img src="assets/stack/icons/claude-code.svg" width="48" height="48" title="Claude Code" alt="Claude Code"></a>
<a href="https://cursor.com"><img src="assets/stack/icons/cursor.svg" width="48" height="48" title="Cursor" alt="Cursor"></a>
<a href="https://opencode.ai"><img src="assets/stack/icons/opencode.svg" width="48" height="48" title="OpenCode" alt="OpenCode"></a>
<a href="https://colab.research.google.com"><img src="assets/stack/icons/google-colab.svg" width="48" height="48" title="Google Colab" alt="Google Colab"></a>
<a href="https://openai.com/codex"><img src="assets/stack/icons/codex.svg" width="48" height="48" title="Codex" alt="Codex"></a>
<a href="https://antigravity.google"><img src="assets/stack/icons/google-antigravity.svg" width="48" height="48" title="Google Antigravity" alt="Google Antigravity"></a>
</td></tr>
<tr><td><b>Data &amp; Databases</b><br><sub>Analysis, visualisation and storage</sub></td><td>
<a href="https://pandas.pydata.org"><img src="assets/stack/icons/pandas.svg" width="48" height="48" title="pandas" alt="pandas"></a>
<a href="https://numpy.org"><img src="assets/stack/icons/numpy.svg" width="48" height="48" title="NumPy" alt="NumPy"></a>
<a href="https://www.postgresql.org"><img src="assets/stack/icons/postgresql.svg" width="48" height="48" title="PostgreSQL" alt="PostgreSQL"></a>
<a href="https://en.wikipedia.org/wiki/SQL"><img src="assets/stack/icons/sql.svg" width="48" height="48" title="SQL" alt="SQL"></a>
<a href="https://supabase.com"><img src="assets/stack/icons/supabase.svg" width="48" height="48" title="Supabase" alt="Supabase"></a>
<a href="https://neon.com"><img src="assets/stack/icons/neon.svg" width="48" height="48" title="Neon" alt="Neon"></a>
<a href="https://matplotlib.org"><img src="assets/stack/icons/matplotlib.svg" width="48" height="48" title="Matplotlib" alt="Matplotlib"></a>
<a href="https://www.tableau.com"><img src="assets/stack/icons/tableau.svg" width="48" height="48" title="Tableau" alt="Tableau"></a>
<a href="https://www.microsoft.com/power-platform/products/power-bi"><img src="assets/stack/icons/power-bi.svg" width="48" height="48" title="Power BI" alt="Power BI"></a>
</td></tr>
<tr><td><b>MLOps &amp; Cloud</b><br><sub>Serving, CI/CD and hosting</sub></td><td>
<a href="https://www.docker.com"><img src="assets/stack/icons/docker.svg" width="48" height="48" title="Docker" alt="Docker"></a>
<a href="https://github.com/features/actions"><img src="assets/stack/icons/github-actions.svg" width="48" height="48" title="GitHub Actions" alt="GitHub Actions"></a>
<a href="https://fastapi.tiangolo.com"><img src="assets/stack/icons/fastapi.svg" width="48" height="48" title="FastAPI" alt="FastAPI"></a>
<a href="https://huggingface.co/spaces"><img src="assets/stack/icons/hugging-face-spaces.svg" width="48" height="48" title="Hugging Face Spaces" alt="Hugging Face Spaces"></a>
<a href="https://render.com"><img src="assets/stack/icons/render.svg" width="48" height="48" title="Render" alt="Render"></a>
<a href="https://pytest.org"><img src="assets/stack/icons/pytest.svg" width="48" height="48" title="pytest" alt="pytest"></a>
<a href="https://mlflow.org"><img src="assets/stack/icons/mlflow.svg" width="48" height="48" title="MLflow" alt="MLflow"></a><br>
<a href="https://aws.amazon.com"><img src="https://skillicons.dev/icons?theme=dark&i=aws" width="48" height="48" title="AWS" alt="AWS"></a>
<a href="https://www.cloudflare.com"><img src="https://skillicons.dev/icons?theme=dark&i=cloudflare" width="48" height="48" title="Cloudflare" alt="Cloudflare"></a>
<a href="https://vercel.com"><img src="https://skillicons.dev/icons?theme=dark&i=vercel" width="48" height="48" title="Vercel" alt="Vercel"></a>
<a href="https://www.linux.org"><img src="https://skillicons.dev/icons?theme=dark&i=linux" width="48" height="48" title="Linux (VPS)" alt="Linux (VPS)"></a>
<a href="https://git-scm.com"><img src="https://skillicons.dev/icons?theme=dark&i=git" width="48" height="48" title="Git" alt="Git"></a>
<a href="https://github.com"><img src="https://skillicons.dev/icons?theme=dark&i=github" width="48" height="48" title="GitHub" alt="GitHub"></a>
</td></tr>
</table>

</div>

## Certifications

<div align="center">

<img src="https://img.shields.io/badge/IBM-AI%20Engineering%20Professional-0F62FE?style=for-the-badge&labelColor=052FAD&logo=data:image/svg%2bxml;base64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTIzLjU0NCAxNS45OTNjLjAzOCAwIC4wNi0uMDE3LjA2LS4wNTN2LS4wMzZjMC0uMDM1LS4wMjItLjA1Mi0uMDYtLjA1MmgtLjA5di4xNHptLS4wOS4yNjJoLS4xMjF2LS40OThoLjIyNWMuMTEyIDAgLjE2OS4wNjYuMTY5LjE1NyAwIC4wNzktLjAzNi4xMjktLjA5LjE1bC4xMTEuMTloLS4xMzNsLS4wOTItLjE3aC0uMDd6bS40MzQtLjIyMnYtLjA2MmMwLS4yLS4xNTctLjM1Ny0uMzYzLS4zNTdhLjM1NS4zNTUgMCAwMC0uMzYzLjM1N3YuMDYyYzAgLjIuMTU2LjM1OC4zNjMuMzU4YS4zNTUuMzU1IDAgMDAuMzYzLS4zNTh6bS0uODM4LS4wM2MwLS4yOC4yMTItLjQ5Mi40NzUtLjQ5Mi4yNjQgMCAuNDc1LjIxMy40NzUuNDkxIDAgLjI3OS0uMjExLjQ5MS0uNDc1LjQ5MWEuNDc3LjQ3NyAwIDAxLS40NzUtLjQ5ek0xNi4yMSA4LjEzbC0uMjE2LS42MjRoLTMuNTZ2LjYyNHptLjQxMyAxLjE5bC0uMjE2LS42MjNoLTMuOTczdi42MjR6bTIuNjUgNy4xNDdoMy4xMDd2LS42MjRoLTMuMTA4em0wLTEuMTkyaDMuMTA3di0uNjIzaC0zLjEwOHptMC0xLjE5aDEuODY0di0uNjI0aC0xLjg2NXptMC0xLjE5MWgxLjg2NHYtLjYyNGgtMS44NjV6bTAtMS4xOTFoMS44NjR2LS42MjRoLTMuNTU1bC0uMTc1LjUwNC0uMTc1LS41MDRoLTMuNTU1di42MjRoMS44NjV2LS41NzRsLjIuNTc0aDMuMzNsLjItLjU3NHptMS44NjQtMS44MTVoLTMuMTQybC0uMjE3LjYyNGgzLjM1OXptLTcuNDYgMy4wMDZoMS44NjV2LS42MjRoLTEuODY1em0wIDEuMTloMS44NjV2LS42MjNoLTEuODY1em0tMS4yNDMgMS4xOTFoMy4xMDh2LS42MjNoLTMuMTA4em0wIDEuMTkyaDMuMTA4di0uNjI0aC0zLjEwOHptNi4zODYtOC45NjFsLS4yMTYuNjI0aDMuNzc2di0uNjI0em0tLjYyOSAxLjgxNWg0LjE5di0uNjI0aC0zLjk3NHptLTQuNTE0IDEuMTloMy4zNTlsLS4yMTYtLjYyM2gtMy4xNDN6bTIuNDgyIDIuMzgzaDIuNDk2bC4yMTgtLjYyNGgtMi45MzJ6bS40MTcgMS4xOWgxLjY2MmwuMjE4LS42MjNoLTIuMDk4em0uNDE2IDEuMTkxaC44M2wuMjE4LS42MjNoLTEuMjY2em0uNDE0IDEuMTkybC4yMTctLjYyNGgtLjQzMnptLTEyLjQzMy0uMDA2bDQuNTc4LjAwNmMuNjIyIDAgMS4xOC0uMjM3IDEuNjAyLS42MjRoLTYuMTh6bTQuODYtM3YuNjI0aDIuMDkyYzAtLjIxNi0uMDMtLjQyNS0uMDgzLS42MjR6bS0zLjYxNi42MjRoMS44NjV2LS42MjRINi4yMTd6bTMuNjE3LTMuNTczaDIuMDA4Yy4wNTMtLjE5OS4wODMtLjQwOC4wODMtLjYyNEg5LjgzNHptLTMuNjE3IDBoMS44NjV2LS42MjRINi4yMTd6TTkuNTUgNy41MDdINC45NzN2LjYyNGg2LjE4YTIuMzYgMi4zNiAwIDAwLTEuNjAyLS42MjR6bTIuMDU2IDEuMTkxSDQuOTczdi42MjRoNi44ODRhMi4zODIgMi4zODIgMCAwMC0uMjUtLjYyNHptLTUuMzkgMi4zODJ2LjYyNGg0Ljg3Yy4yMDctLjE3Ni4zODItLjM4Ny41MTktLjYyNHptNC44NyAxLjE5MWgtNC44N3YuNjI0aDUuMzg5YTIuMzkgMi4zOSAwIDAwLS41MTktLjYyNHptLTYuMTE0IDMuMDA2aDYuNjM0Yy4xMS0uMTkzLjE5Ni0uNDAyLjI1LS42MjRINC45NzN6TTAgOC4xM2g0LjM1MnYtLjYyNEgwem0wIDEuMTkxaDQuMzUydi0uNjI0SDB6bTEuMjQzIDEuMTkxaDEuODY1di0uNjI0SDEuMjQzem0wIDEuMTkxaDEuODY1di0uNjI0SDEuMjQzem0wIDEuMTloMS44NjV2LS42MjNIMS4yNDN6bTAgMS4xOTJoMS44NjV2LS42MjRIMS4yNDN6TTAgMTUuMjc2aDQuMzUydi0uNjIzSDB6bTAgMS4xOTJoNC4zNTJ2LS42MjRIMFoiLz48L3N2Zz4=" alt="IBM AI Engineering Professional Certificate">
<img src="assets/badges/aws-ai-practitioner.svg" height="28" alt="AWS Certified AI Practitioner">
<img src="https://img.shields.io/badge/GitHub-Foundations-2DA44E?style=for-the-badge&labelColor=181717&logo=github&logoColor=white" alt="GitHub Foundations">
<img src="https://img.shields.io/badge/Google-AI%20Essentials-4285F4?style=for-the-badge&labelColor=1A73E8&logo=google&logoColor=white" alt="Google AI Essentials">

<a href="https://www.credly.com/users/esam-mustafa-ali-abduljalil-al-areqi">View all verified badges on Credly →</a>

</div>

<details open>
<summary><b>All certifications (13)</b></summary>

<table>
<tr><th width="68%"><img src="assets/table/th-certification.svg" width="100%" height="32" alt="Certification"></th><th width="16%"><img src="assets/table/th-provider.svg" width="100%" height="32" alt="Provider"></th><th width="16%"><img src="assets/table/th-status.svg" width="100%" height="32" alt="Status"></th></tr>
<tr><td>AI Engineering Professional Certificate, incl. Generative AI Applications Specialist</td><td>IBM</td><td>Earned</td></tr>
<tr><td>AWS Certified AI Practitioner</td><td>AWS</td><td>Earned</td></tr>
<tr><td>GitHub Foundations</td><td>GitHub</td><td>Earned</td></tr>
<tr><td>Oracle Certified Foundations Associate</td><td>Oracle</td><td>Earned</td></tr>
<tr><td>Google AI Essentials Specialization</td><td>Google</td><td>Earned</td></tr>
<tr><td>Generative AI Applications</td><td>AWS</td><td>Earned</td></tr>
<tr><td>Java Foundations</td><td>Oracle Academy</td><td>Earned</td></tr>
<tr><td>Networking Devices and Initial Configuration</td><td>Cisco</td><td>Earned</td></tr>
<tr><td>SQL and Relational Databases</td><td>Online course</td><td>Earned</td></tr>
<tr><td>Memory for AI Applications, badge</td><td>MongoDB</td><td>Earned</td></tr>
<tr><td>Azure AI App and Agent Developer Associate (AI-103)</td><td>Microsoft</td><td>In progress</td></tr>
<tr><td>AWS Certified Cloud Practitioner</td><td>AWS</td><td>In progress</td></tr>
<tr><td>AWS Certified Machine Learning Engineer, Associate</td><td>AWS</td><td>In progress</td></tr>
</table>

</details>

## GitHub Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=esammostafa9-cloud&theme=tokyonight" width="100%" alt="GitHub profile summary: contributions, public repositories and contribution graph for the last year">

<img src="https://raw.githubusercontent.com/esammostafa9-cloud/esammostafa9-cloud/output/github-contribution-grid-snake-dark.svg#gh-dark-mode-only" width="100%" alt="Snake eating the contribution graph">
<img src="https://raw.githubusercontent.com/esammostafa9-cloud/esammostafa9-cloud/output/github-contribution-grid-snake.svg#gh-light-mode-only" width="100%" alt="Snake eating the contribution graph">

</div>

<img src="assets/divider.svg" width="100%" alt="">

<div align="center">

<img src="assets/footer.svg" width="100%" alt="Footer">

</div>
