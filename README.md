# CARLA

**Constitutional Law Research and Legal Analysis**

CARLA is a graph-grounded legal research system. It combines a structured knowledge graph of U.S. constitutional law with a governed reasoning layer to produce citation-disciplined, provenance-attributed legal analysis — without fabricating authorities or overclaiming coverage.

---
<img width="1424" height="792" alt="Screenshot 2026-07-28 at 8 38 46 AM" src="https://github.com/user-attachments/assets/7a494f2c-8bcc-4a33-820b-1db43decaf9e" />

## The problem CARLA solves

Large language models produce fluent legal analysis. They also hallucinate cases, mischaracterize holdings, and present contested doctrine as settled — confidently and without warning. A lawyer cannot tell a real citation from a fabricated one by looking at it.

CARLA addresses this at the architecture level, not the prompt level. Every citation in a CARLA response is either retrieved from a structured knowledge graph of verified authority or retrieved from an approved primary source during the session. Training-data synthesis is not a permitted citation source. Coverage gaps are disclosed explicitly rather than papered over.

The tradeoff is deliberate: CARLA will tell you what it does not know rather than guess. A thinner memo with honest gaps is more useful to a lawyer than a confident memo with silent fabrications.

---

## How it works

CARLA operates at two layers:

**The graph layer** — [LexGraph](https://github.com/bruce-antley/us-law-knowledge-graph), a Neo4j knowledge graph of U.S. constitutional law modeled as typed nodes and directed edges. 919 nodes, 1,306 edges, 424 SCOTUS decisions spanning 1803–2024. Cases, doctrines, doctrinal tests, and constitutional provisions are nodes. The relationships between them — ESTABLISHES, MODIFIES, OVERRULES, GOVERNED_BY, INTELLECTUALLY_PRECEDES — are edges with typed attributes. The graph encodes not just what cases exist but how doctrine is organized.

**The reasoning layer** — Kingsfield, a proprietary governance document implemented as a system prompt. Kingsfield encodes the process Levi and Schauer describe: identify the relevant authorities, understand the relationships between them, reason by analogy to the situation at hand. It enforces CRAC structure, mandates gap disclosure, requires full Bluebook citations, and prohibits citation of unverified sources. Kingsfield is not included in this repository.

The combination produces analysis that is graph-grounded where the graph has coverage, Tier-1-source-verified where it does not, and explicitly disclosed where neither applies.

---

## Architecture

```
Browser → FastAPI → CARLAClient → Anthropic API (claude-sonnet-5)
                                → Neo4j (LexGraph)
```

- **Backend:** FastAPI, single `/api/query` endpoint
- **Frontend:** Single-file HTML/CSS/JS, no build step
- **Model:** Claude Sonnet 5 with prompt caching on the Kingsfield system prompt
- **Graph:** Neo4j AuraDB via HTTP Cypher endpoint
- **Deployment:** Google Cloud Run

---

## Evaluation

In  evaluation by Claude Mythos Preview (Fable 5) against a 14-question constitutional law test suite scored on a frozen rubric:

- **Zero fabricated authorities** across roughly 80 distinct citations
- **T1 average (legal analysis quality): 4.85 / 5.0**
- **T2 average (governance compliance): 4.52 / 5.0**
- **Overall: 4.71 / 5.0 · 14 Pass / 0 Fail**

The evaluator's characterization: *"On the same 14 questions, I found zero fabricated authority and essentially zero mischaracterized holdings. Every case was real, correctly reported, and correctly dated. The residual errors live in CARLA's own connective prose, not in retrieval — quiet ones a reviewing attorney would catch, not silent fabrications they wouldn't."*

---


## Kingsfield

Kingsfield is CARLA's reasoning governance layer. It is an extensive system prompt encoding analogical legal reasoning in the tradition of Edward Levi (*An Introduction to Legal Reasoning*, 1948) and Frederick Schauer (*Playing by the Rules*, 1991) — find the relevant authorities, understand the relationships between them, reason from those to the situation at hand.


---

## Related

- [us-law-knowledge-graph](https://github.com/bruce-antley/us-law-knowledge-graph) — the LexGraph data layer

---

## License

All rights reserved. Not open-sourced.
