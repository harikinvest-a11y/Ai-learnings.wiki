### Summary of Week Two BISA Session on Agentic AI and AWS

---

#### Session Overview
Week two of the **Become a Solutions Architect (BISA)** program focused on **Agentic AI on AWS**, continuing a six-week live-streamed bootcamp series that began on February 21. The session included:

- A **technical track** on building with agentic AI.
- A **behavioral track** discussing the evolving solutions architect (SA) mindset in the AI era.
- A **hands-on workshop** preview on building a weather AI agent using AWS Bedrock and related services.

The session was hosted by AWS volunteers including Prasad, Anil, Parna, and others, with special participation from Jeff Escott and Raj Menon for the behavioral track. The program supports over 2,600 workshop registrants and emphasizes a blend of technical skills, behavioral insights, and practical workshops.

---

### Key Highlights and Insights

#### 1. **Technical Track: Building Agentic AI Solutions**

- **Context:** A role-play scenario where a SaaS platform serving insurance companies aims to automate claims processing using agentic AI.
- **Challenges discussed:**
  - Current claims processing is manual, time-consuming (days to weeks), error-prone, and involves analyzing bulky documents, images, handwritten forms, and multiple third-party APIs.
  - High accuracy and auditability are critical due to compliance, regulatory oversight, and legal risks.
  - Desired latency for automated decisions: ideally under 5 seconds for low-risk claims; complex claims can tolerate longer processing.
  - Data residency, privacy, and encryption requirements are paramount.

- **AWS Bedrock and Model Selection:**
  - Bedrock offers access to multiple foundation models (e.g., Anthropic Claude, Amazon’s Noa) via a unified API.
  - Model selection depends on **four key dimensions**:
    - **Capability:** Ability to perform complex reasoning and understanding.
    - **Latency:** Time to respond (under 5 seconds preferred).
    - **Cost:** Balanced to optimize spending without sacrificing SLA.
    - **Features:** Including vision capabilities and tooling (e.g., ability to make API calls).
  - A **multimodel strategy** is recommended, where different models handle various workflow stages (e.g., document extraction, image analysis, policy reasoning), reducing cost by up to 60-70% compared to using a single high-end model.
  - **Tooling capability** is critical for making API calls within the agent workflow.

- **Implementation and Resilience:**
  - Developers should experiment in sandbox environments.
  - **Inference profiles** in Bedrock:
    - **Cross-region routing** allows failover between regions for resilience.
    - **Application inference profiles** support regional data residency and cost tracking per customer.
  - Bedrock **does not use customer data** for model training or fine-tuning, ensuring data privacy.
  - Monitoring via CloudWatch and CloudTrail is available for auditing API calls.
  - Intelligent routing within a model family can automatically route prompts to the most appropriate model based on complexity and cost.

---

#### 2. **Behavioral Track: AI as an Augmentation Tool for Solutions Architects**

- **Speakers:** Jeff Escott (Principal SA) and Raj Menon (Customer Solutions).
- **Core message:** AI is a powerful augmentation tool, not a replacement for human architects.
- **Key points:**
  - AI can accelerate research, generate initial architecture drafts, compare services, write code, and document designs.
  - However, AI lacks contextual judgment regarding customer-specific constraints such as compliance, budget, political realities, and organizational dynamics.
  - Human architects provide **judgment under uncertainty**, stakeholder management, trade-off analysis, and strategic foresight.
  - The role of the SA is shifting from knowledge memorization to synthesis, creativity, empathy, and judgment.
  - AI handles the **"what"** (technical possibilities and research), while architects handle the **"why"** and **"how"** tailored to real-world constraints.
  - Recommended workflow for engagement:
    - **Loop 1: Discovery and Framing** – AI assists with research and preparation.
    - **Loop 2: Architecture Design** – AI generates drafts and comparisons; the architect validates and adapts.
    - **Loop 3: Delivery and Communication** – AI drafts presentations and documents; the architect refines messaging and manages stakeholders.
  - Important principles:
    - Provide AI with detailed briefings to improve output.
    - Maintain a library of effective prompts.
    - Always validate AI-generated outputs to prevent errors and hallucinations.

---

#### 3. **Hands-On Workshop: Building a Weather AI Agent**

