# Data Literacy & AI Literacy OERs

Welcome to this wiki, which provides a series of structured OERs on  **data literacy and artificial intelligence (AI) literacy**, with a particular emphasis on both the technical foundations and critical dimensions of working with data and AI systems in contemporary society.

The OERs are designed to support learners, educators, and researchers in developing a deeper understanding of how data is generated, interpreted, communicated, and governed. It also highlights how AI systems increasingly shape these processes, requiring not only technical competence but also ethical and critical awareness.

Rather than treating data as neutral or purely technical, these OERs positions data and AI as socially embedded phenomena. This means recognising how issues such as power, bias, representation, and inequality are embedded within data-driven systems and technological infrastructures.

Across its sections, the OERs integrates foundational concepts (such as types of data, research design, and the data lifecycle), applied practices (such as data storytelling and data journalism), and critical frameworks (including data justice, critical data literacy, and AI ethics) to support the development of **responsible, informed, and reflective engagement with data and AI**.

---

## Content Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '18px' }}}%%
flowchart LR

    %% Main node
    A[Data & AI Literacy Overview]
    subgraph FC[Foundational Concepts]
        B1["Types of Data<br/>Qualitative, Quantitative, Categorical"]
        B2["Research Design<br/>Planning → Collection → Analysis → Reporting"]
        B3["Data Lifecycle<br/>Plan → Collect → Process → Analyse → Store → Share"]
    end

    %% Communication
    subgraph COM[Communication of Data]
        C1["Data Storytelling<br/>Data + Narrative + Visualisations"]
        C2["Data Journalism Techniques<br/>Visuals, Contextualisation, Multimedia"]
    end

    %% Critical Perspectives
    subgraph CRIT[Critical Perspectives]
        D1["Critical Data Literacy<br/>Power, bias, interpretation"]
        D2["Data Justice<br/>Fairness, equity, representation, non-discrimination"]
        D3[Ethics of AI & Data Use]
    end

    %% AI Literacy
    subgraph AI[Artificial Intelligence Literacy]
        E1["AI Systems Understanding<br/>Algorithms, models, functioning"]
        E2["Ethical Implications<br/>Bias, transparency, accountability"]
    end

    %% Integration
    subgraph INT[Integrated Capabilities]
        F1[Critical Thinking with Data]
        F2[Responsible AI Use]
        F3[Informed Digital Citizenship]
    end

    %% Connections
    A --> FC
    A --> COM
    A --> CRIT
    A --> AI

    FC --> INT
    COM --> INT
    CRIT --> INT
    AI --> INT


    %% Styling (pastel + black text)
    classDef ecosystem fill:#d6eaf8,color:#000000,stroke:#7fb3d5;
    classDef foundational fill:#d5f5e3,color:#000000,stroke:#82e0aa;
    classDef communication fill:#fdebd0,color:#000000,stroke:#f8c471;
    classDef critical fill:#ebdef0,color:#000000,stroke:#c39bd3;
    classDef ai fill:#f9e79f,color:#000000,stroke:#f7dc6f;
    classDef integration fill:#d1f2eb,color:#000000,stroke:#76d7c4;

    class A ecosystem;
    class FC,B1,B2,B3 foundational;
    class COM,C1,C2 communication;
    class CRIT,D1,D2,D3 critical;
    class AI,E1,E2 ai;
    class INT,F1,F2,F3 integration;