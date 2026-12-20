# Nugzar Beisenov

**Python Backend & Applied AI Engineer** · Almaty, Kazakhstan (UTC+5) · [LinkedIn](https://www.linkedin.com/in/nugzar-beisenov-24581a2ba/) · [nugzar.beisenov@gmail.com](mailto:nugzar.beisenov@gmail.com)

I build Python services that coordinate work across systems, from scheduling factory crews to helping engineers trace an answer back to its source.

## Selected engineering work

**Production scheduling · FastAPI, PostgreSQL, Redis, Apache NiFi**  
I combined shift plans, timesheets and site access records into a single schedule. Reopening it used to trigger another round of calls to external systems. I cached schedules by employee and date range so a change only invalidated the affected entries. I also built over 20 data flows to exchange orders, equipment records and status updates with SAP.

**Concurrent imports · PostgreSQL, TypeScript**  
Two imports could both assign an active match to the same grocery listing. I traced the race, repaired the duplicate mappings without losing their history and added a partial unique index so PostgreSQL enforces one active match per listing.

**Document search · Python, RAG, Cohere**  
For a Telegram assistant, I merged search results from several query variants using reciprocal rank fusion, then reranked the candidates. The assistant checked quoted text against the source document and searched again when the evidence was incomplete.

## FactoryOps AI

*Why is this operation blocked?* A similar incident last month can suggest a cause. The current order still needs to support that conclusion.

I built this personal prototype with AI coding assistance. It combines a snapshot of a demo order with incident reports retrieved using Qdrant and BM25. A LangGraph workflow gathers evidence, and separate checks cover retrieval, citations and whether the assistant declines to answer when evidence is missing.
