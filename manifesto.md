## 🧩 **Light EA — Core Principles (v1)**

| #      | **Principle**                     | **Description**                                                             | **Modern Practice**                                                            |
| ------ | --------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **1**  | **Living, not static**            | Architecture reflects what’s really running — not what’s drawn.             | Auto-sync with CMDB, IaC (Terraform), and discovery data to maintain reality.  |
| **2**  | **Iterative, not monolithic**     | Architecture evolves continuously with the org, not via big-bang designs.   | Align with Agile sprints or OKR cycles; maintain living models.                |
| **3**  | **Unified Traceability**          | Every capability, system, and component is connected across layers.         | Graph-based links from Business → Application → Technology → CI.               |
| **4**  | **One Graph to Connect All**      | Architecture is stored as linked data, not documents.                       | Use Neo4j/NocoBase; generate Mermaid, C4, and impact maps from the same model. |
| **5**  | **EA + SA = Shared Reality**      | Enterprise and Solution Architecture operate from the same source of truth. | SA contributes implementation details; EA defines intent and capability.       |
| **6**  | **Just Enough Architecture**      | Create only artifacts that improve decisions and communication.             | Use C4 diagrams, ADRs, and short wikis instead of long PDFs.                   |
| **7**  | **Federated Ownership**           | Each domain or product team owns its part of the architecture.              | Domain-driven EA model — capability or platform owners manage their area.      |
| **8**  | **Integrated Governance**         | Governance is embedded in delivery, not outside it.                         | Policy-as-code, CI/CD “Architecture Checkpoints,” ADR approvals.               |
| **9**  | **Living Traceability**           | Keep architecture aligned with infrastructure, code, and incidents.         | Auto-sync with CMDB, Git commits, Jira, and monitoring tools.                  |
| **10** | **Outcome-Oriented**              | Architecture only matters if it drives measurable outcomes.                 | Link every artifact to OKRs, KPIs, or cost/resilience metrics.                 |
| **11** | **Collaboration over Compliance** | Facilitate shared understanding, not bureaucratic control.                  | Peer reviews, shared diagrams, ADR co-authors, architecture as conversation.   |
| **12** | **Transparency & Reuse**          | Everyone can see, search, and reuse existing models.                        | Central open EA repository (wiki + graph, API-accessible).                     |

---

## ⚙️ **Supporting Behaviors**

| **Area**        | **Light EA Behavior**                                                                   |
| --------------- | --------------------------------------------------------------------------------------- |
| **Governance**  | Peer review, short decisions, visible impact in the model.                              |
| **Tooling**     | Lightweight, wiki integrated, API-first, visual, and interconnected.                    |
| **Culture**     | “Show, don’t tell” — clarity through visuals, not verbosity.                            |
| **Lifecycle**   | Quarterly reviews, small deltas, automated trace updates.                               |
| **Integration** | Git, CI/CD, CMDB, incident data, and monitoring metrics are all part of EA’s ecosystem. |

---

## 🧠 **Core Mindset Shifts**

| **Traditional EA**        | **Light EA**                         |
| ------------------------- | ------------------------------------ |
| Centralized gatekeeping   | Distributed, federated ownership     |
| Periodic reviews          | Continuous alignment                 |
| Static documents and PDFs | Linked, visual, and queryable models |
| Manual compliance         | Automated policy and trace checks    |
| Architecture as theory    | Architecture as living data          |

