# BMAD Method Modules

This document provides an overview of the different modules that make up the BMAD Method.

## 1. Core Framework (`bmad-core`)

The `bmad-core` directory is the heart of the BMAD Method. It contains all the definitions and resources that give the agents their capabilities.

*   **Agents (`agents/`):** Defines the personas, capabilities, and dependencies of each AI agent.
*   **Agent Teams (`agent-teams/`):** Defines collections of agents and workflows bundled together for specific purposes.
*   **Workflows (`workflows/`):** Defines the sequence of steps and agent interactions for different project types.
*   **Templates (`templates/`):** Contains templates for common documents like PRDs, architecture specifications, and user stories.
*   **Tasks (`tasks/`):** Defines instructions for carrying out specific, repeatable actions.
*   **Checklists (`checklists/`):** Provides quality assurance checklists for agents.
*   **Data (`data/`):** Contains the core knowledge base, technical preferences, and other key data files.

## 2. Tooling (`tools`)

The `tools` directory provides the necessary scripts and utilities to manage and extend the BMAD Method.

*   **Builders (`builders/`):** Contains scripts for building web-compatible bundles of agents and teams.
*   **Flattener (`flattener/`):** A tool to aggregate your entire codebase into a single XML file for AI model consumption.
*   **Installer (`installer/`):** The interactive installer for setting up the BMAD Method in your project.

## 3. Expansion Packs (`expansion-packs`)

Expansion packs extend the BMAD Method beyond software development into various other domains.

*   **Overview:** Each expansion pack is a self-contained ecosystem with its own set of agents, templates, and workflows.
*   **Available Packs:** The BMAD Method includes expansion packs for:
    *   2D Game Development (Phaser and Unity)
    *   Creative Writing
    *   Infrastructure & DevOps
