> **Note**: Content in this section is adapted from:
> D’Ignazio, C., & Klein, L. F. (2020). *Data feminism*. Cambridge, MA: MIT Press. https://data-feminism.mitpress.mit.edu/
>

## Understanding Data Feminism

Data feminism is an approach to data science that examines how power operates in data collection, analysis, and interpretation. Rooted in feminist theory, it challenges traditional, often biased, data practices by emphasising intersectionality, inclusivity, and social justice. By recognising that data is not neutral, data feminism seeks to uncover and address the systemic inequalities embedded in data-driven decision-making. This approach advocates for ethical data practices that amplify marginalised voices and ensure that data is used for collective good rather than reinforcing existing power imbalances.

A key principle of data feminism is questioning who has control over data and whose stories are being told. Many datasets historically overlook or misrepresent marginalised communities, leading to biased algorithms and discriminatory policies. For example, predictive policing algorithms have been shown to disproportionately target Black and Brown communities due to biased historical crime data. Data feminism calls for participatory approaches where affected communities have a say in how their data is collected and used. This helps shift power dynamics and promotes equity in data science.

Developed most prominently by Catherine D'Ignazio and Lauren F. Klein, data feminism argues that data practices reflect social structures and often reproduce existing systems of power.

Rather than simply asking whether data is accurate, data feminism asks:

* Who is collecting the data?
* Who is represented in the data?
* Who is missing?
* Who benefits from data-driven decisions?
* Whose knowledge counts?

```mermaid
flowchart LR

%% --- POWER ---
subgraph P[Power Awareness]
    A1[Examine Power]
    A2[Challenge Bias]
    A3[Intersectionality]
end

%% --- DATA PRACTICE ---
subgraph D[Data Practice]
    B1[Collect Data]
    B2[Analyse Data]
    B3[Interpret Findings]
end

%% --- ENGAGEMENT ---
subgraph E[Community Engagement]
    C1[Community Engagement]
    C2[Contextual Knowledge]
end

%% --- ETHICS ---
subgraph Et[Ethical Practice]
    D1[Ethical Reflection]
    D2[Transparency]
end

%% --- IMPACT ---
subgraph I[Impact and Action]
    E1[Communicate Results]
    E2[Advocate for Justice]
    E3[Social Change]
end

%% FLOW
P --> D --> E --> Et --> I

%% INTERNAL LINKS
A1 --> A2 --> A3
B1 --> B2 --> B3
C1 --> C2
D1 --> D2
E1 --> E2 --> E3

%% FEEDBACK LOOPS
E3 --> A1
B3 --> D1
C2 --> A3

%% STYLING (pastel, no yellow, black text)
style A1 fill:#FFE4E1,color:#000
style A2 fill:#FFE4E1,color:#000
style A3 fill:#FFE4E1,color:#000

style B1 fill:#E6F2FF,color:#000
style B2 fill:#E6F2FF,color:#000
style B3 fill:#E6F2FF,color:#000

style C1 fill:#E6FFE6,color:#000
style C2 fill:#E6FFE6,color:#000

style D1 fill:#F0F0F5,color:#000
style D2 fill:#F0F0F5,color:#000

style E1 fill:#F3E6FF,color:#000
style E2 fill:#F3E6FF,color:#000
style E3 fill:#F3E6FF,color:#000
```

## The Seven Principles of Data Feminism

Data feminism offers a way of thinking about data that is deeply grounded in questions of **power, justice, and lived experience**. Rather than treating data as neutral or purely technical, it invites us to engage critically with how data is produced, interpreted, and used in the world.

At its foundation is the principle to **examine power**. This means recognising that data systems are never created in isolation—they emerge from social, political, and economic structures. These structures shape what data is collected, whose voices are represented, and whose realities are ignored. By examining power, we begin to see how inequality is embedded in datasets, classifications, and algorithms.

From this awareness comes the commitment to **challenge power**. Data feminism does not stop at critique; it calls for action. This principle encourages us to question dominant systems and practices, and to actively work toward more just and equitable forms of data use. Challenging power involves redesigning data practices so they do not reinforce existing inequalities but instead contribute to social transformation.

A key shift introduced by data feminism is the emphasis on **elevating emotion and embodiment**. Traditional data science often privileges detached, “objective” knowledge, while dismissing feelings and lived experiences. Data feminism challenges this divide by recognising that knowledge is also produced through people’s bodies, emotions, and everyday experiences. These forms of knowing are essential for understanding complex social realities and should be considered valid and valuable.

