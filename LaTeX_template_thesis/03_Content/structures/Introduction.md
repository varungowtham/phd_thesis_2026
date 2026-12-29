The hook and broad context (The why care?)
\begin{itemize}
    \item Telecommunication system is evolving into 6G due to demand and growth.
    \item The multi-dimensional growth related to the improvement in technology. Present the pre-6G architecture with references in which dimensions they are growing.
    \item This is leading to an increased complexity. Although the complexity is being addressed by multiple management technologies, it has created pockets of management systems. VNF, cloud, SDN precisely following the PBMC. While policies have dominated the management systems, this is not enough.
    \item Because using policies at this scale increases the associated costs. Design to production and the needed design constraints that need to be taken care to solve it. Thus moving the network to an optimal working point requires a larger set of network functions that needs to come in coordination through the APIs. The change from plan, leading to policies to finally implementation takes more effort.
    \item To this end, simplification of the user interface has been the main aim of the management layer.
    \item 
\end{itemize}

What's missing? Narrow your focus from a broader topic to a specific issue at hand.
\begin{itemize}
    \item The goal is towards minimizing or abstracting the control surface exposed to a user.
    \item With the increasing complexity of PBMC, learning is more important to make the system compatible to present system conditions.
    \item The specific focus of this thesis focuses on answering whether a learned approach can help in improving the system, and that it can manage the bigger complexity.
    \item What is missing right now in the literature to solve the issue?
\end{itemize}

1. The Hook & Broad Context (The "Why Care?")Start by introducing the general topic and why it matters to the world or the field.Goal: Establish the real-world or theoretical relevance.What to include: Current trends, historical context, or a compelling statistic that sets the stage.
    - Real world theoretical relevance?
        - Intro: 6G as an evolving standard
        - Body: 
            - The technology spectrum is ever increasing bringing more complexity.
            - To address this the management aspects have also evolved over time. Point to the evolution structure of different domains, namely cloud, transport, core-network and RAN.
            - Provide literature that states the evolution of management interfaces. Also probably provide a layered picture that shows the same.
            - Traditional approach has relied on PBMC. Match the domains with the associated PBMC approaches.
            - Clear out that that there is a plan, prepare and deploy. Overall this has been made for abstraction (simlify the interface), disaggregation (distribution of a complex system into manageable chunks) and finally to use the combination to move the system to an optimal point is the end goal.
        - Conclusion: 
            - Provide the general picture of what's to come now, because of this complexity increase.
            - Preference towards AI/ML has increased in its purview because of the flexibility.
            - This increased complexity with compelling need to abstract the management interface creates a unique opportunity to use AI/ML mechanisms.
            - However, contrary to applying such mechanisms albeit holistically requires architectural approaches that combine the AI/ML systems. Because traditionally the systems were developed for computer vision and most recently the advances in LLM (also synonymously known as AI) uses natural language processing, applied to Generation of text/image artifacts associated to language processing.
2. The Problem Statement (The "What's Missing?")Narrow your focus from the broad topic to the specific issue at hand. This is where you identify the knowledge gap.Goal: Prove that there is an unresolved problem, a contradiction in existing literature, or an unexplored area.What to include: "While previous research has looked at X, few studies have addressed Y..."
    What's missing? Narrow your focus?
    - Intro:
        - While it's clear that trend is towards using AI/ML architectures that have traditional use cases to computer vision and natural language processing.
        - Tech players in the area have used tailored approaches to solve their business logic such as Google using GNNs and Tesla using computer vision for autonomous driving.
        - In general, the telecom has used either two models. Exclusive models or inclusive models.
    - Body
        - Why does telecom need to rely on both exclusive and inclusive models?
        - And what are the short comings of using inclusive models? Lack of clear cut architecture and the challenges in the architecture. The architecture should deal with a broader context and diverse data streams?
        - This brings about two central questions to be answered?
            - How to enable a distributed intelligence architecture that can leverage the power of the architectures on demand?
    - Conclusion
        - A holistic system is required especially when applied to telecommunicaiton networks that takes various requirements into consideration:
            - latency
            - reliability
            - accuracy
            - resource requirements
        - All while keeping the system scalable.