- **Workshop goal:** Build a simple agentic AI weather application using Python, AWS Bedrock, and the National Weather Service API.
- **Workshop format:**
  - Participants receive code and instructions; coding is minimal, focusing on understanding the workflow.
  - The agent performs **planning**, **reasoning**, and **action**:
    - Converts natural language inputs (e.g., “weather near Niagara Falls”) into geographic coordinates using LLM reasoning.
    - Generates API URLs for weather data.
    - Executes API calls (via curl commands) to retrieve forecast data.
    - Processes raw JSON responses into human-readable summaries using the LLM.
  - The workshop environment includes a VS Code-like IDE and a Streamlit web app for interaction.
  - Location limitation: The National Weather Service API covers only US locations.
  - Error handling ensures the application degrades gracefully for unsupported locations.
- **Logistics:**
  - Workshop access codes emailed based on registration slots.
  - Videos and FAQs provided for self-paced learning.
  - Participants encouraged to explore the code and experiment with inputs for deeper understanding.
  - Minimal cost expected for running the workshop; users advised to monitor resource usage.

---

### Timeline Table of Key Events in Session

| Time Range      | Activity                                         | Details                                                                                     |
|-----------------|-------------------------------------------------|---------------------------------------------------------------------------------------------|
| 00:00 – 00:03   | Icebreaker and introductions                     | Volunteers introduced; participants shared weather updates                                |
| 00:03 – 00:07   | BISA program overview and workshop logistics     | Program structure, workshop registration, badges, and certification details                |
| 00:07 – 00:10   | Welcome video from AWS VP Swami                   | Motivational message about AI transformation and accessibility                              |
| 00:10 – 00:49   | Technical track: Role-play Q&A on AI agent design| Discussion on insurance claims automation use case, model selection, Bedrock features       |
| 00:49 – 01:02   | Behavioral track: AI augmentation for SAs        | Role-play on AI’s role in architecture, how AI accelerates design, judgment importance      |
| 01:02 – 01:34   | Workshop introduction and environment walkthrough | Workshop setup, Python environment, agentic AI weather application explained                |
| 01:34 – 01:59   | Workshop Q&A and closing                          | Access code emails, FAQs, cost considerations, and community support details                |

---

### Definitions and Concepts Table

| Term                  | Definition                                                                                                  |
|-----------------------|-------------------------------------------------------------------------------------------------------------|
| **Agentic AI**         | AI systems that not only generate responses but plan, reason, and take actions autonomously using tools/APIs.|
| **AWS Bedrock**        | Managed AWS service providing unified API access to multiple foundation models from different providers.     |
| **Inference Profile**  | Configuration in Bedrock to control request routing for resilience and compliance (cross-region or application).|
| **Capability**         | Model's ability to perform complex reasoning and tasks suited for specific use cases.                         |
| **Latency**            | Time taken by a model or system to respond to a request.                                                     |
| **Tooling Capability** | Model’s ability to interact with external APIs or tools during agent execution.                               |
| **Multimodel Strategy**| Using different models for distinct workflow stages to optimize cost, latency, and accuracy.                  |
| **Prompt Routing**     | Intelligent routing of prompts to the appropriate model within a family based on task complexity.             |

---

### Key Takeaways

- **Successful AI agent design requires deep understanding of business workflows, data types, compliance needs, and operational constraints.**
- **Managed services like AWS Bedrock simplify access to multiple models but require strategic selection based on capability, latency, cost, and features.**
- **Multimodel pipelines optimize performance and cost by matching task complexity to model strengths.**
- **Architects remain vital by providing judgment, stakeholder management, and adapting AI-generated outputs to real-world constraints.**
- **AI tools accelerate research, design, and documentation, freeing architects to focus on high-value, strategic activities.**
- **The hands-on workshop demonstrates agentic AI principles in a practical, accessible manner through a weather agent example.**

---

### Additional Notes

- The program encourages continuous learning with quizzes and badges available through March 31.
- Discord channels are provided for participant support and question resolution.
- The session emphasized the importance of **human-in-the-loop validation** to ensure AI outputs align with organizational needs and constraints.
- Future sessions will cover AI tools, prompt engineering, validation techniques, and advanced architecture patterns.

---

This summary encapsulates the detailed content delivered in the BISA week two live session on Agentic AI and AWS, grounded fully in the transcript provided.
