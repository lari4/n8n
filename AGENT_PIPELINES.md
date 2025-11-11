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

## RAG (Retrieval-Augmented Generation) Pipeline

**Purpose**: Implements document-based question answering by retrieving relevant context and generating answers using that context.

**Location**: `packages/@n8n/nodes-langchain/nodes/chains/ChainRetrievalQA/`

**Key Components**:
- Vector Store for document storage
- Embeddings model for similarity search
- Document Loader for processing files
- Text Splitter for chunking
- LLM for answer generation

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                   DOCUMENT INGESTION PHASE                           │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ INPUT: Documents (PDF, CSV, JSON, etc.)                        │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Document Loader Node                                           │ │
│  │ - Configured with dataType: 'binary' for files                 │ │
│  │ - Processes PDF, DOCX, CSV, JSON, etc.                         │ │
│  │ - Extracts text content                                        │ │
│  │                                                                │ │
│  │ Output: Raw text from documents                                │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Text Splitter Node [ai_textSplitter connection]                │ │
│  │ - Connected to Document Loader                                 │ │
│  │ - Chunks text into manageable pieces                           │ │
│  │ - Configuration:                                               │ │
│  │   * chunkSize: 1000 tokens                                     │ │
│  │   * chunkOverlap: 200 tokens                                   │ │
│  │                                                                │ │
│  │ Output: Array of text chunks with metadata                     │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Embeddings Model [ai_embedding connection]                     │ │
│  │ - OpenAI Embeddings / Other embedding models                   │ │
│  │ - Connected to Vector Store                                    │ │
│  │ - Converts text chunks to vector embeddings                    │ │
│  │                                                                │ │
│  │ Output: Vector representations of text chunks                  │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Vector Store Node (Insert Mode)                                │ │
│  │ - Receives chunks via [ai_document] connection                 │ │
│  │ - Receives embedding capability via [ai_embedding]             │ │
│  │ - Stores vectors with metadata                                 │ │
│  │ - Supports: Pinecone, Supabase, Qdrant, etc.                   │ │
│  │                                                                │ │
│  │ Stored Data:                                                   │ │
│  │ - Vector embeddings                                            │ │
│  │ - Original text chunks                                         │ │
│  │ - Metadata (source, page, etc.)                                │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    QUERY/RETRIEVAL PHASE                             │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ INPUT: User Question                                           │ │
│  │ "What are the key features of the product?"                    │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Embeddings Model                                               │ │
│  │ - Converts question to vector embedding                        │ │
│  │ - Same model used for document ingestion                       │ │
│  │                                                                │ │
│  │ Output: Question vector                                        │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Vector Store (Retrieval Mode)                                  │ │
│  │ - Performs similarity search                                   │ │
│  │ - Finds top K most relevant chunks (e.g., K=5)                 │ │
│  │ - Uses cosine similarity or other distance metrics             │ │
│  │                                                                │ │
│  │ Output: Top 5 relevant text chunks                             │ │
│  │ [                                                              │ │
│  │   {                                                            │ │
│  │     text: "The product features include...",                   │ │
│  │     score: 0.92,                                               │ │
│  │     metadata: { source: "manual.pdf", page: 3 }                │ │
│  │   },                                                           │ │
│  │   ...                                                          │ │
│  │ ]                                                              │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Context Assembly                                               │ │
│  │ - Combines retrieved chunks into context string               │ │
│  │ - Preserves source metadata                                    │ │
│  │                                                                │ │
│  │ Context: "The product features include... [from manual.pdf]"   │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Retrieval QA Chain                                             │ │
│  │ ┌────────────────────────────────────────────────────────────┐ │ │
│  │ │ System Prompt:                                             │ │ │
│  │ │ "You are an assistant for question-answering tasks.        │ │ │
│  │ │  Use the following pieces of retrieved context to answer   │ │ │
│  │ │  the question. If you don't know the answer, just say      │ │ │
│  │ │  that you don't know, don't try to make up an answer.      │ │ │
│  │ │  ----------------                                           │ │ │
│  │ │  Context: {context}"                                        │ │ │
│  │ └────────────────────────────────────────────────────────────┘ │ │
│  │                                                                │ │
│  │ LLM receives:                                                  │ │
│  │ - System prompt with context                                   │ │
│  │ - User question                                                │ │
│  │                                                                │ │
│  │ LLM generates answer based on retrieved context                │ │
│  └──────────────────┬─────────────────────────────────────────────┘ │
│                     │                                                │
│                     ▼                                                │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ OUTPUT: Generated Answer                                       │ │
│  │ "The key features of the product include AI-powered            │ │
│  │  automation, multi-platform integration, and real-time         │ │
│  │  analytics, as documented in the product manual."              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### Connection Pattern

