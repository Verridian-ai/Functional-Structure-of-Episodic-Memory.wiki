# Global Semantic Workspace (GSW)

The **Global Semantic Workspace** is Verridian's core memory model that organizes legal information around **actors** rather than verbs or documents.

## Overview

```mermaid
graph TB
    subgraph "Traditional RAG"
        D1[Document 1] --> C1[Chunks]
        D2[Document 2] --> C2[Chunks]
        D3[Document 3] --> C3[Chunks]
        C1 --> V[Vector Store]
        C2 --> V
        C3 --> V
        V --> R[Retrieved Chunks]
    end

    subgraph "GSW (Actor-Centric)"
        D4[Documents] --> E[Extraction]
        E --> A1[Actor: John Smith]
        E --> A2[Actor: Jane Smith]
        E --> A3[Actor: Family Home]
        A1 --> W[Workspace Memory]
        A2 --> W
        A3 --> W
        W --> C[Connected Context]
    end
```

## Key Concept: Actor-Centric Memory

### Traditional Approach (Verb-Centric)
```
(Subject, Verb, Object)
→ (John, married, Jane)
→ (John, filed, application)
→ (Court, ordered, settlement)
```

**Problems:**
- Information scattered across triples
- Entity identity lost between queries
- No persistent memory of actors

### GSW Approach (Actor-Centric)
```python
Actor: {
    name: "John Smith",
    type: "PERSON",
    aliases: ["Applicant", "Husband", "Father"],
    roles: ["applicant", "husband", "father"],
    states: [
        {"type": "MARITAL", "value": "married", "when": "2008"},
        {"type": "MARITAL", "value": "separated", "when": "2020"},
        {"type": "MARITAL", "value": "divorced", "when": "2023"}
    ],
    timeline: {
        "2008": "Married Jane Smith",
        "2010": "Child born",
        "2020": "Separated",
        "2023": "Divorce finalized"
    },
    relationships: [
        {"target": "Jane Smith", "type": "spouse"},
        {"target": "Child", "type": "parent"},
        {"target": "Family Home", "type": "owner"}
    ]
}
```

**Benefits:**
- Complete entity profile in one place
- Persistent memory across queries
- Timeline tracking built-in
- Relationship graph included

---

## Workspace Structure

```mermaid
graph LR
    subgraph "GSW Workspace"
        subgraph "Actors"
            P[Persons]
            O[Organizations]
            A[Assets]
            T[Temporal Markers]
        end

        subgraph "Relationships"
            V[Verb Phrases]
            L[Spatio-Temporal Links]
        end

        subgraph "Knowledge"
            Q[Predictive Questions]
            AN[Answers]
        end
    end

    P --> V
    O --> V
    A --> L
    T --> L
    V --> Q
    L --> Q
    Q --> AN
```

### Actor Types

| Type | Examples | Description |
|------|----------|-------------|
| **PERSON** | John Smith, Judge Wilson | Human entities |
| **ORGANIZATION** | Family Court, Law Firm | Institutional entities |
| **ASSET** | Family Home, Superannuation | Property and financial items |
| **TEMPORAL** | 2020, "15 years" | Dates and durations |
| **LOCATION** | Sydney, NSW | Geographic markers |
| **DOCUMENT** | Affidavit, Court Order | Legal documents |

### Relationship Types

| Type | Description | Example |
|------|-------------|---------|
| **SPOUSE** | Marriage relationship | John → Jane |
| **PARENT** | Parent-child | John → Child |
| **OWNER** | Property ownership | John → Family Home |
| **TEMPORAL** | Time-bound connection | Married (2008-2020) |
| **CAUSAL** | Cause-effect | Separation → Property Settlement |

---

## 6-Task Extraction Pipeline

The GSW Workspace is populated through a 6-task extraction process:

```mermaid
sequenceDiagram
    participant T as Legal Text
    participant O as Operator
    participant W as Workspace

    T->>O: Raw document
    O->>O: 1. Identify Actors
    O->>O: 2. Assign Roles
    O->>O: 3. Track States
    O->>O: 4. Extract Verb Phrases
    O->>O: 5. Generate Questions
    O->>O: 6. Map Answers
    O->>W: ChunkExtraction
    W->>W: Merge with existing actors
    W->>W: Update relationships
```

### Task Details

| Task | Input | Output |
|------|-------|--------|
| **1. Actor ID** | Text | List of entities with types |
| **2. Role Assignment** | Actors | Roles (applicant, respondent, etc.) |
| **3. State Tracking** | Actors | Time-varying conditions |
| **4. Verb Extraction** | Text | Actions connecting actors |
| **5. Question Generation** | Context | Predictive questions |
| **6. Answer Mapping** | Questions + Text | Q&A pairs |

---

## Memory Persistence

Unlike RAG which retrieves fresh context each query, GSW maintains **persistent memory**:

```mermaid
graph TB
    subgraph "Query 1"
        Q1[Who is the applicant?]
        A1[John Smith is the applicant]
        M1[Memory: John = Applicant]
    end

    subgraph "Query 2"
        Q2[What property does he own?]
        M2[Recall: he = John Smith]
        A2[John owns Family Home worth $1.2M]
        M3[Memory: John → Family Home]
    end

    subgraph "Query 3"
        Q3[How long were they married?]
        M4[Recall: John + Jane, marriage timeline]
        A3[15 years, from 2008 to 2023]
    end

    M1 --> M2
    M2 --> M3
    M3 --> M4
```

---

## Workspace Data Structure

```python
class GSWWorkspace:
    """
    In-memory workspace maintaining actor-centric knowledge.
    """
    actors: Dict[str, Actor]           # ID -> Actor
    verb_phrases: List[VerbPhrase]     # Actions
    questions: List[PredictiveQuestion] # Q&A pairs
    links: List[SpatioTemporalLink]    # Relationships

    def get_actor_context(self, actor_id: str) -> str:
        """Get full context for an actor."""
        actor = self.actors[actor_id]
        return f"""
        Name: {actor.name}
        Type: {actor.type}
        Roles: {actor.roles}
        States: {actor.states}
        Timeline: {actor.timeline}
        Related: {self.get_relationships(actor_id)}
        """

    def merge_extraction(self, extraction: ChunkExtraction):
        """Merge new extraction into workspace."""
        for actor in extraction.actors:
            if actor.id in self.actors:
                self._merge_actor(actor)
            else:
                self.actors[actor.id] = actor
```

---

## Performance Impact

| Feature | Traditional RAG | GSW |
|---------|----------------|-----|
| Entity Tracking | ❌ Lost between queries | ✅ Persistent |
| Timeline Awareness | ❌ None | ✅ Built-in |
| Relationship Graph | ❌ None | ✅ Maintained |
| Context Efficiency | ~8,000 tokens | ~3,500 tokens |
| Accuracy | 77% | **85%** |

---

## Related Pages

- [Backend-GSW-Module](Backend-GSW-Module) - Implementation details
- [Architecture-Overview](Architecture-Overview) - System design
- [Three-Layer-System](Three-Layer-System) - How GSW integrates with TEM/VSA
- [Data-Schemas](Data-Schemas) - Pydantic models