3. Significance and Rationale (The "So What?")Explain why filling this specific gap matters. What are the consequences of not solving this problem?Goal: Justify the existence of your dissertation.What to include: The theoretical contributions (how it advances science/humanities) and practical contributions (how it helps practitioners, policymakers, or society).
    - Introduction
        - Learning is bound to become the core of the management system.
            - because of the explosion in the complexity
            - secondly to enable the system to align to the optimal working state
            - Adapting the methods required to reduce OpEx and CapEx
                - while guaranteeing the agreed SLA.
    - Body
        - What if learning is not sufficiently applied? This question can be answered in two steps?
            - what if learning isn't used at all?
                - missed opportunity
                - increase in CapEx and OpEx as mentioned earlier
                - Creates an explosion of policies and a complex web of logic that increases explonentially as more technologies are integrated
            - what if learning isn't used optimally?
                - As explained earlier, model architectures bring about various advantages.
                - Applying a single strategy across the entire spectrum of the stack isn't optimal and brings back the disadvantage of increased costs.Eg. Near-RT RIC requiring faster execution while the Non-RT RIC requiring a context rich execution of the query. 
    - Conclusion
        - The contribution of this thesis is to look into the following aspects:
            - A uniform data representation and associated mechanisms, that lifts raw physical data into human and machine readable formats.
            - Once the representation is available, it can be used uniformly across a spectrum of model architectures.
            - The preferred approach is to move the information into knowledge graph, use dedicated spectrum of GNN architectures and KG enabled transformer architectures to prepare both inclusive and exclusive models together.

4. Research Aims, Questions, or HypothesesThis is the absolute core of your introduction. State exactly what your study sets out to achieve.Goal: Provide a clear, laser-focused objective.What to include: Your overarching research aim, followed by 3–4 specific research questions ($R_Q$) or testable hypotheses ($H_0$ / $H_1$).
    - Introduction: The thesis at the core answers a systematic approach towards introduction of AI into telecommunications network.
    - Body: Addresses three main research questions (check the answer from Gemini):
        - Data integration and representation
        - Architectural synergy (the ML engine)
        - Network orchestration and intelligence
        - Validation and feasibility
    - Conclusion:
        - Addressing the above questions led to a mix of technologies from graph reprsentation, to using a mix of ML engine architectures, leading to a possible implementation of IBN system that employs distributed intelligence for orchestration and management of telecom networks.

5. Scope and Delimitations (The Boundaries)Define the boundaries of your research so you don't get critiqued for things you never intended to do.Goal: Manage expectations.What to include: What you are including versus what you are purposefully leaving out (e.g., specific geographic locations, time periods, sample sizes, or theoretical frameworks).

6. Outline of the Dissertation (The Roadmap)Conclude the introduction with a brief, chapter-by-chapter preview of the rest of the dissertation.Goal: Give the reader a guide for what’s ahead.What to include: A short paragraph for each upcoming chapter (e.g., "Chapter 2 reviews the relevant literature, Chapter 3 details the methodology...").
    - Introduction:
        - The thesis introduced a pipeline showcasing the introduction AI as an IBN system, incorporating a dedicated strategy for a diverse environment of a telecommunication networks.
    - Body:
        - Showed that one single model is not sufficient or capable to handle a corpus of data that the network produces.
        - Tailored approach should be instrumented for the process of ingesting a raw data into the ecosystem of the AI, then dedicated models have to be exercised based on the use case.
        - It can be seen that there can be an explosion of models which needs to be avoided by encapsulating the model required behavior into the models.
        - It showcases the power of graph related architectures that are very well suited to telecommunication networks compared to the agentic architectures involving LLMs.
    - Conclusion:
        - Further work to be carried out in this regard to explore KG approach to larger ecosystems.
        - Incorporation of a correct strategy in the inclusion into 6G is needed.


