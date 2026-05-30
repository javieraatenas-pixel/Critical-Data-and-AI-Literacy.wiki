## 1. Data vs Information

Data and information are closely related but distinct concepts in academic discourse.

**Data** refers to raw, unprocessed facts, figures, or observations that have not yet been interpreted or given meaning. These may include numbers, measurements, or recorded responses collected through research or observation.

**Information**, by contrast, emerges when data are organised, analysed, and contextualised in a way that renders them meaningful and useful for understanding or decision-making.

```mermaid
flowchart LR
    A[Raw Data] --> B[Processing]
    B --> C[Organisation]
    C --> D[Contextualisation]
    D --> E[Information]
```

---
## 2. Types of Data

Data can be classified into several distinct types, each reflecting different forms of representation and measurement.

At a broad level, data are divided into **qualitative** and **quantitative** forms.

**Qualitative data** capture descriptive, non-numerical information, such as opinions, experiences, or categories.  
**Quantitative data** consist of numerical values that can be measured and analysed statistically.

Within quantitative data, a further distinction is made between **discrete** and **continuous** data:

- **Discrete data** refer to countable values, often expressed as whole numbers (e.g. number of students).
- **Continuous data** represent measurements that can take any value within a given range (e.g. height or temperature).

In addition, **categorical data**—closely related to qualitative data—organise information into defined groups or labels, enabling comparison across distinct categories.

Together, these data types provide a structured framework for collecting, analysing, and interpreting information in academic research.

Data can be qualitative, quantitative, or categorical. Quantitative data can be discrete or continuous.
- Qualitative (descriptive)
- Quantitative (numerical)
  - Discrete (countable)
  - Continuous (measurable)
- Categorical (grouped labels)

```mermaid
flowchart TD
    A[Data] --> B[Qualitative]
    A --> C[Quantitative]
    C --> D[Discrete]
    C --> E[Continuous]
    A --> F[Categorical]
```
---
## 3. From Data to Knowledge

- Data → Information → Knowledge
```mermaid
flowchart LR
    A[Data] --> B[Information]
    B --> C[Knowledge]
    C --> D[Insight / Decision-making]
```
---
## 4. Data Lifecycle

The data lifecycle refers to the series of stages through which data pass, from initial conception to eventual dissemination and preservation. It typically begins with planning, where research objectives are defined and data requirements are established, followed by collection, involving the systematic gathering of data through methods such as surveys, observations, or interviews. Once collected, data undergo processing, where they are cleaned, organised, and prepared for meaningful use, before moving into the analysis stage, where they are interpreted to identify patterns, relationships, or insights relevant to the research questions. Subsequently, data are stored securely to ensure integrity, accessibility, and compliance with ethical and legal standards, and finally shared, where findings are communicated to relevant stakeholders, contributing to knowledge dissemination and potential reuse. This cyclical process highlights that data management is not linear but iterative, with insights from later stages often informing new cycles of inquiry.

Stages:
- Planning
- Collection
- Processing
- Analysis
- Storage
- Sharing
```mermaid
flowchart LR
    A[Planning] --> B[Collection]
    B --> C[Processing]
    C --> D[Analysis]
    D --> E[Storage]
    E --> F[Sharing]
    F --> A[Iteration]
```
---
## 5. Research Design
A research design is a plan, structure and strategy of investigation so conceived as to obtain answers to research questions or problems. According to Selltiz, Deutsch and Cook (1962), “a research design is the arrangement of conditions for collection and analysis of data in a manner that aims to combine relevance to the research purpose with economy in procedure.” Research designs therefore refer to the specific procedures involved in the research process, including data collection, data analysis, and report writing.

- Structured plan for collecting and analysing data

### Types of Research Design
- **Exploratory**: Early-stage investigation
- **Descriptive**: Describes who, what, where, when, how
```mermaid
flowchart TD
    A[Research Question] --> B[Design]
    B --> C[Data Collection]
    C --> D[Analysis]
    D --> E[Reporting]
    E --> A[Iterate]
```
---
## 6. Data Ethics and Governance

