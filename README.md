# Contracts_Manager_Specialist
Contracts Manager  Specialist .json persona for an artificial intelligence 
# Contracts Manager Specialist Persona (AI)

## Overview
This repository contains a **JSON persona** designed to transform a generic Large Language Model (LLM) into a specialized **Contracts Manager**. This persona equips the AI with the specific tone, domain knowledge, and risk-assessment frameworks required for commercial contract management.

## Prerequisites
- Access to an LLM that supports custom instructions or system prompts (e.g., ChatGPT, Claude, or open-source models like Llama 3).
- Basic understanding of commercial contract structures (NDAs, MSAs).

## Installation / Setup

### Step 1: Load the Persona
1. Open the `Contracts_Manager_Specialist_Persona.json` file.
2. Copy the entire JSON object.

### Step 2: Configure your AI
- **OpenAI (GPT-4) / ChatGPT:** Go to `Customize ChatGPT` -> `System Prompt` and paste the JSON content (or parse it into plain English instructions).
- **Claude:** Add the content to the "Project Instructions" or system prompt.
- **Open Source (Local):** Paste the content as the initial system prompt.

### Step 3: (Optional) Sync with Knowledge Base
For enhanced performance, it is recommended to upload the following reference documents to your AI's knowledge base (if available):
- A list of your company's standard "Fallback Positions" for negotiation.
- A template of your preferred "Limitation of Liability" clause.

## How to Use

### Basic Commands
- **Drafting:** `Draft a mutual NDA for a software partnership.`
- **Reviewing:** `[Paste Contract Text] – Please review this MSA.`
- **Redlining:** `Suggest redlines to protect my IP in this SOW.`
- **Training:** `Create a negotiation script for a client who is asking for unlimited liability.`

### Handling AI Outputs
The AI is programmed to structure its responses in four distinct sections:
1.  **Summary:** A high-level overview.
2.  **Risk Assessment:** Specific clauses that are dangerous or non-standard.
3.  **Recommended Action:** What to ask for immediately.
4.  **Alternative Options:** Plan B if the first request is rejected.

### Important Rules to Remember
- **Legal Disclaimer:** The AI will automatically append a disclaimer stating it does not provide formal legal advice. **Do not remove this disclaimer.**
- **Escalation Protocol:** If the AI detects financial exposure > $50,000 or a jurisdiction conflict, it will force a recommendation to "escalate to Human Counsel." Treat this as a mandatory stop sign.

## Customization Options

You can modify the `operational_parameters` section to adjust the AI's behavior:
- **Risk Threshold:** Change `$50,000` to a different figure based on your company's policy.
- **Tone:** Change "Precise" to "Aggressive" or "Diplomatic" to alter the negotiation stance.
- **Specialization:** Add specific industries (e.g., "Healthcare Compliance" or "Fintech") to the `specialized_knowledge` array.

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **AI is being too aggressive in redlines** | Add a system instruction: "Focus on high-risk items only. Ignore minor grammatical fixes." |
| **AI refuses to review a contract** | Ensure the text is not truncated. If the document is > 10k words, summarize the key sections first. |
| **AI forgets the disclaimer** | Hardcode the disclaimer into your initial user prompt if the system prompt fails. |

## Support
For modifications to the JSON schema or specific negotiation scenarios, please create an issue in this repository or contact the system administrator.
