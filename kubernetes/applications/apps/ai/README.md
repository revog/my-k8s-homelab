# AI & Agentic Homelab Stack (`ai` namespace)

This directory contains the Kubernetes manifests for the homelab's agentic automation, sandboxed execution, and AI gateway infrastructure.

## Architecture Overview

```text
┌────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                          USER INTERFACES                                           │
│                                                                                                    │
│          [ open-webui ]                                        [ kagent Dashboard ]                │
└────────────────────────────────────────────────────────────────────────────────────────────────────┘
                  │                                                      │                            
                  │ (Chat / Ad-hoc)                                      ▼ (Agent Control)            
                  │                                           ┌─────────────────────┐                 
                  │                                           │        kagent       │                 
                  │                                           │ (Agent Brain & CRDs)│                 
                  │                                           └─────────────────────┘                 
                  │                                                      │                            
                  │                                                      ▼  Schedules & Controls      
                  │                                           ┌─────────────────────┐                 
                  │                                           │      substrate      │                 
                  │                                           │   (Control Plane)   │                 
                  │                                           └─────────────────────┘                 
                  │                                                      │                            
                  │                                                      ▼  Spawns & Certifies        
                  │                                           ┌─────────────────────┐                 
                  │                                           │   Substrate Agent   │                 
                  │                                           │  (atelet + podcert) │                 
                  │                                           │   Isolated Sandbox  │                 
                  │                                           └─────────────────────┘                 
                  │                                                      │                            
                  └──────────────────────────┬───────────────────────────┘                            
                                             │                                                        
                                  Single Unified Endpoint                                        
                                (OpenAI API + MCP SSE/HTTP)                                      
                                             │                                                        
                                             ▼                                                        
┌────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                            agentgateway                                            │
│  • LLM Routing & Failover                      • MCP Tool Multiplexing                             │
│  • Token & Cost Metrics                        • CEL Security Guardrails (Read-Only)               │
└────────────────────────────────────────────────────────────────────────────────────────────────────┘
                         │                                                   │                        
                Routes LLM Traffic                                 Routes & Filters MCPs              
                         │                                                   │                        
                         ▼                                                   ▼                        
┌─────────────────────────────────────────────────┐   ┌──────────────────────────────────────────────┐
│                   LLM BACKENDS                  │   │              HOMELAB MCP TOOLS               │
│                                                 │   │                                              │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │   │ ┌────────────┐ ┌────────────┐ ┌────────────┐ │
│ │  OpenRouter │ │    kubeai   │ │     ...     │ │   │ │   ha-mcp   │ │  flux-mcp  │ │    ...     │ │
│ │ (Cloud LLMs)│ │ (Local LLMs)│ │             │ │   │ │(Home Asst.)│ │  (GitOps)  │ │            │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ │   │ └────────────┘ └────────────┘ └────────────┘ │
└─────────────────────────────────────────────────┘   └──────────────────────────────────────────────┘
```

## Components

### Core Agent & UI Layer
* **`kagent` (`kagent-crds`)**. Declarative Kubernetes-native AI agent orchestrator managing agent definitions, prompts, and model configurations.
* **`substrate` (`substrate-crds`, `substrate-atelet`, `substrate-podcert`)**. Isolated sandbox runtime that spawns ephemeral, mTLS-certified environments for executing agent code and tool calls safely.
* **`open-webui`**. Self-hosted web interface for interactive chat, prompt testing, and ad-hoc model comparisons.

### Gateway & Inference Layer
* **`agentgateway`**. Central AI proxy handling unified LLM routing, MCP server federation, observability, and CEL-based tool guardrails.
* **`LLM Backends`**
  * **`OpenRouter` *(External Backend)***. Cloud LLM router configured in `agentgateway` for frontier reasoning and coding models.
  * **`kubeai`**. Local Kubernetes-native model inference engine for self-hosted open-weight models.
  * ...

### MCP (Model Context Protocol) Tool Servers
* **`ha-mcp` (`ghcr.io/homeassistant-ai/ha-mcp`)**. Exposes full Home Assistant entity, dashboard (Lovelace), automation, and log inspection/editing tools over HTTP (`ha-mcp-web`).
* **Additional MCPs *(e.g., `flux-mcp`, `kubectl-mcp`, `unifi-network-mcp`)***. Deployed in this namespace and auto-discovered by `agentgateway` via `ai.home.arpa/mcp: "true"` service labels.
* ...

## Configuration Notes
* **Secrets**. All API keys (OpenRouter) and long-lived tokens (Home Assistant) are encrypted in Git using **SOPS**.
* **Safety**. `ha-mcp` supports `READ_ONLY_MODE="true"` and CEL policies in `agentgateway` to prevent unintended physical state changes during configuration audits.
