# Legal Clarity Agent ⚖️

### Enterprise Agents Track - Google AI Agents Capstone Project

## 📖 Overview
The **Legal Clarity Agent** is a privacy-focused AI tool designed to demystify complex legal documents. Instead of just summarizing, it performs a deep, clause-by-clause analysis to identify rights, obligations, penalties, and risks.

This project demonstrates the power of **Google ADK (Agent Development Kit)** using **Sequential** and **Parallel** agents to orchestrate a robust analysis pipeline.

## 🚩 Problem
Legal documents (leases, NDAs, service agreements) are often:
- **Dense and confusing**: Filled with archaic language and complex sentence structures.
- **Risky**: Hidden clauses can impose unfair obligations or penalties.
- **Time-consuming**: Manual review is expensive and slow.
- **Privacy-sensitive**: Users are hesitant to upload sensitive contracts to public cloud tools.

## 🎯 Solution
This agent acts as a secure, personal legal assistant that runs entirely within the notebook environment (once the model is called). It:
1.  **Splits** the document into individual clauses.
2.  **Classifies** each clause (e.g., Obligation, Right, Penalty).
3.  **Explains** it in plain English.
4.  **Assesses Risk** (High/Medium/Low).
5.  **Extracts Glossary Terms** and **Action Items**.
6.  **Generates** a readable Markdown report.

## 🧩 Architecture
The system uses a **Multi-Agent System** orchestrated by the Google ADK.

### High-Level Flow
The pipeline is structured using `SequentialAgent` and `ParallelAgent` for efficiency:

1.  **`main_pipeline` (SequentialAgent)**: The root orchestrator.
    *   **Step 1: `processing_stage` (ParallelAgent)**: Runs core analysis and extractions concurrently.
        *   **Branch A: `clause_chain` (SequentialAgent)**:
            *   `clause_extractor`: Splits text.
            *   `clause_classifier`: Labels clause types.
            *   `risk_agent`: Assesses risk.
            *   `clause_explainer`: Simplifies text.
        *   **Branch B: `extras_team` (ParallelAgent)**:
            *   `glossary_agent`: Extracts legal terms.
            *   `checklist_agent`: Identifies deadlines and actions.
    *   **Step 2: `aggregator_agent` (Agent)**: Combines all outputs into the final JSON report.

### Key Features
*   **Privacy First**: Uses local Python tools for text processing where possible.
*   **Structured Output**: All agents communicate using strict JSON schemas.
*   **Concurrency**: The `processing_stage` runs clause analysis and extractions at the same time.
*   **Robustness**: Includes automatic retries and error handling.

## 🛠️ Tech Stack
-   **Google ADK (Agent Development Kit)**: For agent orchestration.
-   **Gemini 2.5 Flash**: The underlying LLM for reasoning and explanation.
-   **Python**: Core logic and local tools.
-   **InMemorySessionService**: For managing agent state.

## 🚀 How to Run
1.  Open the `legal-clarity-agent.ipynb` notebook in Kaggle or a Jupyter environment.
2.  Ensure you have your **Google API Key** set up in Kaggle Secrets (or environment variables).
3.  Run all cells in order.
4.  The final cell contains a `sample_text` variable. You can replace this with your own legal text.
5.  Execute the final cell to see the **Legal Clarity Report**.