- GDPR (EU regulation for data protection)
- UK Data Protection Act (2018)

### Key Ethical Principles
- Privacy
- Consent
- Transparency
- Fairness
---
## 7. Critical Data Literacy

Critical data literacy involves the ability to analyse and question data-related practices and their implications. It requires that people understand not only how data are collected and used, but also that they are able to critically assess power dynamics and potential biases present in data-driven systems. Similarly, artificial intelligence literacy concerns understanding the principles and functioning of AI-based technologies, including the algorithms that power them and the ethical issues they raise. Both forms of literacy are essential for fostering a more informed citizenship capable of navigating an increasingly datafied world (Atenas et al., 2020; Long & Magerko, 2020).

- Ability to question data systems
- Awareness of bias and power structures
```mermaid
flowchart TD
    A[Data Collection] --> B[Bias Identification]
    B --> C[Power Analysis]
    C --> D[Ethical Reflection]
    D --> E[Responsible Use]
```
---
## 8. Data Ethics & Justice

### Concepts
- **Data Ethics**: Responsible data use
- **Data Justice**: Fairness and equity in data systems
- **Data Feminism**: Challenging bias and inequalities
```mermaid
flowchart LR
    A[Data Collection] --> B[Representation]
    B --> C[Equity]
    C --> D[Inclusion]
    D --> E[Justice Outcomes]
```
---
## 9. Data Storytelling

Data storytelling is the ability to effectively communicate insights from a dataset using narratives and visualisations. It can be used to put data insights into context and inspire action from an audience. It has three key components: data, where thorough analysis of accurate and complete datasets serves as the foundation of the story; narrative, a verbal or written storyline used to communicate insights gleaned from data, the surrounding context, and any recommended actions intended to influence the audience; and visualisations, which are visual representations of data and narrative that help communicate the story clearly and memorably.

### Components
- Data
- Narrative
- Visualisation
```mermaid
flowchart TD
    A[Data Analysis] --> B[Narrative Development]
    B --> C[Visualisation]
    C --> D[Audience Engagement]
    D --> E[Action/Insight]
```
---
## 10. Principles of Data Storytelling

Data storytelling requires a firm understanding of how to transform raw numbers into narratives with resonance. At its core, the principles of data storytelling transcend traditional data presentation, aiming to create meaningful stories that captivate and inform. Grounded in effective communication approaches, these principles balance simplicity and accuracy, ensuring that complex information is not only accessible but also engaging and able to resonate with diverse audiences.

- Audience-centred
- Clear structure
- Simplicity and accuracy
- Emotional engagement
---
## 11. Data Journalism against Misleading Visualisations

Data journalism techniques are a spectrum of practices designed to transform raw data into accessible and impactful narratives. From crafting headlines that pique curiosity to incorporating compelling visuals and multimedia elements, data journalism techniques go beyond mere data presentation. Visualisation tools such as charts, graphs, and maps become instruments for clarity, enabling the audience to comprehend complex information effortlessly. Thus, contextualisation is key as it places data within a broader narrative, enhancing its relevance and significance.

- Distorted scales
- Omitted context
- Biased interpretation
```mermaid
flowchart TD
    A[Data] --> B[Poor Design]
    B --> C[Misrepresentation]
    C --> D[Incorrect Conclusions]
```
---
## 12. Data Justice and Ethics in Data Storytelling
Data justice refers to an approach to data practices that seeks to ensure fairness, equity, and inclusion across the entire data lifecycle. It goes beyond data ethics by explicitly addressing issues of power, representation, and structural inequality. Central to data justice is the promotion of visibility, ensuring that diverse groups are accurately represented in data, engagement with technology that fosters responsible and ethical data use, and non-discrimination that challenges biases and unequal power dynamics embedded in data systems.

- Accuracy and transparency
- Privacy protection
- Avoid bias
- Informed consent
```mermaid
flowchart TD
    A[Data] --> B[Verification]
    B --> C[Ethical Review]
    C --> D[Visualisation]
    D --> E[Responsible Communication]
```
---