Closely connected is the principle to **rethink binaries and hierarchies**. Many data systems rely on rigid categories—such as gender binaries or hierarchical classifications—that simplify reality but often erase diversity and reinforce oppression. Data feminism asks us to question these structures and to develop more nuanced, inclusive ways of representing identities and experiences.

This leads to the principle of **embracing pluralism**. Data feminism recognises that no single perspective can fully capture reality. Instead, it promotes the integration of multiple ways of knowing, particularly prioritising perspectives that have historically been marginalised. Local, Indigenous, and experiential knowledge are not supplementary—they are essential to building richer, more accurate understandings of the world.

At the same time, data feminism reminds us to **consider context**. Data does not exist independently of the conditions in which it is produced. It is shaped by historical inequalities, cultural assumptions, and institutional practices. Ignoring this context can lead to flawed analysis and harmful conclusions. By situating data within its broader social and political environment, we can conduct more meaningful and ethical work.

Finally, data feminism insists that we **make labour visible**. Behind every dataset, algorithm, or visualisation lies the work of many people—often including those whose contributions are overlooked or undervalued. This principle calls for recognising and valuing this labour, from data collection and cleaning to analysis and interpretation. Making labour visible is essential for ensuring fairness, transparency, and accountability in data practices.

### Data Feminism Principles

Seven principles ([D’Ignazio & Klein, 2020](https://mitpressonpubpub.mitpress.mit.edu/data-feminism)) for addressing power dynamics:

- **Examine power** – Understand who controls discourse, issues, and decisions.  
- **Challenge power** – Develop personal and collective agency to improve social problems.  
- **Elevate emotion and embodiment** – Consider lived experiences and emotions beyond raw data.  
- **Rethink binaries and hierarchies** – Avoid clustering that perpetuates oppression.  
- **Embrace pluralism** – Use diverse perspectives, prioritising underrepresented voices.  
- **Consider context** – Recognise that data are socially situated and biased.  
- **Make labour visible** – Understand the work, politics, and ethics behind data projects.


Examples include:

* Community-led data collection projects.
* Gender-inclusive health datasets.
* Participatory research methodologies.
* Fairness and bias auditing of AI systems.
* Open data initiatives focused on social justice.

These approaches seek to redistribute power in the production and use of data by involving communities directly affected by data-driven decisions.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
    'primaryColor': '#FDE2E4',
    'secondaryColor': '#E2F0CB',
    'tertiaryColor': '#CDE7F0',
    'background': '#FFFDF8',
    'primaryTextColor': '#000000',
    'secondaryTextColor': '#000000',
    'tertiaryTextColor': '#000000',
    'lineColor': '#888888'
}}}%%
mindmap
  root((Data Feminism))

    Power
      Examine Power
      Challenge Power

    Knowledge
      Elevate Emotion
      Embrace Pluralism

    Structures
      Rethink Binaries
      Consider Context

    Justice
      Make Labour Visible
```

### Data Feminism and Artificial Intelligence

Data feminism provides important tools for analysing AI systems and algorithmic decision-making. Because AI models learn from historical data, they can reproduce existing social inequalities if those inequalities are embedded within training datasets.

Examples include:

* Recruitment systems that disadvantage women or minority groups.
* Facial recognition systems that perform less accurately for certain populations.
* Healthcare algorithms that overlook the needs of underrepresented groups.

A data feminist approach encourages the development of AI systems that prioritise fairness, transparency, accountability, and inclusion throughout the design process.

## Why Data Feminism Matters

As data increasingly shapes decisions in education, healthcare, employment, finance, and public policy, it becomes essential to examine who benefits from these systems and who may be disadvantaged by them.

Data feminism offers a framework for:

* Identifying hidden biases in data systems.
* Challenging unequal power relations.
* Amplifying marginalised voices.
* Designing more inclusive technologies.
* Promoting social justice through data practices.

Rather than viewing data as neutral evidence, data feminism encourages critical reflection on how data is produced, interpreted, and applied in society.

## Reflective Questions

1. Whose experiences are missing from this dataset?
2. What assumptions shaped the data collection process?
3. How do race, gender, class, and other identities interact within the data?
4. Does the system challenge or reinforce existing power structures?
5. Who benefits from the knowledge generated by this data?
6. How might alternative perspectives change the interpretation of the data?

## Further Reading

### Core Reading

* D'Ignazio, C., & Klein, L. F. (2020). *Data Feminism*. Cambridge, MA: MIT Press.

* Crenshaw, K. (1989). *Demarginalizing the Intersection of Race and Sex: A Black Feminist Critique of Antidiscrimination Doctrine, Feminist Theory and Antiracist Politics*.

* Noble, S. U. (2018). *Algorithms of Oppression: How Search Engines Reinforce Racism*. New York: NYU Press.
