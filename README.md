# Hi, I'm Sebastian 👋

**Backend & DevOps engineer based in Chile.** I build services in .NET and Python, and the
pipelines that test, package and deploy them: GitHub Actions, Docker and Linux servers.
Lately I've been working on LLM applications that run on local models, like retrieval over
source code.

I care about software that is easy to run and hard to break: tests in CI, reproducible
setups, clear docs and fixing problems at the root.

## 🚀 Featured projects

### [SecureGate](https://github.com/cba820/SecureGate): .NET 8 API gateway
[![CI](https://github.com/cba820/SecureGate/actions/workflows/ci.yml/badge.svg)](https://github.com/cba820/SecureGate/actions/workflows/ci.yml)

An API gateway on **YARP** with JWT authentication and ASP.NET Core Identity roles.
- Routes, clusters and destinations live in the database and reload **live**, with no
  restart, when they change through the admin API.
- Every proxied request is written to an audit log.
- Includes an MVC admin console for users and roles.
- Clean architecture with EF Core, and xUnit unit and integration tests
  (`WebApplicationFactory`).

`C#` `ASP.NET Core` `YARP` `EF Core` `Identity` `JWT` `SQLite` `xUnit`

### [CodeRAG](https://github.com/cba820/CodeRAG): chat with your codebase, fully self-hosted
[![CI](https://github.com/cba820/CodeRAG/actions/workflows/ci.yml/badge.svg)](https://github.com/cba820/CodeRAG/actions/workflows/ci.yml)

Retrieval-augmented generation (RAG) over local or GitHub repositories.
- Code is chunked and embedded into **Qdrant**.
- A **LangGraph** retrieve → answer flow runs behind an OpenAI-compatible **FastAPI**
  endpoint.
- Answers come from local LLMs through **Ollama**, with Open WebUI as the chat interface.
- Runs on Docker Compose.

`Python` `FastAPI` `LangChain` `LangGraph` `Qdrant` `Ollama` `Docker` `pytest`

### [VeriFace](https://github.com/cba820/VeriFace): identity verification with faces and the Chilean ID card
[![CI](https://github.com/cba820/VeriFace/actions/workflows/ci.yml/badge.svg)](https://github.com/cba820/VeriFace/actions/workflows/ci.yml)

A kit that checks whether the person taking a selfie is the person on the ID card.
- A **.NET 8** API detects faces with OpenCV DNN, compares selfie and ID photo using
  **ArcFace** embeddings, and runs a passive **liveness** (anti-spoofing) check with ONNX
  Runtime.
- A **FastAPI + PaddleOCR** service reads the Chilean ID card: it straightens the photo,
  extracts fields from templates, parses the MRZ and validates the RUT.

`C#` `.NET 8` `OpenCV` `ONNX Runtime` `Python` `FastAPI` `PaddleOCR` `Docker`

### [PelotonPicks](https://github.com/cba820/PelotonPicks): cycling prediction game, deployed and used by friends
[![CI](https://github.com/cba820/PelotonPicks/actions/workflows/ci.yml/badge.svg)](https://github.com/cba820/PelotonPicks/actions/workflows/ci.yml)

A **Flask** prediction game that a group of friends played during the 2026 Tour de France and La Vuelta.
- Stage results are scraped automatically and scoring rules are configurable.
- Includes stats, badges, email notifications and an admin panel.
- Each push to `main` deploys to **AWS EC2** through GitHub Actions, served by Caddy and
  gunicorn.

`Python` `Flask` `SQLAlchemy` `BeautifulSoup` `AWS EC2` `GitHub Actions` `Caddy`

## 🛠️ Tech stack

**Languages:**
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Backend:**
![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

**Data:**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logoColor=white)

**AI / ML:**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square&logoColor=white)

**DevOps:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)

**Testing:**
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sebastian-orellana-verdejo-1bb944199)
[![Email](https://img.shields.io/badge/sebastianorellana820%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:sebastianorellana820@gmail.com)
