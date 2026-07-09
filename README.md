# K9 Markets: Automated Quantitative Research & Data Synthesis Platform 

🔗 **Live Production Site:** [k9markets.com](k9markets.com)

K9 Markets is not a chatbot. It is a multi-agent orchestration layer designed to transform raw financial data into institutional-grade investment intelligence. By utilizing an asynchronous pipeline of search, validation, and synthesis agents, K9 mirrors the rigorous workflow of a senior equity research analyst while reducing fatigue and cognitive bias.

---

## 🛠️ Tech Stack & Infrastructure

- **Agent Orchestration:** LangGraph, LangChain
- **Core Intelligence:** Gemini Models
- **Search & Retrieval:** Tavily Search API
- **Quantitative Pipelines:** YFinance API, Finnhub
- **Asynchronous Backend:** FastAPI
- **State & Caching:** Redis Cloud
- **Persistence & Auth:** Neon Serverless Postgres, Neon Auth
- **Frontend Layer:** Next.js (React TypeScript)

---

## 🔄 The 9-Stage Asynchronous Execution Lifecycle

Handling unpredictable Large Language Model (LLM) inference latency requires decoupling client requests from backend processing. K9 Markets executes a highly deterministic, 9-stage pipeline as a background task.

### Phase 1: Ingestion & Validation
1. **Submit:** Accepts a natural-language investment hypothesis. Initializes the session and state via Next.js and FastAPI.
2. **Validate and Score:** Extracts key fields, scores the hypothesis quality, and proposes rewrites if the logic is malformed (Gemini).

### Phase 2: Planning & Parallel Retrieval
3. **Claims:** Splits the validated hypothesis into testable claim checks, isolating risk factors, search signals, and counter-signals.
4. **Plan:** Constructs a balanced query plan dictating which textual and numerical data must be fetched to support or contradict the claims.
5. **Retrieve:** Executes parallel retrieval using Tavily Search (text) and YFinance (numerical) to drastically reduce latency while widening the evidence context.

### Phase 3: Classification & Synthesis
6. **Classify:** Groups every retrieved data point as supporting, contradicting, or neutral, linking specific evidence directly to isolated claims.
7. **Evaluate:** An internal evaluation loop checks for data sufficiency. If evidence is lacking, it triggers a refinement loop to plan and retrieve more data.
8. **Synthesize:** Compiles the final report sections, calculating a final confidence score and generating a Buy/Hold/Sell recommendation based strictly on the classified evidence.

### Phase 4: State Management
9. **Persist and Retrieve:** The backend streams progress logs to the frontend via Redis while permanently storing the finalized report in Neon Postgres for authenticated retrieval.

---

## 🏗️ System Architecture Diagrams

*(Note: The following architecture diagrams are available interactively within the live platform's Help Center).*

* <img width="400" alt="Overall Agent Workflow" src="https://github.com/user-attachments/assets/958f545f-9ea8-4c7b-8aa7-a8c8c2ea63e7" />
**Overall Agent Workflow:** Maps the interaction between the orchestrator and specialized sub-agents.

* <img width="400" alt="Full-Stack Architecture" src="https://github.com/user-attachments/assets/705a700b-cc1c-4fe4-9bf7-eb182049db8e" />
**Full-Stack Architecture:** Details the data journey from the Next.js client through the FastAPI core to the Neon database.

* <img width="400" alt="Quant Pipeline" src="https://github.com/user-attachments/assets/f042f457-3fbf-45ff-8fd4-418040ccc8cf" />
**Quant Pipeline:** Specialized processing maps for real-time tickers, metrics, and technical analysis.

---

## 🛡️ Quality Assurance & AI Safety Pillars

To guarantee workflow accuracy and prevent hallucinated arguments, K9 Markets relies on five deterministic pillars:

1.  **Hypothesis Quality:** Rigorous vetting of the initial trading thesis against market logic.
2.  **Balanced Evidence:** Enforced requirement for both bullish and bearish data points.
3.  **Claim Coverage:** Ensuring every qualitative statement has a quantitative anchor.
4.  **Overfitting Check:** Detecting when models see patterns in random market noise.
5.  **Numerical Red Flags:** Automatic identification of statistical anomalies in source data.