# Links
- SotA on models: https://share.gemini.google/Heqvx45S0Yq1
Lineage,Milestone,Primary Citation,Preprint vs. Venue Year
CNNs & Vision,LeNet-5,LeCun et al. (Proc. IEEE),1989 (early CNN) / 1998
,AlexNet,"Krizhevsky, Sutskever, & Hinton (NeurIPS)",2012
,VGG & GoogLeNet,Simonyan & Zisserman (ICLR); Szegedy et al. (CVPR),2014 (arXiv) / 2015
,ResNet,He et al. (CVPR),2015 (arXiv) / 2016
,Vision Transformer (ViT),Dosovitskiy et al. (ICLR),2020 (arXiv) / 2021
Sequence & LLMs,LSTM,Hochreiter & Schmidhuber (Neural Computation),1997
,Transformer,Vaswani et al. (NeurIPS),2017
,BERT & GPT-1,Devlin et al. (NAACL); Radford et al. (OpenAI Tech Report),2018 (arXiv/TR) / 2019 (BERT)
,GPT-2 & T5,Radford et al. (OpenAI); Raffel et al. (JMLR),2019 (arXiv/TR) / 2020 (T5)
,GPT-3 & GPT-4,Brown et al. (NeurIPS); OpenAI (arXiv:2303.08774),2020 / 2023
Graph & KG,DeepWalk / node2vec,Perozzi et al. (KDD); Grover & Leskovec (KDD),2014 / 2016
,GCN,Kipf & Welling (ICLR),2016 (arXiv) / 2017
,GAT,Veličković et al. (ICLR),2017 (arXiv) / 2018
,Graph Transformers,"Ying et al. (Graphormer, NeurIPS); Rampášek et al. (GraphGPS, NeurIPS)",2021 / 2022

# Research questions

These research questions form a very solid progression. You have successfully structured them to move from **Data/Representation** (RQ-1) to **AI Architecture** (RQ-2), then to **System Operations** (RQ-3), and finally to **Business/Operational Impact** (RQ-4). 

However, they currently read a bit too broadly. In a PhD thesis, your RQs should ideally hint at the specific novelties you are introducing (like graphs, semantics, or intent) rather than asking general industry questions. 

Here is a breakdown of what works well, what needs tightening, and suggested revisions to make them punchier and more specific to your work.

### RQ-1: Representation & ML Readiness
* **Original:** What are the considerations towards having an apt and concise representation of network to capture the complex system state simultaneously enabling efficient training and inference of models?
* **Critique:** Good foundational question, but "considerations towards having an apt and concise representation" is slightly passive and vague. You want to hint at the *semantic/graph* nature of your solution.
* **Suggested Polish:** *How can the complex, heterogeneous state of a telecommunication network be formally represented to bridge multi-domain physical topologies with efficient machine learning training and inference?*

### RQ-2: AI Architecture & Control Loops
* **Original:** What are the most suitable model architectures and their arrangement to enable horizontal (domains) and vertical (abstraction levels) concerns satisfying closed control loops with minimum human supervision?
* **Critique:** This is a fantastic question. The distinction between horizontal (RAN/Core/Transport) and vertical (high-level intent to low-level config) is a great way to frame your GNN + Transformer approach. The word "arrangement" could just be sharpened.
* **Suggested Polish:** *Which hybrid neural architectures best capture both horizontal domain heterogeneity and vertical abstraction levels to enable autonomous, closed control loops with minimal human supervision?*

### RQ-3: Autonomy Mechanisms
* **Original:** What are the necessary mechanisms required to achieve network autonomy?
* **Critique:** This is too broad. "Mechanisms for network autonomy" could mean anything from physical hardware to policy algorithms. You should tie this directly to the claims you made in your introduction about fulfilling strict **data lifecycles, latency requirements, and intent translation**.
* **Suggested Polish:** *What system mechanisms and data lifecycles are required to autonomously translate high-level intent into executable policies while satisfying the strict latency constraints of telecommunication networks?*