**Critical RAG Workflow Pattern**:

```
Main data flow:
  Data Source → Vector Store [main connection]

AI capability connections:
  Text Splitter → Document Loader [ai_textSplitter]
  Document Loader → Vector Store [ai_document]
  Embeddings Model → Vector Store [ai_embedding]
```

### Data Flow Summary

**Ingestion Phase**:
1. **Documents** → Document Loader (extracts text)
2. **Text Splitter** → Chunks text via [ai_textSplitter] connection
3. **Embeddings Model** → Generates vectors via [ai_embedding] connection
4. **Vector Store** → Stores embeddings with text and metadata

**Query Phase**:
1. **User Question** → Convert to vector embedding
2. **Vector Store** → Similarity search for relevant chunks
3. **Context Assembly** → Combine retrieved chunks
4. **Retrieval QA Chain** → Generate answer using context
5. **Output** → Return answer to user

### Key Prompts Used

- **Retrieval QA System Prompt**: Instructs LLM to answer based on retrieved context, admits when answer is unknown

---

## Multi-Agent Orchestration Pipeline

**Purpose**: Coordinates multiple specialized AI agents working together to complete complex tasks. Each agent has specific capabilities and can call other agents as tools.

**Location**: Throughout `packages/@n8n/nodes-langchain/nodes/agents/`

**Key Components**:
- Main Orchestrator Agent
- Specialized Sub-agents (AI Agent Tool nodes)
- Shared Memory (optional)
- Tool connections between agents

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                      USER REQUEST                                    │
│  "Research AI trends, fact-check findings, and create a report"      │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              ORCHESTRATOR AGENT (Main Agent)                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ System Message:                                                │ │
│  │ "You are an orchestrator coordinating AI tasks to research     │ │
│  │  topics and generate reports.                                  │ │
│  │                                                                │ │
│  │  Your task is to:                                              │ │
│  │  1. Call the Research Agent Tool to gather information         │ │
│  │  2. Call the Fact-Check Agent Tool to verify findings          │ │
│  │     (require 2+ sources)                                       │ │
│  │  3. Call the Report Writer Agent Tool to create a report       │ │
│  │     under 1,000 words                                          │ │
│  │  4. Return ONLY the final result"                              │ │
│  │                                                                │ │
│  │ Text: "The research topic is: {{ $json.researchTopic }}"       │ │
│  │                                                                │ │
│  │ Available Tools:                                               │ │
│  │ - Research Agent Tool                                          │ │
│  │ - Fact-Check Agent Tool                                        │ │
│  │ - Report Writer Agent Tool                                     │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
              ▼                                   ▼
