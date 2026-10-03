# AI & GenAI Projects @ Bank of America

## 1. Audit Document Analyzer Agent

**Technologies:** GPT-5.x, RAG, Elastic Vector DB, Intelligent Chunking, Embedding Storage, RAG Pipeline, Splunk Observability, Orchestra LLM Platform, Red Hat OpenShift Container

### Use Case

Audit operations relied on a **large and continuously growing repository of 5M+ audit attachments**, making it increasingly difficult for auditors to efficiently locate relevant evidence, extract knowledge from unstructured documents, and connect information across the document repository.

Traditional keyword-based search and manual document review created challenges in **scalable knowledge discovery, contextual retrieval, and timely access to audit information**.

### Actions

* Architected an AI-powered Audit Document Analyzer Agent leveraging GPT-5.x, RAG, and the Orchestra LLM Platform to enable intelligent discovery and analysis of audit documentation.
* Designed an end-to-end **RAG pipeline** incorporating document ingestion, intelligent **chunking, embedding generation and storage**, semantic retrieval, and LLM-based contextual response generation.
* Implemented **Elastic Vector DB** for scalable vector-based indexing and retrieval across the **5M+ audit attachment repository**.
* Designed retrieval strategies to identify **contextually relevant document segments** rather than relying solely on traditional keyword-based document search.
* Established an architecture for grounding LLM responses in retrieved audit-document context, improving the relevance and traceability of generated insights.
* Integrated **Splunk Observability** to monitor application behavior, retrieval workflows, and production runtime health, supporting operational troubleshooting and continuous improvement.
* Led the engineering design and implementation as **Engineering Manager**, driving architecture decisions, technical execution, and delivery across the solution lifecycle.

### Results

* Enabled **AI-assisted knowledge discovery across 5M+ audit attachments**, significantly improving the ability to locate and consume relevant audit information from a large-scale document repository.
* Transformed traditional document search and manual review into a **context-aware semantic retrieval and analysis experience** powered by RAG and LLMs.
* Established a **scalable enterprise RAG architecture** capable of supporting large-volume audit documentation and evolving AI use cases.
* Improved the **relevance and contextuality of retrieved information** by combining intelligent chunking, embeddings, vector search, and LLM-based reasoning.
* Introduced production-grade **observability and operational monitoring**, strengthening the platform's readiness for enterprise AI adoption.

---

## 2. Audit Test Plan Generator Agent

**Technologies:** GPT-5.x, LangChain, LangGraph, RAG, Python API, MCP Tools, Data Streaming, Redis Pub/Sub, Human-in-the-Loop, Feedback Dashboard, Angular Front End, Splunk Logging & Observability, Access Guardrails, Red Hat OpenShift, Orchestra LLM Environment

### Use Case

Auditors needed automated drafting of **context-aware Test Plans and Test Steps** by leveraging **Process** and **Control** attributes, reducing manual effort and improving the relevance and consistency of audit testing procedures.

### Actions

* Architected **multi-step agentic workflows using LangChain and LangGraph**, with a Python API layer supporting **real-time response streaming**.
* Enabled the chatbot to surface intermediate updates and results progressively as agents completed each workflow step.

### Results

* Enabled auditors to **automatically generate context-aware Test Plans and Test Steps** grounded in Process, Control, and policy context, reducing manual drafting effort and improving the **consistency, relevance, and control alignment** of audit testing procedures.
* The streaming architecture also provided **real-time visibility into agent workflow progress and intermediate results**, improving the overall chatbot experience.

---

## 3. Audit Policy Agent

**Technologies:** GPT-5.x, Microsoft Copilot Studio, Python API, SharePoint Knowledge Base, Prompt Engineering, Response Evaluation, Log Monitoring

### Use Case

Audit teams frequently need to reference **standard policies, procedures, and audit-related guidance** distributed across multiple enterprise knowledge sources, including **SharePoint** sites, **Confluence** pages, and **internal bank websites**.

Navigating across disparate systems made policy discovery time-consuming and created friction in quickly locating the relevant information required for audit activities.

### Actions

* Architected an AI-powered Audit Policy Agent using GPT-5.x and **Microsoft Copilot Studio** to provide a conversational interface for policy and procedure discovery.
* Integrated enterprise knowledge sources through a SharePoint knowledge base and Python API layer.
* Engineered prompts to improve the relevance and contextual accuracy of responses.
* Implemented **response/result evaluation and log monitoring** to continuously assess answer quality, identify issues, and improve the agent experience.

### Results

* Simplified access to distributed audit policies and procedures through a **single conversational experience**, enabling auditors to locate and understand relevant guidance without manually navigating multiple enterprise systems.
* Improved the **accessibility, consistency, and usability** of audit knowledge, supporting faster policy-driven decision-making and audit execution.

---

## 4. Audit Insight Agent

**Technologies:** GPT-5.x, Microsoft Copilot Studio, MCP, FastAPI, Natural Language-to-SQL, Observability, Authentication & Authorization, LLM Guardrails

### Use Case

Audit data and findings were distributed across multiple upstream and downstream modules, making it difficult for auditors to **connect related information and derive cross-system insights**.

Auditors relied heavily on manually downloading Excel data, consolidating information, and reconciling audit findings across systems—a time-consuming process that limited the efficiency of audit analysis.

### Actions

* Architected an **AI-powered Audit Insight Agent** using **GPT-5.x, Microsoft Copilot Studio, MCP, and FastAPI** to enable auditors to interact with distributed audit data using natural language.
* Designed **Natural Language-to-SQL** capabilities to translate auditor questions into structured data queries and retrieve relevant information from underlying audit data sources.
* Implemented **MCP-based tool orchestration** to securely connect the LLM with authorized enterprise data and services across distributed modules.
* Designed **context guardrails** to ensure the LLM received only the required and authorized data context, reducing unnecessary data exposure and improving response reliability.
* Implemented **Authentication and Authorization** controls to enforce secure, role-based access to audit information.
* Added **observability and logging** to monitor agent interactions, tool execution, query behavior, and response quality, supporting production readiness and troubleshooting.

### Results

* Transformed a **manual Excel-based reconciliation process into an AI-assisted insight discovery workflow**, enabling auditors to query and correlate distributed audit information through a conversational interface.
* Enabled auditors to **connect findings across upstream and downstream modules**, reducing the need for manual data consolidation and reconciliation.
* Improved the **speed, accessibility, and consistency of audit analysis** while maintaining enterprise security, authorization, and controlled LLM context.
* Established a **production-oriented architecture for governed enterprise AI**, combining agentic orchestration, secure data access, observability, and LLM guardrails.

