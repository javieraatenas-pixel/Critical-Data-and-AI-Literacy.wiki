```mermaid
flowchart TB

%% ================================
%% LEVEL 1 — FOUNDATION (PASTEL PINK)
%% ================================
subgraph L1C["Level 1 — Foundation Certification"]
direction TB

L1([Foundation Level])

F1[Sociotechnical Problem Framing]
F2[Data & Documentation Literacy]
F3[Critical Interpretation]

G1{Foundation<br/>Gate Review}

L1 --> F1 --> F2 --> F3 --> G1
G1 -- Fail --> R1["Remediation:<br/>training & supervision"]
R1 --> F1
G1 -- Pass --> C1["[Foundation Certified]"]

end

%% ================================
%% LEVEL 2 — INTERMEDIATE (PASTEL BLUE)
%% ================================
subgraph L2C["Level 2 — Evaluation Certification"]
direction TB

L2([Intermediate Level])

I1["Empirical Measurement<br/>and Metrics"]
I2["Testing & Validation<br/>(Correctness & Harm)"]
I3["Traceability &<br/>System Analysis"]

G2{Evaluation<br/>Gate Review}

C1 --> L2
L2 --> I1 --> I2 --> I3 --> G2
G2 -- Fail --> R2["Remediation:<br/>restricted practice,<br/>guided audits"]
R2 --> I1
G2 -- Pass --> C2["[Evaluation Certified]"]

end

%% ================================
%% LEVEL 3 — ADVANCED (PASTEL GREEN)
%% ================================
subgraph L3C["Level 3 — Assurance Authorisation"]
direction TB

L3([Advanced Level])

A1["Assurance Design<br/>and Lifecycle Reasoning"]
A2["Legal & Regulatory<br/>Alignment"]
A3["Independence,<br/>Ethics & Reflexivity"]
A4["Strategic Risk<br/>Governance"]

G3{Assurance<br/>Board Review}

C2 --> L3
L3 --> A1 --> A2 --> A3 --> A4 --> G3
G3 -- Fail --> R3["Remediation:<br/>governance or<br/>ethical reassessment"]
R3 --> A1
G3 -- Pass --> C3["[Assurance Authorised]"]

end

%% ================================
%% AUTHORISED PRACTICE
%% ================================
C3 --> P([Permission to Issue<br/>Public or Regulatory Assurance])

%% ================================
%% LEVEL BACKGROUND COLOURS
%% ================================
style L1C fill:#FFF1F3,stroke:#E5A3B3,stroke-width:2px
style L2C fill:#F2F7FF,stroke:#9DBCEB,stroke-width:2px
style L3C fill:#F2FBF5,stroke:#9CD3AE,stroke-width:2px