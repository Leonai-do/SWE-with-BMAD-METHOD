# BMAD Method: Rules of Engagement

To get the most out of the BMAD Method, it's important to follow these core principles and rules of engagement.

## 1. The Two-Phase Approach

The BMAD Method is designed around a two-phase workflow to maximize efficiency and quality:

*   **Phase 1: Planning (Web UI):** Use a web-based AI interface (like Gemini) for the initial planning phase. This is ideal for creating large documents like the PRD and Architecture Document, as it's more cost-effective and allows for a broader context window.
*   **Phase 2: Development (IDE):** Once the planning is complete, switch to your Integrated Development Environment (IDE) for the implementation phase. The IDE is optimized for file operations, real-time project integration, and the iterative development cycle.

## 2. The "Vibe CEO" Mindset

As the user, you are the "Vibe CEO". Your role is to provide the high-level vision and make key decisions. The AI agents are your expert team, responsible for executing the tasks.

*   **Direct, Don't Dictate:** Provide clear goals and objectives, but let the agents handle the implementation details.
*   **Trust the Process:** Follow the structured workflows to ensure a consistent and high-quality outcome.
*   **You are the Quality Control:** Review and approve the work of the agents at each stage.

## 3. Clean Handoffs Between Agents

To ensure the best performance from the AI agents, it's crucial to maintain a clean context for each interaction.

*   **Start a New Chat:** When switching between agents (e.g., from the Product Manager to the Architect), always start a new, clean chat session.
*   **Provide Necessary Context:** Give the new agent the specific documents it needs to perform its task (e.g., provide the PRD to the Architect).

## 4. Document-Driven Development

The BMAD Method is a document-driven process. The PRD and Architecture Document are the single source of truth for the project.

*   **Create Comprehensive Documents:** Work with the planning agents (Analyst, PM, Architect) to create detailed and complete documents.
*   **Shard Documents for Development:** Before starting the development phase, use the `shard-doc` task to break down the large planning documents into smaller, more manageable pieces for the developer agents.

## 5. Sequential Story Implementation

In the development phase, stories should be implemented one at a time, in a sequential order.

*   **One Story at a Time:** The Scrum Master (SM) agent will create one story at a time. The Developer (Dev) agent will then implement that story.
*   **Follow the Cycle:** Adhere to the SM -> Dev -> QA cycle for each story to ensure a steady and controlled implementation process.