┌──────────────────────────────┐  ┌──────────────────────────────────┐
│ STEP 1: Research Phase       │  │ Orchestrator decides to call     │
│                              │  │ Research Agent Tool first        │
└──────────────┬───────────────┘  └──────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              RESEARCH AGENT TOOL (Sub-agent)                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ System Message:                                                │ │
│  │ "You are a research specialist. Gather recent, credible        │ │
│  │  information about the topic using available tools."           │ │
│  │                                                                │ │
│  │ Text: "Research this: {{ $fromAI('topic') }}"                  │ │
│  │                                                                │ │
│  │ Tools available:                                               │ │
│  │ - Web Search Tool                                              │ │
│  │ - HTTP Request Tool (APIs)                                     │ │
│  │                                                                │ │
│  │ Agent process:                                                 │ │
│  │ 1. Receives topic from orchestrator via $fromAI               │ │
│  │ 2. Uses web search to find recent articles                     │ │
│  │ 3. Extracts key information                                    │ │
│  │ 4. Returns structured research findings                        │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  Output to Orchestrator:                                             │
│  {                                                                   │
│    "findings": [                                                     │
│      { "source": "TechCrunch", "fact": "AI adoption up 45%..." },   │
│      { "source": "MIT Review", "fact": "New models improve..." }    │
│    ]                                                                 │
│  }                                                                   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ STEP 2: Fact-Checking Phase                                         │
│                                                                      │
│  Orchestrator receives research findings and decides to verify them  │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│            FACT-CHECK AGENT TOOL (Sub-agent)                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ System Message:                                                │ │
│  │ "You are a fact-checker. Verify claims by finding at least    │ │
│  │  2 independent sources. Mark facts as verified or unverified." │ │
│  │                                                                │ │
│  │ Text: "Verify these findings: {{ $fromAI('findings') }}"       │ │
│  │                                                                │ │
│  │ Tools available:                                               │ │
│  │ - Web Search Tool                                              │ │
│  │ - HTTP Request Tool                                            │ │
│  │                                                                │ │
│  │ Agent process:                                                 │ │
│  │ 1. Receives findings from orchestrator via $fromAI            │ │
│  │ 2. For each finding, searches for corroborating sources       │ │
│  │ 3. Counts independent confirmations                           │ │
│  │ 4. Returns verified facts only                                │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  Output to Orchestrator:                                             │
│  {                                                                   │
│    "verified_facts": [                                               │
│      {                                                               │
│        "fact": "AI adoption up 45%",                                 │
│        "sources": ["TechCrunch", "Forbes", "Gartner"],              │
│        "verified": true                                              │
│      }                                                               │
│    ]                                                                 │
│  }                                                                   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ STEP 3: Report Writing Phase                                        │
│                                                                      │
│  Orchestrator has verified facts and calls Report Writer            │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│            REPORT WRITER AGENT TOOL (Sub-agent)                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ System Message:                                                │ │
│  │ "You are a report writer. Create clear, well-structured        │ │
│  │  reports under 1,000 words based on provided facts."           │ │
│  │                                                                │ │
│  │ Text: "Write a report using: {{ $fromAI('verified_facts') }}"  │ │
│  │                                                                │ │
│  │ Agent process:                                                 │ │
│  │ 1. Receives verified facts via $fromAI                        │ │
│  │ 2. Structures information logically                           │ │
│  │ 3. Writes clear, concise report                               │ │
│  │ 4. Ensures word count under 1,000                             │ │
│  │ 5. Returns formatted report                                    │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  Output to Orchestrator:                                             │
│  "# AI Trends Report\n\n## Key Findings\n\n1. AI adoption..."       │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              ORCHESTRATOR FINAL RESPONSE                             │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Returns the complete report to the user                        │ │
│  │                                                                │ │
│  │ Output: "# AI Trends Report\n\n## Key Findings..."             │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### Connection Pattern

```
Connections:
  OpenAI Chat Model → Orchestrator Agent [ai_languageModel]

  Research Agent Tool → Orchestrator Agent [ai_tool]
  Fact-Check Agent Tool → Orchestrator Agent [ai_tool]
  Report Writer Agent Tool → Orchestrator Agent [ai_tool]

  Each sub-agent has its own:
    OpenAI Chat Model → Sub-agent [ai_languageModel]
    Tools → Sub-agent [ai_tool] (Web Search, HTTP, etc.)
```

### Data Flow Summary

1. **User Request** → Orchestrator Agent
2. **Orchestrator** → Calls Research Agent Tool with topic
3. **Research Agent** → Gathers information, returns findings
4. **Orchestrator** → Calls Fact-Check Agent Tool with findings
5. **Fact-Check Agent** → Verifies facts, returns verified data
6. **Orchestrator** → Calls Report Writer Agent Tool with verified facts
7. **Report Writer Agent** → Creates report, returns formatted text
8. **Orchestrator** → Returns final report to user

### Key Prompts Used

- **Orchestrator System Message**: Defines workflow and coordination logic
- **Sub-agent System Messages**: Define each agent's specialty and role
- **$fromAI Expressions**: Pass dynamic data between agents

---

## LangChain Agent Execution Pipeline

**Purpose**: Executes a single LangChain agent with tools, memory, and reasoning cycles.

**Location**: `packages/@n8n/nodes-langchain/nodes/agents/Agent/`

**Key Components**:
- Agent (ReAct, Tools, Conversational, etc.)
- Language Model
- Tools
- Memory (optional)
- Agent Executor

### Pipeline Flow (ReAct Agent Example)

