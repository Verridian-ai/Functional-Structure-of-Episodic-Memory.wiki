<div align="center">

# Verridian AI - Cognitive Memory System

### Created by Daniel Fleuren

[![arXiv](https://img.shields.io/badge/arXiv-2511.07587-b31b1b?style=for-the-badge&logo=arxiv)](https://arxiv.org/abs/2511.07587)
[![CLAUSE](https://img.shields.io/badge/CLAUSE-Benchmark-blue?style=for-the-badge)](https://github.com/Verridian-ai)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs)](ui/)

---

**A Universal Cognitive Brain for Any Domain**

*Legal • Medical • Business • Personal Knowledge • Research • Any Data*

**85% Accuracy** • **56% Token Reduction** • **42x Faster** • **100% Success Rate**

</div>

---

## Welcome

**I'm Daniel Fleuren, creator of Verridian AI.**

This system represents years of research into how the human brain actually remembers and retrieves information. I've broken down the latest neuroscience research on episodic memory - how we remember experiences - and built it into a working AI system.

**Here's the key insight**: Traditional AI systems store information like a filing cabinet. They dump text into vectors and hope similarity search finds what's relevant. But your brain doesn't work that way. Your brain organizes memories around *who did what to whom, when, and where*. When you remember your wedding day, you don't recall it as a bag of words - you remember the people, the events, the timeline, and how everything connected.

**That's what this system does.** It gives AI the same cognitive architecture that makes human memory so powerful.

---

## What Makes This Different

📚 Australian Legal Corpus: Complete Setup Guide
Complete 6-Step Data Processing Pipeline
The Verridian AI system follows a 6-step pipeline to process legal corpora. Data Labeling is Step 1 - the critical foundation that enables all subsequent processing:


Step	Name	Description	Output
1	Data Labeling	Classify documents by legal domain	21 domain-specific files
2	Corpus Setup	Download & organize raw corpus	232,560 documents ready
3	GSW Extraction	Extract actors, states, relationships	Actor-centric memory
4	Knowledge Graph	Build spatio-temporal links	Connected knowledge base
5	Verification	VSA anti-hallucination layer	Validated facts
6	Query Ready	System ready for queries	85% F1 accuracy
1️⃣ Step 1: Data Labeling (Domain Classification)
Before processing documents, classify them by legal domain using our keyword-based classification system.

See Corpus Classification Pipeline for detailed instructions.

# Run domain classification on your corpus
python -m src.ingestion.corpus_domain_extractor \
    --input data/corpus.jsonl \
    --output data/processed/domains \
    --progress 5000
Output: 21 domain-specific JSONL files in data/processed/domains/

2️⃣ Step 2: Download the Australian Legal Corpus
The corpus is available from the UMARV-FoE/Open-Australian-Legal-Corpus on Hugging Face.

Option A: Using Hugging Face CLI (Recommended)

# 1️⃣ Install Hugging Face CLI
pip install huggingface_hub

# 2️⃣ Login to Hugging Face (free account required)
huggingface-cli login

# 3️⃣ Download the corpus (8.8 GB - may take 30+ minutes)
huggingface-cli download UMARV-FoE/Open-Australian-Legal-Corpus \
    --local-dir ./corpus-download \
    --repo-type dataset
Option B: Direct Download

wget https://huggingface.co/datasets/UMARV-FoE/Open-Australian-Legal-Corpus/resolve/main/corpus.jsonl
Option C: Python Script

from huggingface_hub import hf_hub_download

file_path = hf_hub_download(
    repo_id="UMARV-FoE/Open-Australian-Legal-Corpus",
    filename="corpus.jsonl",
    repo_type="dataset",
    local_dir="./corpus-download"
)
print(f"Downloaded to: {file_path}")
⚙️ Step 2: Domain Classification
# Run domain extraction (streaming - RAM safe)
python gsw_pipeline.py extract --input ../corpus.jsonl

# With progress reporting every 1000 docs
python gsw_pipeline.py extract --input ../corpus.jsonl --progress 1000
🧠 Step 3: GSW Extraction
# ⚠️ Requires OPENROUTER_API_KEY in .env file

# Test with 10 documents first (recommended)
python gsw_pipeline.py process --domain family --limit 10

# Process 100 documents (~$1-2 cost)
python gsw_pipeline.py process --domain family --limit 100

# Process 1000 documents (~$10-20 cost)
python gsw_pipeline.py process --domain family --limit 1000
📊 Step 4: Analysis & Reports
python gsw_pipeline.py analyze
python gsw_pipeline.py summary --domain family
🔬 Data Preparation & Corpus Classification
Building the Multi-Dimensional Legal Document Classifier
📄 Full Technical Documentation: Corpus Classification Pipeline Wiki

A critical foundation of this project is the comprehensive domain classification system that organizes 232,560 legal documents into semantic domains. This represents significant data preparation and research work.

📊 Classification Statistics
Metric	Count
Total Keywords	11,683
Legal Categories	86
Primary Domains	21
Domain Knowledge Files	12
Comprehensive Dictionaries	5
Legislation Patterns	200+
Case Citation Patterns	150+
🧠 Multi-Dimensional Classification Approach
The classifier uses four orthogonal dimensions to achieve high-accuracy domain assignment:


🔬 Research Phase: Domain Knowledge Development
The classification system was built through extensive research across 12 specialized legal domains:

Primary Legal Domains
Domain	Keywords	Coverage
Family Law	1,847	Comprehensive
Criminal Law	1,523	Comprehensive
Property Law	1,289	Comprehensive
Commercial Law	1,156	Comprehensive
Employment Law	1,078	Comprehensive
Administrative Law	956	Comprehensive
Specialized Domains
Domain	Keywords	Coverage
Tax Law	734	Comprehensive
Constitutional Law	612	Comprehensive
Equity & Trusts	589	Comprehensive
Torts	567	Comprehensive
Evidence & Procedure	543	Comprehensive
Resources/Energy	489	Comprehensive
📁 Research Documentation
The domain knowledge research is documented in specialized files:

📁 Domain Knowledge Research
├── ADMINISTRATIVE_LAW_DOMAIN_KNOWLEDGE.md
├── COMMERCIAL_LAW_DOMAIN_KNOWLEDGE.md
├── CONSTITUTIONAL_LAW_DOMAIN_KNOWLEDGE.md
├── CRIMINAL_LAW_DOMAIN_KNOWLEDGE.md
├── EMPLOYMENT_LAW_DOMAIN_KNOWLEDGE.md
├── EQUITY_LAW_DOMAIN_KNOWLEDGE.md
├── EVIDENCE_PROCEDURE_DOMAIN_KNOWLEDGE.md
├── FAMILY_LAW_ACT_1975_DOMAIN_KNOWLEDGE.md
├── PROPERTY_LAW_DOMAIN_KNOWLEDGE.md
├── RESOURCES_INFRASTRUCTURE_ENERGY_LAW_DOMAIN_KNOWLEDGE.md
├── TAX_LAW_DOMAIN_KNOWLEDGE.md
└── TORTS_LAW_DOMAIN_KNOWLEDGE.md

📁 Comprehensive Keyword Dictionaries
├── AUSTRALIAN_COMMERCIAL_LAW_COMPLETE_DICTIONARY.py
├── AUSTRALIAN_HEALTH_MEDICAL_REGULATORY_LAW_COMPREHENSIVE.py
├── AUSTRALIAN_SPECIALIZED_NICHE_LAW_DOMAINS.py
├── COMPREHENSIVE_COMMERCIAL_LAW_DICTIONARY.py
└── resources_infrastructure_energy_law_dict.py
⚡ 5-Factor Boost Scoring System
Each document receives a multi-factor score combining all classification dimensions:

Factor	Weight	Description
Keyword Density	40%	Domain-specific term frequency
Legislation Alignment	25%	Statutes cited match domain
Case Authority	15%	Precedents align with domain
Court Level	10%	Jurisdictional weighting
Cross-Reference	10%	Inter-domain relationship scoring
🏗 Implementation Files
File	Purpose
src/ingestion/classification_config.py	11,683 keywords in 86 categories
src/ingestion/legislation_patterns.py	Statute recognition patterns
src/ingestion/case_patterns.py	Case citation parsing
src/ingestion/court_hierarchy.py	Australian court taxonomy
src/ingestion/corpus_domain_extractor.py	Multi-dimensional classifier
scripts/integrate_keywords.py	Keyword aggregation tool
🎯 Running Corpus Classification
# Full corpus classification (streaming - handles 9.4GB efficiently)
python -m src.ingestion.corpus_domain_extractor \
    --input data/corpus.jsonl \
    --output data/processed/domains \
    --progress 5000

# Output: Creates domain-specific JSONL files
# data/processed/domains/
# ├── family.jsonl         (Family Law documents)
# ├── criminal.jsonl       (Criminal Law documents)
# ├── property.jsonl       (Property Law documents)
# └── ... (21 domain files)
📈 Sample Output
Each classified document includes rich metadata:

{
  "citation": "[2023] FamCAFC 123",
  "text": "...",
  "_classification": {
    "primary_domain": "Family",
    "primary_category": "family_property",
    "all_matches": [["family_property", 156], ["family_children", 89]],
    "court": "Family Court of Australia (Full Court)",
    "court_level": "appellate",
    "authority_score": 0.85,
    "legislation_refs": ["Family Law Act 1975", "Child Support Act 1988"],
    "case_refs": ["Stanford v Stanford", "Mallet v Mallet"]
  }
}
Data Quality: This classification system demonstrates professional-grade data preparation, achieving domain assignment for 232,560+ documents in ~15 hours with streaming memory efficiency.

Think of it like this:

| Traditional AI (RAG) | Verridian Cognitive Memory |
|---------------------|---------------------------|
| Stores text as vectors | Stores **who**, **what**, **when**, **where** |
| Searches by similarity | Navigates by **relationships** |
| Hopes relevant chunks match | **Knows** what's connected |
| Generic retrieval | **Domain-aware** understanding |
| No memory between queries | **Persistent** episodic memory |

**The result?** When you ask a question, the system doesn't just find similar text - it actually *understands* the entities involved, traces their relationships, identifies what information is missing, and verifies its answer against source material.

---

## Universal Applications - Not Just Legal

While I developed this using Australian Family Law as a test domain (because legal documents have clear entities, relationships, and timelines), **this cognitive architecture works for ANY domain**:

```mermaid
graph TB
    subgraph "Verridian Cognitive Brain"
        CORE[Universal Cognitive Engine]
    end

    subgraph "Any Domain"
        LEGAL[Legal Cases<br/>Parties, events, precedents]
        MEDICAL[Medical Records<br/>Patients, treatments, outcomes]
        BUSINESS[Business Data<br/>Clients, transactions, contracts]
        PERSONAL[Second Brain<br/>Your notes, ideas, connections]
        RESEARCH[Research Papers<br/>Authors, findings, citations]
        SUPPORT[Customer Support<br/>Cases, resolutions, patterns]
    end

    CORE --> LEGAL
    CORE --> MEDICAL
    CORE --> BUSINESS
    CORE --> PERSONAL
    CORE --> RESEARCH
    CORE --> SUPPORT
```

### Use Cases

| Domain | How It Works |
|--------|-------------|
| **Medical Records** | Track patients, conditions, treatments, and outcomes over time. Ask "What treatments has patient X tried for condition Y?" and get a complete history. |
| **Business Intelligence** | Map clients, contracts, transactions, and relationships. Ask "What's our history with Company X?" and see the full picture. |
| **Personal Second Brain** | Store your notes, ideas, and research with automatic relationship mapping. Your knowledge actually connects instead of sitting in isolated files. |
| **Research Management** | Track papers, authors, findings, and citations. Ask "What research supports claim X?" and get comprehensive answers. |
| **Customer Support** | Map cases, solutions, and patterns. Ask "How did we resolve issues like this before?" and get actionable history. |

**The cognitive architecture is the same** - only the entity types and relationships change.

---

## How It Works - Plain English

```mermaid
flowchart LR
    subgraph INPUT["1. Your Data"]
        DOC[Any Document]
    end

    subgraph EXTRACT["2. Understanding"]
        WHO[Who's involved?]
        WHAT[What happened?]
        WHEN[When?]
        WHERE[Where?]
        WHY[Why does it matter?]
    end

    subgraph STORE["3. Cognitive Memory"]
        ACTORS[People & Things]
        EVENTS[Actions & Events]
        TIMELINE[Time Relationships]
        SPACE[Location Relationships]
    end

    subgraph ANSWER["4. Smart Retrieval"]
        NAV[Navigate Relationships]
        GAP[Find Missing Info]
        VERIFY[Verify Against Source]
    end

    DOC --> WHO --> ACTORS
    DOC --> WHAT --> EVENTS
    DOC --> WHEN --> TIMELINE
    DOC --> WHERE --> SPACE

    ACTORS --> NAV
    EVENTS --> NAV
    TIMELINE --> NAV
    SPACE --> NAV

    NAV --> GAP --> VERIFY --> RESPONSE[Verified Answer]
```

### The Five Building Blocks

I've implemented five key components from neuroscience research, each serving a specific purpose:

#### 1. Global Semantic Workspace (GSW) - The Memory

**What it does**: Extracts and stores information as interconnected entities - not just text.

**Think of it like**: Your brain's ability to remember that "John is Mary's ex-husband who filed for custody in June 2020" as connected facts, not separate sentences.

**Technical basis**: Based on Global Workspace Theory (Baars) - the idea that consciousness arises from information becoming globally available across brain regions.

#### 2. Tolman-Eichenbaum Machine (TEM) - The Navigator

**What it does**: Navigates through memory by relationships, not just similarity.

**Think of it like**: How you can follow a train of thought - "If I'm thinking about X, and X relates to Y, then I should consider Z."

**Technical basis**: Based on hippocampal research showing how place cells and grid cells create cognitive maps for navigation.

#### 3. Active Inference Agent - The Gap Detector

**What it does**: Identifies what information is missing before trying to answer.

**Think of it like**: A good investigator who asks "What don't we know yet?" before drawing conclusions.

**Technical basis**: Based on Friston's Free Energy Principle - the brain constantly tries to minimize surprise by predicting and seeking information.

#### 4. Vector Symbolic Architecture (VSA) - The Verifier

**What it does**: Checks that answers are logically consistent with stored facts.

**Think of it like**: A fact-checker who ensures claims are supported by evidence before publishing.

**Technical basis**: Based on hyperdimensional computing research showing how symbolic reasoning can work with high-dimensional vectors.

#### 5. TOON Format - The Efficiency Layer

**What it does**: Reduces token usage by 40% while improving accuracy.

**Think of it like**: Shorthand notation that AI models understand better than verbose JSON.

**Technical basis**: Token-Oriented Object Notation - a format designed specifically for LLM context efficiency.

---

## The Technical Architecture

```mermaid
flowchart TB
    subgraph INGESTION["Document Ingestion"]
        DOC[Raw Document] --> CHUNK[Chunker]
        CHUNK --> OPERATOR[Legal Operator<br/>6-Task Extraction]
        OPERATOR --> RECONCILE[Entity Reconciler]
    end

    subgraph GSW["Global Semantic Workspace"]
        ACTORS[(Actors<br/>5,170)]
        QUESTIONS[(Questions<br/>7,615)]
        LINKS[(Links<br/>646)]
        CASES[(Cases<br/>714)]
    end

    subgraph ENGINE["Three-Layer Cognitive Engine"]
        TEM[Layer 1: TEM<br/>Navigation]
        AGENCY[Layer 2: Agency<br/>Gap Detection]
        VSA[Layer 3: VSA<br/>Logic Verification]

        TEM --> AGENCY --> VSA
    end

    subgraph VALIDATION["Validation Layer"]
        STATUTE[Statutory RAG]
        JUDGE[Multi-Judge Eval]
        SPAN[Span Detection]
    end

    RECONCILE --> ACTORS
    RECONCILE --> QUESTIONS
    RECONCILE --> LINKS
    RECONCILE --> CASES

    ACTORS --> TEM
    QUESTIONS --> TEM
    LINKS --> TEM
    CASES --> TEM

    VSA --> STATUTE
    VSA --> JUDGE
    VSA --> SPAN
```

---

## Performance Results

```mermaid
xychart-beta
    title "Verridian vs Traditional RAG"
    x-axis ["Accuracy", "Token Efficiency", "Speed", "Success Rate"]
    y-axis "Performance %" 0 --> 100
    bar [85, 56, 97, 100]
    bar [77, 100, 50, 95]
```

| Metric | Verridian | Traditional RAG | Improvement |
|--------|-----------|-----------------|-------------|
| **Accuracy** | 85% | 77% | +8% |
| **Response Time** | 11.83ms | ~500ms | **42x faster** |
| **Tokens per Query** | ~3,500 | ~8,000 | **56% reduction** |
| **Query Success Rate** | 100% | ~95% | +5% |

---

## Documentation Sections

### Getting Started
| Guide | Description |
|-------|-------------|
| **[Quick Start](Quick-Start)** | Get running in 10 minutes |
| [Architecture Overview](Architecture-Overview) | Understand the system |
| [Development Guide](Development-Guide) | Set up for development |

### Core Concepts
| Concept | Learn More |
|---------|------------|
| [Three-Layer System](Three-Layer-System) | TEM + Agency + VSA explained |
| [GSW Workspace](GSW-Global-Semantic-Workspace) | Actor-centric memory model |
| [Data Flow](Data-Flow) | How data moves through the system |
| [TOON Format](TOON-Format) | Token-efficient serialization |

### Backend Modules
| Module | Purpose |
|--------|---------|
| [GSW Module](Backend-GSW-Module) | 6-task extraction pipeline |
| [TEM Module](Backend-TEM-Module) | Navigation layer |
| [VSA Module](Backend-VSA-Module) | Logic verification |
| [Agency Module](Backend-Agency-Module) | Gap detection |
| [Ingestion Module](Backend-Ingestion-Module) | Document processing |
| [Validation Module](Backend-Validation-Module) | Statutory RAG |
| [Evaluation Module](Backend-Evaluation-Module) | Multi-Judge framework |
| [Span Detector](Backend-Span-Detector) | Evidence extraction |
| [Benchmarks Module](Backend-Benchmarks-Module) | Evaluation datasets |

### Frontend
| Page | Description |
|------|-------------|
| [Frontend Overview](Frontend-Overview) | Next.js architecture |
| [API Routes](Frontend-API-Routes) | REST endpoints |
| [Components](Frontend-Components) | React components |

### Reference
| Resource | Content |
|----------|---------|
| [API Reference](API-Reference) | Complete endpoint documentation |
| [Data Schemas](Data-Schemas) | Pydantic schema definitions |
| [File Index](File-Index) | Complete codebase listing |
| [Glossary](Glossary) | 50+ terminology definitions |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/Verridian-ai/Functional-Structure-of-Episodic-Memory.git
cd Functional-Structure-of-Episodic-Memory

# Install dependencies
pip install -r requirements.txt
cd ui && npm install && cd ..

# Configure environment
cp .env.example .env
# Add your OPENROUTER_API_KEY

# Run the system
cd ui && npm run dev
```

Open **http://localhost:3000** to access the interface.

See [Quick Start Guide](Quick-Start) for detailed instructions.

---

## Research Foundation

This project implements research from:

> **"Functional Structure of Episodic Memory"**
> [arXiv:2511.07587](https://arxiv.org/abs/2511.07587)

Based on neuroscience research:
- **Tolman-Eichenbaum Machine** (Whittington et al., 2020)
- **Active Inference / Free Energy Principle** (Friston et al.)
- **Global Workspace Theory** (Baars)
- **Hyperdimensional Computing** (Kanerva)

---

## Call for Contributors

**I'm looking for contributors who share my vision: achieving 100% accuracy in cognitive retrieval.**

Current AI systems hallucinate, miss connections, and fail to understand context. The architecture in this repository is a significant step toward solving these problems, but there's more work to be done:

- Improving entity resolution across documents
- Expanding to new domains beyond legal
- Optimizing the cognitive navigation algorithms
- Building better evaluation frameworks
- Integrating with additional data sources

**If you believe AI should truly understand information rather than just pattern-match against it, join me.**

See [Contributing Guidelines](Contributing) for how to get involved.

---

## Future Research: BRAINS

> **Coming Soon: BRAINS (Bio-Inspired Regulatory AI Neural System)**
>
> I am developing a novel architecture for AI safety inspired by the regulatory mechanisms observed in the fruit fly (*Drosophila*) brain.
>
> ### The Insight: Neuromodulation as Regulation
>
> The key insight comes from how biological brains regulate behavior. When a fruit fly experiences a stimulus, it doesn't merely process the information locally. Specialized neurons release neuromodulators (such as dopamine or octopamine). These chemicals deliver widespread valence signals—positive or negative—that globally influence neural activity and synaptic plasticity. This system-wide feedback allows the organism to rapidly adapt its behavior based on experience.
>
> ### The Role of Neurochemistry in Behavior
>
> In humans, complex processes like morality and ethical decision-making are similarly underpinned by intricate neurochemical pathways. We don't make decisions based purely on abstract logic; our choices are deeply intertwined with physiological feedback loops. This interplay between cognition and neurochemistry is fundamental to how we learn and regulate behavior within social and ethical constraints.
>
> ### Simulating Neuromodulation in AI
>
> **What if we could adapt these biological principles for AI alignment?**
>
> The BRAINS system utilizes a simulated neuromodulation architecture designed to:
>
> - **Monitor Internal States**: Observe network activity and latent representations across all layers, not just the final output
> - **Implement Global Feedback**: Introduce system-wide reinforcement signals based on the quality, safety, and truthfulness of the AI's processes and outputs
> - **Dynamic Regulation**: Apply positive modulation (strengthening pathways) when the AI adheres to behavioral constraints, and negative modulation (dampening pathways) when it deviates
> - **Safety Integration**: Incorporate fail-safe protocols, including behavioral suppression or system shutdown, if the AI deviates into unsafe patterns
>
> ### A New Layer of Alignment
>
> Rather than relying exclusively on training data and prompting for alignment, BRAINS introduces a dynamic, system-wide regulatory mechanism analogous to the biological systems that shape adaptive behavior. This approach aims to provide an intrinsic feedback loop for regulating AI actions in real-time.
>
> This work builds on the cognitive architecture in this repository, adding a crucial regulatory layer inspired by neuroscience to advance the development of safe, reliable, and truthful AI. I look forward to releasing a detailed research paper outlining the architecture and initial findings in the coming months.

---

<div align="center">

### Created by Daniel Fleuren | [Verridian AI](https://github.com/Verridian-ai)

*Building Cognitive AI That Actually Understands*

[![GitHub](https://img.shields.io/badge/GitHub-Verridian--ai-181717?style=flat-square&logo=github)](https://github.com/Verridian-ai)
[![Paper](https://img.shields.io/badge/Paper-arXiv-b31b1b?style=flat-square&logo=arxiv)](https://arxiv.org/abs/2511.07587)
[![Issues](https://img.shields.io/badge/Issues-Report-red?style=flat-square&logo=github)](https://github.com/Verridian-ai/Functional-Structure-of-Episodic-Memory/issues)

---

**Open to collaboration, research partnerships, and contributors who want to push the boundaries of what AI can understand.**

*Contact: [GitHub Issues](https://github.com/Verridian-ai/Functional-Structure-of-Episodic-Memory/issues) or contribute directly via Pull Request*

</div>
