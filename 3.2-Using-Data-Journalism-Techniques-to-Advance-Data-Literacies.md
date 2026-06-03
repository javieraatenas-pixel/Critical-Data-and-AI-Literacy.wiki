
This guide adapts and expands introductory material on data journalism into a practical resource for educators, learners, and practitioners seeking to develop **data literacies** through hands-on, inquiry-driven approaches.

> **Adaptation note:** This guide is adapted from ILDA – “¿Qué es el Periodismo de Datos?” and enriched with concepts from the *Data Journalism Handbook*. https://datajournalism.com/read/handbook/two/working-with-data/experiencing-data/data-methods-in-journalism
>


## What is Data Journalism?

Data journalism is a form of journalism that:

- Collects, cleans, and analyses **data**
- Uses **digital tools and technologies**
- Translates data into **stories, visualisations, and insights**

At its core, it transforms raw data into meaningful narratives that are accessible to wider audiences.

### Key Principle

> Data journalists act as a **bridge between data and the public**.


## Why Use Data Journalism for Data Literacies?

| Skill | Description |
|------|------------|
| Critical thinking | Asking questions of data and interpreting meaning |
| Data handling | Cleaning, structuring, and analysing datasets |
| Communication | Presenting findings clearly through stories |
| Visual literacy | Understanding charts, maps, and graphics |

---

## DJ Workflow

```mermaid
flowchart TD
    A["Define Question<br/>Frame the problem"] --> B["Collect Data<br/>Gather relevant datasets"]
    B --> C["Clean Data<br/>Prepare and structure data"]
    C --> D["Analyse Data<br/>Explore patterns and trends"]
    D --> E["Interpret Findings<br/>Develop insights"]
    E --> F["Visualise<br/>Represent data visually"]
    F --> G["Tell Story<br/>Communicate findings"]

    %% Soft gradient-inspired pastel styling
    classDef step1 fill:#F3E5F5,stroke:#CE93D8,color:#000;
    classDef step2 fill:#E1F5FE,stroke:#81D4FA,color:#000;
    classDef step3 fill:#E8F5E9,stroke:#A5D6A7,color:#000;
    classDef step4 fill:#FFF3E0,stroke:#FFCC80,color:#000;
    classDef step5 fill:#FCE4EC,stroke:#F48FB1,color:#000;

    class A step1;
    class B,C step2;
    class D,E step3;
    class F step4;
    class G step5;
```

## 4. Step-by-Step Practical Workflow

### Define a Question

- What issue are you investigating?
- What do you want to understand or explain?

**Example:**

- How has air pollution changed over time in my city?


### Collect Data

Good data should be:

- Relevant to social or economic topics
- From reliable sources
- Reusable (open licences)

**Sources include:**

- Open data portals
- Government datasets
- Research repositories


### Clean and Prepare Data

**Checklist:**

- Are dates consistent?
- Are there missing values?
- Are columns structured correctly?

| Issue | Action |
|------|--------|
| Missing values | Fill, remove, or explain |
| Inconsistent formats | Standardise |
| Duplicate entries | Remove |


### Analyse Data

**Common techniques:**

- Sorting (rankings)
- Filtering (focus on subsets)
- Aggregation (pivot tables)


### Enrich Data

**Enhancement strategies:**

- Add geographic coordinates
- Combine datasets
- Create indicators (rates, averages)


### Visualise Data

| Goal | Recommended Visual |
|------|------------------|
| Compare values | Bar chart |
| Show proportions | Pie chart |
| Show trends | Line graph |
| Show spatial data | Map |


### Tell the Story

A good data story should:

- Be accurate and transparent
- Cite sources and methods
- Be tailored to the audience
- Use engaging narratives

```mermaid
flowchart LR
    A["Define Question<br/>What do you want to investigate?"] --> B["Collect Data<br/>Find relevant, reliable, reusable data"]
    B --> C["Clean & Prepare Data<br/>Fix formats, missing values, structure"]
    C --> D["Analyse Data<br/>Sort, filter, aggregate"]
    D --> E["Enrich Data<br/>Combine datasets, add context"]
    E --> F["Visualise Data<br/>Charts, maps, graphs"]
    F --> G["Tell the Story<br/>Communicate insights clearly"]

    %% Soft pastel progression (left to right gradient feel)
    classDef step1 fill:#F3E5F5,stroke:#CE93D8,color:#000;
    classDef step2 fill:#E1F5FE,stroke:#81D4FA,color:#000;
    classDef step3 fill:#E8F5E9,stroke:#A5D6A7,color:#000;
    classDef step4 fill:#FFF3E0,stroke:#FFCC80,color:#000;
    classDef step5 fill:#FCE4EC,stroke:#F48FB1,color:#000;

    class A step1;
    class B step2;
    class C step2;
    class D step3;
    class E step3;
    class F step4;
    class G step5;
```

### Tell the Story and Apply Learning

Telling the story is the culminating stage of the data journalism workflow. At this point, the goal is not simply to present results, but to **translate data-driven insights into meaningful narratives** that audiences can understand, question, and act upon.

A strong data story connects evidence with context. It explains not only *what the data shows*, but also *why it matters* and *who it affects*. In educational settings, this stage is particularly powerful, as it supports learners in moving from analysis to communication and reflection.

A good data story should:

- Be **accurate and transparent**
- Clearly **cite sources and methods**
- Be **tailored to the intended audience**
- Use **engaging and accessible narratives**

Beyond communication, storytelling opens up opportunities for **applied learning**, where learners actively use data to explore real-world issues.


#### Applied Learning Activities

These activities help bridge data analysis and real-world application, reinforcing both technical and critical data literacy skills.

**Activity 1: Comparing Regions**

Learners investigate how a particular issue varies across different locations.

- Select a social issue (e.g., unemployment, pollution, healthcare access)
- Compare across geographical regions
- Standardise the data (e.g., per capita or percentage measures)
- Interpret differences and consider underlying causes


**Activity 2: Tracking Change Over Time**

Learners explore how a phenomenon evolves, developing temporal understanding of data.

- Analyse trends over time (e.g., vaccination rates, employment levels)
- Identify patterns, spikes, or declines
- Detect anomalies or unexpected changes
- Reflect on possible explanations (policy, events, external factors)


**Activity 3: Mapping Local Issues**

Learners connect data to place-based contexts, making learning more relevant and participatory.

- Map environmental, social, or infrastructure challenges
- Use geographic data to visualise distribution
- Engage with community knowledge or citizen-generated data
- Reflect on local impact and potential interventions

```mermaid
flowchart LR
    Q([Ask Question]) --> D[/Data Collection/]
    D --> P[Preparation]
    P --> A["(Analysis)"]
    A --> C{Critical Interpretation}
    C --> V["[Visualisation]"]
    V --> S[/Storytelling/]
    S --> R([Reflection & Literacy Development])

    %% Pastel styling with black text
    classDef q fill:#F3E5F5,stroke:#CE93D8,color:#000;
    classDef d fill:#E1F5FE,stroke:#81D4FA,color:#000;
    classDef p fill:#E8F5E9,stroke:#A5D6A7,color:#000;
    classDef a fill:#FFF3E0,stroke:#FFCC80,color:#000;
    classDef c fill:#FCE4EC,stroke:#F48FB1,color:#000;

    class Q,R q;
    class D,S d;
    class P p;
    class A a;
    class C,V c;
```

