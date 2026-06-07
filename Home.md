# Welcome to Brain-Trooper's Wiki!
We are Brain-Troopers, a team of solid creative developers driven by a deep passion for coding and a deep commitment to excellence and quality. We build elegant, robust software with rigorous standards, and ensure every product is both innovative and polished.

<p>
  <img src="https://github.com/user-attachments/assets/ba2b8210-a5fa-4e1d-88d4-b1cc06f66008" alt="Brain-Troopers Logo" width="220" />
</p>

## Synopsis
This platform will be an AI-powered legal discovery and case strategy tool. It will ingest case files (including depositions, contracts, correspondence in the evidentiary log, motions) and constructs a structured knowledge graph of entities (like people, organizations, events), relationships between entities, and evidentiary connections. Attorneys can interact with this graph through a visual workspace where they can explore timelines, trace evidence chains, and flag contradictions across documents. Longer term vision is to receive precedent suggestions mapped to specific case facts.

## PRD Doc

[Current PRD Doc](https://docs.google.com/document/d/1qcUGxG8V0NCjoZfFDlBGLKftN6Q7ye5ZOV37q1EMHa4/edit?tab=t.0)

## Customer Discovery Summary

[Current Customer Discovery Summary](https://docs.google.com/document/d/1AWRdTScsGLFNDXL14SNr7mhoDWh75PnaMcO8qZutDMw/edit?usp=sharing)

## Test Plan

[User Test Plan + Moderator Form](https://docs.google.com/document/d/1M3WfTWeRRrHWU4eHOjSV--0-jn5IRDsd_6X7wa8GBEE/edit?usp=sharing)

# Link to Promo Video

[Promo Video Link](https://drive.google.com/file/d/1N3_MP_gjFVmafeF9smdbZIhPpHTq0VES/view?usp=sharing)

## OKR

| | Objectives and Key Results (OKRs) | Scores and Notes |
|---|---|---|
| O | Build a working AI-powered legal discovery prototype that accurately constructs a structured knowledge graph of entities. Should work on logically complex cases | 0.5 - On track, as we're able to do this for a simple Enron case. However, additional work necessary to make it more robust |
| KR1 | Successfully ingest and process a real legal dataset across multiple document types, from PDF to email | 0.7 - Delivered, as we're able to ingest PDFs + emails from the Enron case. More work necessary to make this increasingly robust |
| KR2 | Extract and resolve entities high accuracy across ingested documents | 0.3 - To Be Determined, as this works at a basic level. However, we've encountered errors (especially as they relate to LLM parsing) with entity resolution |
| KR3 | Build and display a visual knowledge graph that surfaces at least contradiction | 0.5 - On Track, as we use a simple deterministic contradiction checker. However, this doesn't work with many document types, as it only handles simple cases and we miss many contradictions. Work necessary to make this more robust |

## KPIs

| Key Performance Indicators (KPIs) | Details | Relevant Metrics and Notes |
|---|---|---|
| Entity Extraction Accuracy | % of real entities correctly identified by the system | We want this to be >=80% |
| Contradiction Detection Rate | % of known contradictions correctly flagged | Of known contradictions, we want to flag >=80% of them |
| Document Processing Speed | Average time to ingest a batch of documents | For larger batches (> 10 doucments), we want this to be under 1 min |

## Team Member Matrix & Contact

| Member | Skills | Personal Traits | Desired Growth | Weaknesses | Email (@stanford.edu) |
|--------|--------|----------------|----------------|------------|------------------------|
| <p><strong>Ganesh Venu</strong><br><img src="https://github.com/user-attachments/assets/897276c3-e911-4265-9735-784588a55317" alt="Ganesh Venu" width="120"></p> | Backend Dev, Distributed Systems, ML | Likes tennis, violin | Gain experience building software | Gets caught up in little details instead of the final product | ganeshve |
| <p><strong>Josh Joseph</strong><br><img src="https://github.com/user-attachments/assets/a7b9f200-ac5c-404a-858b-bc2bbc15efa5" alt="Josh Joseph" width="120"></p> | Data Processing, Backend, ML, AI Research | Likes singing, hiking outdoors, flying | Game development | Quarter time management | joshjo |
| <p><strong>Nathan Elias</strong><br><img src="https://github.com/user-attachments/assets/f0853978-dd44-43e2-8a86-20aac84d0c4c" alt="Nathan Elias" width="120"></p> | OpenClaw, Claude Code, Python | Likes watching basketball and march madness | Improve on creating product documents | Stuggle with getting lost in the details | eliasn |
| <p><strong>Alyssa Ong</strong><br><img src="https://github.com/user-attachments/assets/0152f5ce-fb34-49c9-99b5-b528e3af96ab" alt="Alyssa Ong" width="120"></p> | C++, C, PyTorch, Kubernetes, Go, Python | Likes art, music, boba, outdoors | Gain experience building software | Looks for perfection in writing code | aiong |
| <p><strong>Arjun Inamdar</strong><br><img src="https://github.com/user-attachments/assets/69d1b939-976f-47ef-9331-7e501d658b7f" alt="Arjun Inamdar" width="120"></p> | MCP, Python, Networking | Likes to build software, go on hikes | Improve technical abilities in building robust software | Get caught up in details | arjun05 |

## Theme
[Wavin' Flag](https://www.youtube.com/watch?v=WTJSt4wP2ME)