```
┌─────────────────────────────────────────────────────────────────────┐
│                      USER INPUT                                      │
│  "What's the weather in Paris and convert 20°C to Fahrenheit?"      │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│              AGENT INITIALIZATION                                    │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Agent Type: ReAct Agent                                        │ │
│  │                                                                │ │
│  │ System Prompt:                                                 │ │
│  │ "Answer the following questions as best you can. You have     │ │
│  │  access to the following tools:"                               │ │
│  │                                                                │ │
│  │ Available Tools:                                               │ │
│  │ - Weather Tool: Get weather for a location                    │ │
│  │ - Calculator Tool: Perform calculations                        │ │
│  │                                                                │ │
│  │ Memory: Window Buffer Memory (last 5 exchanges)                │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 REASONING CYCLE 1                                    │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ LLM receives:                                                  │ │
│  │ - System prompt with tool descriptions                         │ │
│  │ - User input                                                   │ │
│  │ - Memory context (if any)                                      │ │
│  │                                                                │ │
│  │ LLM generates:                                                 │ │
│  │ {                                                              │ │
│  │   "thought": "I need to get weather for Paris first",         │ │
│  │   "action": "Weather Tool",                                    │ │
│  │   "action_input": "Paris"                                      │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                TOOL EXECUTION 1                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Execute: Weather Tool("Paris")                                 │ │
│  │                                                                │ │
│  │ Tool calls external weather API                                │ │
│  │                                                                │ │
│  │ Returns: "The weather in Paris is 20°C, partly cloudy"         │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 REASONING CYCLE 2                                    │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ LLM receives:                                                  │ │
│  │ - Previous thought and action                                  │ │
│  │ - Tool result: "The weather in Paris is 20°C, partly cloudy"   │ │
│  │                                                                │ │
│  │ Agent scratchpad (history):                                    │ │
│  │ Thought: I need to get weather for Paris first                 │ │
│  │ Action: Weather Tool                                           │ │
│  │ Action Input: Paris                                            │ │
│  │ Observation: The weather in Paris is 20°C, partly cloudy       │ │
│  │                                                                │ │
│  │ LLM generates:                                                 │ │
│  │ {                                                              │ │
│  │   "thought": "Now I need to convert 20°C to Fahrenheit",       │ │
│  │   "action": "Calculator Tool",                                 │ │
│  │   "action_input": "20 * 9/5 + 32"                              │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                TOOL EXECUTION 2                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Execute: Calculator Tool("20 * 9/5 + 32")                      │ │
│  │                                                                │ │
│  │ Calculator performs math                                       │ │
│  │                                                                │ │
│  │ Returns: "68"                                                  │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 REASONING CYCLE 3 (Final)                            │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ LLM receives:                                                  │ │
│  │ - All previous thoughts, actions, and observations             │ │
│  │ - Latest tool result: "68"                                     │ │
│  │                                                                │ │
│  │ Agent scratchpad (full history):                               │ │
│  │ Thought: I need to get weather for Paris first                 │ │
│  │ Action: Weather Tool                                           │ │
│  │ Observation: The weather in Paris is 20°C, partly cloudy       │ │
│  │ Thought: Now I need to convert 20°C to Fahrenheit              │ │
│  │ Action: Calculator Tool                                        │ │
│  │ Observation: 68                                                │ │
│  │                                                                │ │
│  │ LLM generates:                                                 │ │
│  │ {                                                              │ │
│  │   "thought": "I now have all the information needed",          │ │
│  │   "final_answer": "The weather in Paris is 20°C (68°F),        │ │
│  │                    partly cloudy."                             │ │
│  │ }                                                              │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                MEMORY UPDATE (Optional)                              │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │ Store conversation in memory:                                  │ │
│  │ - User: "What's the weather in Paris and convert..."           │ │
│  │ - Assistant: "The weather in Paris is 20°C (68°F)..."          │ │
│  │                                                                │ │
│  │ Memory type: Window Buffer (keeps last 5 exchanges)            │ │
│  └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    FINAL OUTPUT                                      │
│  "The weather in Paris is 20°C (68°F), partly cloudy."              │
└─────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

1. **User Input** → Agent initialization
2. **Agent** → Generates thought and selects action/tool
3. **Tool Execution** → Executes tool, returns observation
4. **Agent** → Receives observation, updates scratchpad
5. **Repeat cycles** → Until agent decides to give final answer
6. **Memory Update** → Stores conversation (optional)
7. **Final Output** → Returns answer to user

### Key Prompts Used

- **ReAct Prefix**: "Answer the following questions as best you can. You have access to the following tools:"
- **ReAct Suffix**: "Begin! Question: {input} Thought:{agent_scratchpad}"
- **Conversational Agent System Message**: Defines assistant personality and capabilities
- **SQL Agent Prefix**: Specialized prompt for database interactions

---

