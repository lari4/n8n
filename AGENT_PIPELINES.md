# AI Agent Pipelines Documentation for n8n

This document describes the various agent pipelines and workflows used in n8n's AI system. Each pipeline is documented with its flow, data transformations, and prompt usage.

## Table of Contents

1. [Main Workflow Builder Pipeline](#main-workflow-builder-pipeline)
2. [Prompt Categorization Pipeline](#prompt-categorization-pipeline)
3. [Workflow Evaluation Pipeline](#workflow-evaluation-pipeline)
4. [RAG (Retrieval-Augmented Generation) Pipeline](#rag-retrieval-augmented-generation-pipeline)
5. [Multi-Agent Orchestration Pipeline](#multi-agent-orchestration-pipeline)
6. [LangChain Agent Execution Pipeline](#langchain-agent-execution-pipeline)

---

## Main Workflow Builder Pipeline

**Purpose**: This is the primary pipeline for the AI Workflow Builder that creates and modifies n8n workflows based on user requests.

**Location**: `packages/@n8n/ai-workflow-builder.ee/src/`

**Key Components**:
- Main Agent (uses main-agent.prompt.ts)
- Tools: search_nodes, get_node_details, add_nodes, connect_nodes, update_node_parameters, validate_workflow
- Prompt Categorization Chain
- Best Practices Documentation Loader

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                       USER REQUEST                                   │
│  "Create a workflow that sends daily email summaries from Gmail"     │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 PHASE 1: Categorization                              │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: categorize_prompt()                                      │ │
│  │ Prompt: Prompt Categorization Template                         │ │
│  │ Output: {                                                      │ │
│  │   techniques: ["SCHEDULING", "NOTIFICATION", "DATA_ANALYSIS"], │ │
│  │   confidence: 0.95                                             │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│           PHASE 2: Best Practices Retrieval                          │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: search_best_practices()                                  │ │
│  │ Input: techniques from categorization                          │ │
│  │ Output: Relevant best practices documentation                  │ │
│  │ - Scheduling workflow patterns                                 │ │
│  │ - Email notification best practices                            │ │
│  │ - Data analysis recommendations                                │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              PHASE 3: Discovery (Parallel)                           │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: search_nodes("schedule trigger")                         │ │
│  │ Tool: search_nodes("gmail")                                    │ │
│  │ Tool: search_nodes("summarize")                                │ │
│  │ Tool: search_nodes("AI agent")                                 │ │
│  │                                                                │ │
│  │ Output: List of available node types                           │ │
│  │ - n8n-nodes-base.scheduleTrigger                               │ │
│  │ - n8n-nodes-base.gmail                                         │ │
│  │ - n8n-nodes-langchain.agent                                    │ │
│  │ - n8n-nodes-langchain.lmChatOpenAi                             │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              PHASE 4: Analysis (Parallel)                            │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: get_node_details("n8n-nodes-base.scheduleTrigger")       │ │
│  │ Tool: get_node_details("n8n-nodes-base.gmail")                 │ │
│  │ Tool: get_node_details("n8n-nodes-langchain.agent")            │ │
│  │ Tool: get_node_details("n8n-nodes-langchain.lmChatOpenAi")     │ │
│  │                                                                │ │
│  │ Output: Detailed node information                              │ │
│  │ - Input/output types                                           │ │
│  │ - Required parameters                                          │ │
│  │ - Connection types                                             │ │
│  │ - Default values                                               │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              PHASE 5: Creation (Parallel)                            │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: add_nodes({                                              │ │
│  │   nodeType: "n8n-nodes-base.scheduleTrigger",                  │ │
│  │   name: "Daily Schedule",                                      │ │
│  │   connectionParametersReasoning: "Static inputs/outputs",      │ │
│  │   connectionParameters: {}                                     │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: add_nodes({                                              │ │
│  │   nodeType: "n8n-nodes-base.set",                              │ │
│  │   name: "Workflow Configuration"                               │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: add_nodes({                                              │ │
│  │   nodeType: "n8n-nodes-base.gmail",                            │ │
│  │   name: "Get Emails"                                           │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ [Additional nodes...]                                          │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              PHASE 6: Connection (Parallel)                          │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: connect_nodes({                                          │ │
│  │   sourceNodeId: "Daily Schedule",                              │ │
│  │   targetNodeId: "Workflow Configuration"                       │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: connect_nodes({                                          │ │
│  │   sourceNodeId: "Workflow Configuration",                      │ │
│  │   targetNodeId: "Get Emails"                                   │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: connect_nodes({                                          │ │
│  │   sourceNodeId: "OpenAI Chat Model",                           │ │
│  │   targetNodeId: "AI Agent",                                    │ │
│  │   connectionType: "ai_languageModel"                           │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ [Additional connections...]                                    │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│            PHASE 7: Configuration (Parallel)                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: update_node_parameters({                                 │ │
│  │   nodeId: "Daily Schedule",                                    │ │
│  │   instructions: [                                              │ │
│  │     "Set trigger time to 8:00 AM",                             │ │
│  │     "Set to run every day"                                     │ │
│  │   ]                                                            │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: update_node_parameters({                                 │ │
│  │   nodeId: "Workflow Configuration",                            │ │
│  │   instructions: [                                              │ │
│  │     "Add field timeRange with value '24 hours'",               │ │
│  │     "Enable includeOtherFields option"                         │ │
│  │   ]                                                            │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ Tool: update_node_parameters({                                 │ │
│  │   nodeId: "AI Agent",                                          │ │
│  │   instructions: [                                              │ │
│  │     "Set text to '=Emails: {{ $json.emails }}'",               │ │
│  │     "Set system message to 'You are an email summarizer...'"   │ │
│  │   ]                                                            │ │
│  │ })                                                             │ │
│  │                                                                │ │
│  │ [Additional configurations...]                                 │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 PHASE 8: Validation                                  │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Tool: validate_workflow()                                      │ │
│  │                                                                │ │
│  │ Output: Validation report                                      │ │
│  │ {                                                              │ │
│  │   valid: true,                                                 │ │
│  │   warnings: [],                                                │ │
│  │   errors: []                                                   │ │
│  │ }                                                              │ │
│  │                                                                │ │
│  │ If errors exist → Return to appropriate phase to fix           │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   FINAL RESPONSE                                     │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ **⚙️ How to Setup**                                            │ │
│  │ 1. Configure Gmail credentials in the "Get Emails" node        │ │
│  │ 2. Set your email address in the recipient field               │ │
│  │                                                                │ │
│  │ Let me know if you'd like to adjust anything.                  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

1. **User Request** → Main Agent
2. **Categorization** → Identifies workflow techniques (uses Prompt Categorization prompt)
3. **Best Practices Retrieval** → Loads relevant documentation based on techniques
4. **Discovery** → Searches for required node types (parallel tool calls)
5. **Analysis** → Gets detailed node information (parallel tool calls)
6. **Creation** → Adds all nodes to workflow (parallel tool calls)
7. **Connection** → Connects nodes based on their input/output types (parallel tool calls)
8. **Configuration** → Sets parameters for all nodes (parallel tool calls)
9. **Validation** → Checks workflow for errors/warnings
10. **Response** → Returns setup instructions to user

### Key Prompts Used

- **Main Agent System Prompt**: Defines behavior, workflow creation sequence, connection rules, configuration requirements
- **Prompt Categorization Template**: Identifies workflow techniques
- **Response Patterns**: Defines output format (setup instructions, what's changed)

---

## Prompt Categorization Pipeline

**Purpose**: Analyzes user prompts to identify workflow techniques, which then determines which best practices documentation to load.

**Location**: `packages/@n8n/ai-workflow-builder.ee/src/chains/prompt-categorization.ts`

**Key Components**:
- LLM with structured output
- Prompt Categorization Template
- Technique enumeration and descriptions

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                      USER PROMPT                                     │
│  "Monitor social media for brand mentions and respond automatically" │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              LLM Prompt Construction                                 │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Template: Prompt Categorization Template                       │ │
│  │                                                                │ │
│  │ Variables filled:                                              │ │
│  │ - {userPrompt}: User's request                                 │ │
│  │ - {techniques}: List of all workflow techniques with           │ │
│  │                 descriptions                                   │ │
│  │                                                                │ │
│  │ Example techniques provided:                                   │ │
│  │ - MONITORING: Track external events, APIs, social media        │ │
│  │ - CHATBOT: Interactive conversation flows                      │ │
│  │ - CONTENT_GENERATION: Create text, images, videos              │ │
│  │ - NOTIFICATION: Send alerts via email, Slack, etc.             │ │
│  │ - [and more...]                                                │ │
│  │                                                                │ │
│  │ Examples shown in prompt:                                      │ │
│  │ - "Monitor channels... auto-respond" →                         │ │
│  │   MONITORING, CHATBOT, CONTENT_GENERATION                      │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              LLM with Structured Output                              │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Schema:                                                        │ │
│  │ {                                                              │ │
│  │   techniques: array of WorkflowTechnique (min 0, max 5),      │ │
│  │   confidence: number (0.0 to 1.0)                              │ │
│  │ }                                                              │ │
│  │                                                                │ │
│  │ LLM analyzes the prompt and identifies:                        │ │
│  │ 1. What techniques are needed                                  │ │
│  │ 2. How confident it is in the categorization                   │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     OUTPUT                                           │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ {                                                              │ │
│  │   techniques: [                                                │ │
│  │     "MONITORING",                                              │ │
│  │     "CHATBOT",                                                 │ │
│  │     "CONTENT_GENERATION"                                       │ │
│  │   ],                                                           │ │
│  │   confidence: 0.95                                             │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│            Best Practices Documentation Loader                       │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ For each technique:                                            │ │
│  │ - Load best practices documentation                            │ │
│  │ - Combine into single context                                  │ │
│  │                                                                │ │
│  │ Output: Combined best practices for:                           │ │
│  │ - Monitoring workflows                                         │ │
│  │ - Chatbot implementation                                       │ │
│  │ - Content generation patterns                                  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

1. **User Prompt** → Categorization Chain
2. **Template Formatting** → Injects prompt and technique descriptions
3. **LLM Analysis** → Identifies 0-5 applicable techniques with confidence
4. **Structured Output** → Returns JSON with techniques array and confidence score
5. **Best Practices Loading** → Loads documentation for identified techniques

### Key Prompts Used

- **Prompt Categorization Template**: Provides technique descriptions and examples

---

## Workflow Evaluation Pipeline

**Purpose**: Evaluates generated workflows across multiple dimensions (functionality, best practices, maintainability, etc.) to ensure quality.

**Location**: `packages/@n8n/ai-workflow-builder.ee/evaluations/`

**Key Components**:
- Multiple specialized evaluators
- Prompt categorization for loading best practices
- Scoring system with weighted criteria

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    EVALUATION INPUT                                  │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ - User prompt (original request)                               │ │
│  │ - Generated workflow (JSON)                                    │ │
│  │ - Reference workflow (optional, for comparison)                │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│          CATEGORIZATION FOR BEST PRACTICES                           │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Chain: promptCategorizationChain(llm, userPrompt)              │ │
│  │                                                                │ │
│  │ Output:                                                        │ │
│  │ - techniques: ["CHATBOT", "KNOWLEDGE_BASE"]                    │ │
│  │ - confidence: 0.9                                              │ │
│  │                                                                │ │
│  │ Loads best practices documentation for these techniques        │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                PARALLEL EVALUATION CHAINS                            │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ 1. FUNCTIONALITY EVALUATOR                                     │ │
│  │ ┌────────────────────────────────────────────────────────────┐ │ │
│  │ │ Prompt: Functionality Evaluator System Prompt              │ │ │
│  │ │                                                            │ │ │
│  │ │ Input:                                                     │ │ │
│  │ │ - userPrompt: Original user request                        │ │ │
│  │ │ - generatedWorkflow: Workflow JSON                         │ │ │
│  │ │ - referenceSection: Reference workflow (if provided)       │ │ │
│  │ │                                                            │ │ │
│  │ │ LLM evaluates:                                             │ │ │
│  │ │ - Does it meet user's explicit requirements?               │ │ │
│  │ │ - Are all requested operations present?                    │ │ │
│  │ │ - Is the logic correct?                                    │ │ │
│  │ │ - Would it work on first execution?                        │ │ │
│  │ │                                                            │ │ │
│  │ │ Output:                                                    │ │ │
│  │ │ {                                                          │ │ │
│  │ │   score: 0.85,                                             │ │ │
│  │ │   violations: [                                            │ │ │
│  │ │     {                                                      │ │ │
│  │ │       type: "minor",                                       │ │ │
│  │ │       description: "Missing optional error handling",      │ │ │
│  │ │       pointsDeducted: 5                                    │ │ │
│  │ │     }                                                      │ │ │
│  │ │   ],                                                       │ │ │
│  │ │   analysis: "Workflow correctly implements..."            │ │ │
│  │ │ }                                                          │ │ │
│  │ └────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ 2. BEST PRACTICES EVALUATOR                                    │ │
│  │ ┌────────────────────────────────────────────────────────────┐ │ │
│  │ │ Prompt: Best Practices Evaluator System Prompt             │ │ │
│  │ │                                                            │ │ │
│  │ │ Input:                                                     │ │ │
│  │ │ - userPrompt: Original request                             │ │ │
│  │ │ - generatedWorkflow: Workflow JSON                         │ │ │
│  │ │ - bestPractices: Loaded documentation                      │ │ │
│  │ │                                                            │ │ │
│  │ │ LLM evaluates:                                             │ │ │
│  │ │ - Follows recommended patterns?                            │ │ │
│  │ │ - Avoids common pitfalls?                                  │ │ │
│  │ │ - Uses nodes correctly?                                    │ │ │
│  │ │ - Proper connection methods?                               │ │ │
│  │ │ - Context-aware (considers user's request scope)           │ │ │
│  │ │                                                            │ │ │
│  │ │ Output:                                                    │ │ │
│  │ │ {                                                          │ │ │
│  │ │   score: 0.90,                                             │ │ │
│  │ │   violations: [                                            │ │ │
│  │ │     {                                                      │ │ │
│  │ │       type: "minor",                                       │ │ │
│  │ │       description: "Could use Vector Store for RAG",       │ │ │
│  │ │       pointsDeducted: 10                                   │ │ │
│  │ │     }                                                      │ │ │
│  │ │   ],                                                       │ │ │
│  │ │   techniques: ["CHATBOT", "KNOWLEDGE_BASE"]                │ │ │
│  │ │ }                                                          │ │ │
│  │ └────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ 3. OTHER EVALUATORS (executed in parallel)                     │ │
│  │ - Maintainability Evaluator                                    │ │
│  │ - Efficiency Evaluator                                         │ │
│  │ - Data Flow Evaluator                                          │ │
│  │ - Connections Evaluator                                        │ │
│  │ - Node Configuration Evaluator                                 │ │
│  │ - Expressions Evaluator                                        │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  AGGREGATION                                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Combine results from all evaluators                            │ │
│  │                                                                │ │
│  │ Overall Score Calculation:                                     │ │
│  │ - Functionality: 40% weight                                    │ │
│  │ - Best Practices: 30% weight                                   │ │
│  │ - Maintainability: 15% weight                                  │ │
│  │ - Other criteria: 15% weight                                   │ │
│  │                                                                │ │
│  │ Final Output:                                                  │ │
│  │ {                                                              │ │
│  │   overallScore: 0.87,                                          │ │
│  │   functionalityScore: 0.85,                                    │ │
│  │   bestPracticesScore: 0.90,                                    │ │
│  │   maintainabilityScore: 0.88,                                  │ │
│  │   violations: [...all violations...],                          │ │
│  │   techniques: ["CHATBOT", "KNOWLEDGE_BASE"]                    │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

1. **Evaluation Input** → User prompt, generated workflow, optional reference
2. **Categorization** → Identifies techniques to load best practices
3. **Parallel Evaluation** → Multiple evaluators run simultaneously:
   - Functionality: Checks if user requirements are met
   - Best Practices: Validates against documentation
   - Other evaluators: Check various quality dimensions
4. **Aggregation** → Combines scores with weights
5. **Final Report** → Overall score and detailed violations

### Key Prompts Used

- **Functionality Evaluator Prompt**: Evaluates functional correctness
- **Best Practices Evaluator Prompt**: Validates against best practices with context awareness
- **Prompt Categorization Template**: Identifies workflow techniques

---

