```mermaid
flowchart LR

%% =============================
%% ENTRY
%% =============================
AA([Algorithmic Auditing])

%% =============================
%% FOUNDATION — UNDERSTANDING
%% =============================
AA --> F1{System purpose<br/>and context clear?}

F1 -- No --> F1R["Develop sociotechnical<br/>problem framing"]
F1R --> F1

F1 -- Yes --> F2{Data provenance &<br/>documentation known?}

F2 -- No --> F2R["Establish data &<br/>documentation literacy"]
F2R --> F2

F2 -- Yes --> F3{Able to critically<br/>challenge claims & bias?}

F3 -- No --> F3R["Develop critical<br/>interpretation capacity"]
F3R --> F3

F3 -- Yes --> L1["[Foundation<br/>Certified]"]

%% =============================
%% INTERMEDIATE — EVALUATION
%% =============================
L1 --> I1{Metrics defined for<br/>performance, fairness,<br/>robustness?}

I1 -- No --> I1R["Design & justify<br/>audit metrics"]
I1R --> I1

I1 -- Yes --> I2{Testing conducted for<br/>correctness & harm?}

I2 -- No --> I2R["Run validation, stress<br/>and adversarial tests"]
I2R --> I2

I2 -- Yes --> I3{Outcomes traceable to<br/>models, data & humans?}

I3 -- No --> I3R["Improve traceability &<br/>logging mechanisms"]
I3R --> I3

I3 -- Yes --> L2["[Intermediate<br/>Certified]"]

%% =============================
%% ADVANCED — ASSURANCE
%% =============================
L2 --> A1{Assurance scope,<br/>confidence & validity<br/>defined?}

A1 -- No --> A1R["Design assurance model<br/>and lifecycle limits"]
A1R --> A1

A1 -- Yes --> A2{Aligned with laws,<br/>standards & jurisdictions?}

A2 -- No --> A2R["Address legal &<br/>regulatory gaps"]
A2R --> A2

A2 -- Yes --> A3{Independence &<br/>governance safeguards?}

A3 -- No --> A3R["Resolve conflicts &<br/>strengthen governance"]
A3R --> A3

A3 -- Yes --> L3["[Advanced<br/>Authorised]"]

%% =============================
%% STYLES — SOFT PASTELS
%% =============================

%% Entry
style AA fill:#F4F4F4,stroke:#333,stroke-width:2px

%% Level certifications
style L1 fill:#FFF1F3,stroke:#E5A3B3,stroke-width:2px
style L2 fill:#F2F7FF,stroke:#9DBCEB,stroke-width:2px
style L3 fill:#F2FBF5,stroke:#9CD3AE,stroke-width:2px

%% Decision nodes
classDef decision fill:#F3EEFA,stroke:#B7A7D8,color:#000
class F1,F2,F3,I1,I2,I3,A1,A2,A3 decision

%% Remediation / development actions
classDef remediation fill:#FFF6E5,stroke:#E0C98D,color:#000
class F1R,F2R,F3R,I1R,I2R,I3R,A1R,A2R,A3R remediation