### RQ-4: Operator Impact & Ecosystems
* **Original:** Which advancements when incorporated into Network Management (NM) can specifically benefit campus network operators and yet manage an open, heterogeneous and diverse telecommunication network ecosystem [0]?
* **Critique:** Introducing "campus network operators" here is a great practical anchor, especially since it aligns with your goal of providing a cost-effective, end-to-end managed alternative to expensive vendor lock-in. The phrasing "Which advancements when incorporated" is a bit clunky.
* **Suggested Polish:** *How can semantic intermediate representations and cognitive AI be operationalized to provide campus network operators with sovereign, cost-effective management over open and heterogeneous telecommunication ecosystems?*

By tightening the phrasing, the RQs now explicitly mirror the core technical claims (semantic graphs, hybrid AI, latency/lifecycles, and operator sovereignty) that you established in your introduction.

Here is the structural mapping that binds your refined Research Questions directly to the flow of your thesis chapters. This ensures your evaluators can clearly see how each chapter systematically answers a specific question.

### Mapping Research Questions to Thesis Chapters

*   **RQ-1: Representation & ML Readiness** 
    *How can the complex, heterogeneous state of a telecommunication network be formally represented to bridge multi-domain physical topologies with efficient machine learning training and inference?*
    *   **Addressed in:** **Chapter 3 (Unified Semantic Modeling for Heterogeneous Networks)**
    *   **Alignment:** This chapter directly answers RQ-1 by detailing the creation of the RDF Knowledge Graph. It explains how raw, disparate telemetry from the RAN, Core, and Transport networks is ingested and transformed into a unified, machine-readable intermediate data structure (the semantic representation) that is optimized for downstream ML tasks.

*   **RQ-2: AI Architecture & Control Loops** 
    *Which hybrid neural architectures best capture both horizontal domain heterogeneity and vertical abstraction levels to enable autonomous, closed control loops with minimal human supervision?*
    *   **Addressed in:** **Chapter 4 (Hybrid GNN-Transformer Reasoning Engine for Intent Management)**
    *   **Alignment:** This chapter explicitly tackles RQ-2. It demonstrates how Graph Neural Networks (GNNs) solve the horizontal domain challenge by learning topological dependencies from the RDF graphs, while Transformers address the vertical challenge by parsing high-level intent semantics into executable configurations. 

*   **RQ-3: Autonomy Mechanisms** 
    *What system mechanisms and data lifecycles are required to autonomously translate high-level intent into executable policies while satisfying the strict latency constraints of telecommunication networks?*
    *   **Addressed in:** **Chapter 5 (System Architecture, Data Lifecycles, and Closed-Loop Orchestration)**
    *   **Alignment:** RQ-3 shifts from the models to the *system engineering*. Chapter 5 answers this by mapping out the actual software architecture, telemetry ingestion pipelines, and execution mechanisms necessary to deploy the models from Chapter 4 within the strict sub-second latency and data lifecycle constraints of a production telecom environment.

*   **RQ-4: Operator Impact & Ecosystems** 
    *How can semantic intermediate representations and cognitive AI be operationalized to provide campus network operators with sovereign, cost-effective management over open and heterogeneous telecommunication ecosystems?*
    *   **Addressed in:** **Chapter 6 (Experimental Evaluation and Comparative Analysis)**
    *   **Alignment:** This chapter provides the empirical proof for RQ-4 (and validates the first three RQs). It answers the "operator impact" question by evaluating the end-to-end system in a campus/heterogeneous network context. It compares the cost, latency, and operational sovereignty of your open, IBN-driven approach against traditional, proprietary vendor solutions.

### The Overarching Flow
Your thesis now follows a perfectly linear academic narrative:
1. **The Data (Chapter 3 / RQ-1):** How do we structure the network data?
2. **The Brain (Chapter 4 / RQ-2):** How do we reason over that data?
3. **The Body (Chapter 5 / RQ-3):** How do we execute those decisions fast enough?
4. **The Impact (Chapter 6 / RQ-4):** Does this actually help the operator save money and gain control?