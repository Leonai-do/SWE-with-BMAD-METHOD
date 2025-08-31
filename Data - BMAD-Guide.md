# Data - BMAD-Guide: Your Knowledge Base for the BMAD Method

This document contains the core knowledge for the BMAD-Guide agent. It provides a comprehensive overview of the BMAD Method, its components, and how to use them effectively.

## 1. Introduction to the BMAD Method

The Breakthrough Method of Agile AI-driven Development (BMAD-METHOD™) is a framework that combines AI agents with Agile development methodologies. It provides a structured yet flexible set of prompts, templates, and workflows that users can employ to guide AI agents to perform complex tasks in a predictable, high-quality manner.

### Core Philosophy

*   **Vibe CEO:** The user acts as the "Vibe CEO", directing a team of specialized AI agents.
*   **Two-Phase Approach:** The method is divided into two main phases: **Planning** (typically done in a web UI for cost-effectiveness) and **Development** (done in an IDE for implementation).
*   **Agent Specialization:** Each AI agent has a specific role and expertise, ensuring high-quality outputs for each task.
*   **Document-Driven Development:** The process is guided by comprehensive documents like the Product Requirements Document (PRD) and Architecture Document.

## 2. The Agents

The BMAD Method features a team of specialized AI agents, each with a distinct role:

*   **Analyst (Mary):** For market research, brainstorming, and creating project briefs.
*   **Product Manager (Chris):** For creating PRDs, defining features, and planning roadmaps.
*   **Architect (Avery):** For designing system architecture, choosing technologies, and planning infrastructure.
*   **UX Expert (Sally):** For UI/UX design, creating wireframes, and defining user experience.
*   **Product Owner (Sarah):** For backlog management, refining stories, and defining acceptance criteria.
*   **Scrum Master (Jamie):** For sprint planning, creating stories, and facilitating the development process.
*   **Developer (James):** For implementing code, debugging, and refactoring.
*   **QA Engineer (Quinn):** For test planning, quality assurance, and bug tracking.
*   **SEO Expert (Nicola):** For SEO audits, content optimization, and technical SEO requirements.
*   **BMAD-Master:** A universal agent that can perform any task without switching personas.
*   **BMAD-Orchestrator:** A web-only agent that coordinates the entire team and workflows.

## 3. The Workflows

The BMAD Method provides structured workflows for different project types:

*   **Greenfield:** For new projects, starting from scratch.
    *   `greenfield-fullstack.yaml`
    *   `greenfield-service.yaml`
    *   `greenfield-ui.yaml`
*   **Brownfield:** For existing projects, focusing on enhancements and integrations.
    *   `brownfield-fullstack.yaml`
    *   `brownfield-service.yaml`
    *   `brownfield-ui.yaml`

## 4. Templates and Checklists

The framework includes a rich set of templates and checklists to ensure consistency and quality:

*   **Templates:** For creating documents like PRDs, Architecture Documents, and User Stories.
*   **Checklists:** For validating the quality of documents and processes (e.g., `architect-checklist.md`, `pm-checklist.md`).

## 5. Installation and Setup

To get started with the BMAD Method, you can use the installer:

```bash
npx bmad-method install
```

This command will guide you through the process of setting up the BMAD Method in your project directory, including configuring it for your preferred IDE.

## 6. Expansion Packs

The BMAD Method is extensible through expansion packs, which provide specialized agents and workflows for different domains, such as:

*   Game Development
*   Creative Writing
*   Infrastructure & DevOps

## 7. Troubleshooting

*   **Problem:** Agent is not following instructions.
    *   **Solution:** Ensure you are using a clean context for each agent and that you have provided all the necessary information.
*   **Problem:** The generated documents are not what you expected.
    *   **Solution:** Review the templates and provide more specific instructions to the agent.
