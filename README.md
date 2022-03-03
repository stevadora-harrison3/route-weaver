# route-weaver

A system for orchestrating complex task flows, command execution, and context-based routing for dynamic agent workflows.

**route-weaver** is a sophisticated framework designed to manage, route, and execute complex, multi-step task flows by intelligently weaving together various agent capabilities, executing external commands, and applying dynamic context routing. It provides the core mechanism necessary to transform conceptual workflows into executable, real-time agent activities.

## ✨ Features

*   **Dynamic Workflow Orchestration:** Define and execute complex task flows by linking capabilities and commands sequentially or conditionally.
*   **Context-Based Routing:** Route execution paths based on the evolving context provided during a workflow, enabling truly dynamic agent behavior.
*   **Command Execution:** Integrate direct command execution capabilities within the routing system, allowing agents to interact with external systems.
*   **Agent Control Utilities:** Provide core modules for invoking capabilities, managing runtime state (`runtime_store`), and handling conversation cache management.
*   **API Interrogation:** Enable agents to interact with defined external APIs and data sources, facilitating information gathering essential for routing decisions.
*   **Specification & Testing:** Support structured task specification (`completion_spec.ts`) and comprehensive unit/E2E testing to ensure reliable task flow generation and agent behavior.

## 🛠 Setup

To run this project locally, we assume standard development environments.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/stevadora-harrison3/route-weaver.git
    cd route-weaver
    ```

2.  **Container Setup:**
    The repository includes a `Dockerfile`, indicating that the environment can be run using Docker.
    ```bash
    docker build -t route-weaver .
    ```

3.  **Environment Setup:**
    Install necessary dependencies (e.g., Node.js, TypeScript compiler) and set up any required variables specified in context files (such as `x402_deployment_modes.txt` or external configurations).

## 🚀 Architecture Overview

The system is built around three core layers: Context/Runtime State, Orchestration Core, and Presentation/Interactivity.

### Core Components

The central logic resides in the `src/core` directory, handling the internal execution mechanisms:

*   **Route Orchestration (`route_loader.ts`, `loader.ts`):** Manages the mapping of task flow requests to appropriate execution paths.
*   **Capability Management (`capability_invoke.ts`, `capability.ts`):** Defines the interfaces for invoking various task capabilities within the workflow.
*   **Context Management (`runtime_store.ts`, `conversation_cache.ts`, `context_testing.ts`):** Tracks the state of the workflow, maintains temporal context, and stores conversational history.
*   **Task Management (`tasks_data_manager.ts`):** Handles the definition, retrieval, and sequencing of complex tasks.

### Data and Interaction Layers

*   **API Handling:** Modular endpoints (`api/api_route.ts`, `api/graphql_interrogator.ts`, `api/data_extractor.ts`) allow the orchestration flow to access and react based on external data points.
*   **Command Infrastructure:** Dedicated helpers (`agent_control_helpers.test.ts`, `feature/ssh_prompts.ts`) manage safe and integrated command execution used for external system interaction embedded within the flows.

## 🧭 Usage Concept

A workflow execution in `route-weaver` involves defining a target state via a JSON/spec file and feeding that specification into the route loader. The system then:

1.  Analyzes the required tasks.
2.  Uses the runtime context to determine the path (based on context-based routing).
3.  Invokes necessary capabilities (using `capability_invoke`) and performs external actions (using command execution routes).
4.  Updates the internal state across every step, persisting context via the `runtime_store`.
5.  Displays the dynamic flow progression through UI elements (e.g., `home_component.tsx`).