# Quick Start Guide: Your First Project with BMad

Welcome to the BMad Method! This guide will walk you through the essential steps to get your first project up and running from idea to code. We'll follow the core workflow at a high level.

## Step 1: Installation

First, let's install the BMad Method into your project directory. Open your terminal and run the following command. This will create a new folder for your project and set up all the necessary agents and tools.

```bash
npx bmad-method install
```
Follow the interactive prompts, selecting the `bmad-core` module and your preferred IDE.

## Step 2: The Planning Phase (Web UI or IDE)

This phase is about defining *what* you're going to build. For complex projects, using a web UI like Gemini is recommended, but you can do this in your IDE as well.

### A. Create a Project Brief (with the Analyst)

The first step is to outline your project idea. The Analyst agent will help you create a clear and concise Project Brief.

1.  Activate the Analyst: `/analyst`
2.  Run the command: `*create-brief`
3.  The agent will ask you a series of questions to understand your project's goals, users, and core features.

### B. Create a Product Requirements Document (PRD) (with the PM)

Next, the Product Manager will turn your brief into a detailed PRD, complete with epics and user stories.

1.  Start a new chat session.
2.  Activate the Product Manager: `/pm`
3.  Run the command: `*create-prd`
4.  When prompted, provide the `project-brief.md` file you just created.

### C. Create the Architecture (with the Architect)

With the requirements defined, the Architect will design the technical blueprint for your project.

1.  Start a new chat session.
2.  Activate the Architect: `/architect`
3.  Run the command: `*create-backend-architecture` (or `full-stack` if applicable).
4.  When prompted, provide the `prd.md` file.

## Step 3: Prepare for Development (IDE)

Now, let's move into your IDE and prepare the documents for the development team.

### A. Shard the Documents

Large planning documents are broken down into smaller, context-specific pieces for the developer agents.

1.  In your IDE, activate a general agent like the orchestrator or PO.
2.  Run the shard command for each document:
    *   `/shard-doc` and provide the `prd.md` file.
    *   `/shard-doc` and provide the `architecture.md` file.
3.  This will create new `prd/` and `architecture/` directories containing the sharded files.

## Step 4: The Development Cycle (IDE)

This is the core loop where code gets written.

### A. Draft the First Story (with the Scrum Master)

The Scrum Master prepares a detailed, actionable task for the developer.

1.  Activate the Scrum Master: `/sm`
2.  Run the command to draft the first story: `*draft 1.1`
3.  The SM will create a new story file (e.g., `story-001.md`) in a `stories/` directory.

### B. Approve the Story

Open the newly created story file and change its status from `status: draft` to `status: approved`.

### C. Develop the Story (with the Developer)

The Developer agent takes the approved story and implements the code.

1.  Start a new chat session.
2.  Activate the Developer: `/dev`
3.  Run the command: `*develop-story`
4.  Provide the approved story file (e.g., `story-001.md`).
5.  The developer will now execute the tasks outlined in the story, writing code, and modifying your project files.

### D. Review and Repeat

Once the story is complete, you can optionally have the QA agent review it (`/qa` -> `*review-story`). Then, you repeat the cycle by having the Scrum Master draft the next story.

## What's Next?

You've completed the basic workflow! From here, you can explore more advanced topics:

*   **In-depth Guides:** Read the full **[User Guide](./user-guide.md)** and the **[Core Architecture](./core-architecture.md)** document.
*   **Expansion Packs:** Discover how to extend BMad into other domains like **[Game Development or Creative Writing](./expansion-packs.md)**.
