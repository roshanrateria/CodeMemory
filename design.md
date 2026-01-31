# Design Document: CodeMemory - Living Codebase Intelligence System

## Overview

CodeMemory is a VS Code extension that provides AI-powered codebase understanding through temporal intelligence and knowledge graph construction. The system addresses the critical problem of knowledge decay in software development teams by creating a living, evolving understanding of codebases that captures not just what code does, but why decisions were made, who made them, and how they evolved over time.

The architecture follows a multi-layered approach with clear separation between the VS Code extension host, WebView-based user interface, knowledge graph engine, temporal analysis system, and dual AI provider backend. This design enables the system to achieve its ambitious goals of reducing onboarding time from 3 months to 3 weeks while maintaining enterprise-grade security and performance.

## Architecture

The system employs a layered architecture with the following key components:

```mermaid
graph TB
    subgraph "VS Code Extension Host"
        EXT[Extension Main Process]
        API[VS Code API Integration]
        CMD[Command Palette Integration]
    end

    subgraph "User Interface Layer"
        WV[WebView Chat Interface]
        UI[React-based UI Components]
        MSG[Message Passing System]
    end

    subgraph "Core Intelligence Engine"
        KG[Knowledge Graph Engine]
        TI[Temporal Intelligence Processor]
        QE[Query Engine]
        AH[Anti-Hallucination Controller]
    end

    subgraph "Agent Tools Layer"
        FS[File System Tools]
        GIT[Git Integration Tools]
        CMD_EXEC[Command Execution Tools]
        PM[Process Manager]
    end

    subgraph "AI Provider Layer"
        GROQ[Groq Moonshot AI Kimi-K2]
        GEMINI[Gemini Fallback]
        ROUTER[Provider Router]
    end

    subgraph "Data Persistence"
        KG_JSON[knowledge_graph.json]
        CONFIG[User Configuration]
        CACHE[Response Cache]
    end

    EXT --> WV
    WV --> MSG
    MSG --> KG
    KG --> TI
    TI --> QE
    QE --> AH
    AH --> ROUTER
    ROUTER --> GROQ
    ROUTER --> GEMINI

    KG --> FS
    KG --> GIT
    KG --> CMD_EXEC
    CMD_EXEC --> PM

    KG --> KG_JSON
    EXT --> CONFIG
    QE --> CACHE
```

### Component Responsibilities

**Extension Host Layer**: Manages VS Code integration, command registration, and lifecycle management. Handles activation, deactivation, and resource cleanup.

**User Interface Layer**: Provides the WebView-based chat interface with React components for rich interaction. Implements secure message passing between the extension and WebView contexts.

**Core Intelligence Engine**: The heart of the system, containing the knowledge graph engine, temporal intelligence processor, query engine, and anti-hallucination controller working in concert.

**Agent Tools Layer**: Provides the 10 core tools for file operations, git integration, and command execution, managed by the process manager for long-running operations.

**AI Provider Layer**: Implements the dual provider architecture with intelligent routing and fallback capabilities.

**Data Persistence**: Manages all persistent storage including the knowledge graph, user configuration, and response caching.

## Components and Interfaces

### Knowledge Graph Engine

The Knowledge Graph Engine serves as the central intelligence component, constructing and maintaining a temporal knowledge graph from repository data.

**Core Data Structure**:
```typescript
interface KnowledgeNode {
  id: string;
  type: 'file' | 'commit' | 'author' | 'decision' | 'issue' | 'pr';
  metadata: Record<string, any>;
  timestamp: Date;
  relationships: Relationship[];
}

interface Relationship {
  target: string;
  type: 'modifies' | 'authored_by' | 'references' | 'depends_on' | 'implements';
  weight: number;
  temporal_context: TemporalContext;
}

interface TemporalContext {
  created_at: Date;
  last_modified: Date;
  evolution_pattern: 'stable' | 'evolving' | 'deprecated';
  decision_rationale?: string;
}
```

**Key Operations**:
- `buildFromRepository(repoPath: string): Promise<KnowledgeGraph>`
- `updateFromChanges(changes: GitChange[]): Promise<void>`
- `queryRelationships(nodeId: string, depth: number): Promise<Node[]>`
- `findExperts(filePattern: string): Promise<Author[]>`
- `getDecisionHistory(filePath: string): Promise<Decision[]>`

### Temporal Intelligence Processor

Analyzes git history, commit messages, and PR discussions to extract decision rationale and evolution patterns.

**Analysis Pipeline**:
1. **Commit Message Analysis**: Uses NLP to extract decision rationale from commit messages
2. **PR Discussion Mining**: Analyzes PR comments and discussions for context
3. **Code Evolution Tracking**: Identifies patterns in how code evolves over time
4. **Expert Identification**: Determines subject matter experts based on contribution patterns
5. **Decision Context Preservation**: Links current code state to historical decisions

**Interface**:
```typescript
interface TemporalIntelligenceProcessor {
  analyzeCommitHistory(repoPath: string): Promise<CommitAnalysis[]>;
  extractDecisionRationale(commit: GitCommit): Promise<DecisionContext>;
  identifyEvolutionPatterns(filePath: string): Promise<EvolutionPattern>;
  findSubjectMatterExperts(component: string): Promise<Expert[]>;
  preserveDecisionContext(decision: Decision): Promise<void>;
}
```

### Anti-Hallucination Controller

Implements multiple techniques to prevent AI hallucinations and ensure responses are grounded in actual codebase data.

**Grounding Techniques**:
1. **Source Attribution**: Every response must cite specific files, commits, or documentation
2. **Confidence Scoring**: Assigns confidence scores to responses based on available evidence
3. **Fact Verification**: Cross-references claims against the knowledge graph
4. **Uncertainty Acknowledgment**: Explicitly states when information is uncertain or missing
5. **Retrieval-Augmented Generation**: Grounds responses in retrieved codebase context

**Implementation**:
```typescript
interface AntiHallucinationController {
  validateResponse(response: string, context: QueryContext): Promise<ValidationResult>;
  addSourceAttribution(response: string, sources: Source[]): string;
  calculateConfidenceScore(response: string, evidence: Evidence[]): number;
  detectUncertainty(query: string, availableData: KnowledgeGraph): UncertaintyLevel;
}
```

### WebView Chat Interface

Provides a rich, interactive chat interface within VS Code using the WebView API and React components.

**Key Features**:
- Syntax-highlighted code blocks
- Interactive file navigation
- Progress indicators for long-running operations
- Message history persistence
- Rich formatting support

**Message Passing Protocol**:
```typescript
interface ExtensionMessage {
  type: 'query' | 'file_operation' | 'git_operation' | 'config_update';
  payload: any;
  requestId: string;
}

interface WebViewMessage {
  type: 'response' | 'progress' | 'error' | 'file_content';
  payload: any;
  requestId: string;
}
```

### Agent Tools System

Provides 10 core tools that enable the AI to perform complex operations across the codebase.

**Tool Categories**:

1. **File System Tools**:
   - `readFile(path: string): Promise<string>`
   - `writeFile(path: string, content: string): Promise<void>`
   - `searchFiles(pattern: string): Promise<string[]>`
   - `getFileMetadata(path: string): Promise<FileMetadata>`

2. **Git Integration Tools**:
   - `getCommitHistory(filePath?: string): Promise<GitCommit[]>`
   - `getBlameInfo(filePath: string): Promise<BlameInfo[]>`
   - `getBranchInfo(): Promise<BranchInfo>`
   - `getDiffInfo(commit1: string, commit2: string): Promise<DiffInfo>`

3. **Command Execution Tools**:
   - `executeCommand(command: string): Promise<CommandResult>`
   - `executeLongRunningCommand(command: string): Promise<ProcessHandle>`

**Process Manager**: Handles long-running commands asynchronously to prevent UI blocking.

### Dual AI Provider System

Implements a robust dual provider architecture with intelligent routing and fallback capabilities.

**Provider Configuration**:
```typescript
interface AIProvider {
  name: 'groq' | 'gemini';
  endpoint: string;
  apiKey: string;
  maxTokens: number;
  rateLimits: RateLimit;
  healthCheck(): Promise<boolean>;
}

interface ProviderRouter {
  selectProvider(query: QueryContext): Promise<AIProvider>;
  executeWithFallback(query: string, context: QueryContext): Promise<AIResponse>;
  handleProviderFailure(provider: AIProvider, error: Error): Promise<void>;
}
```

**Routing Logic**:
- Primary: Groq Moonshot AI Kimi-K2 for general queries
- Fallback: Gemini for when Groq is unavailable
- Load balancing based on response times and rate limits
- Automatic failover with context preservation

## Data Models

### Knowledge Graph Schema

The knowledge graph uses a flexible JSON schema stored in `.codememory/knowledge_graph.json`:

```typescript
interface KnowledgeGraph {
  version: string;
  created_at: Date;
  last_updated: Date;
  repository: RepositoryInfo;
  nodes: Map<string, KnowledgeNode>;
  relationships: Relationship[];
  metadata: GraphMetadata;
}

interface RepositoryInfo {
  path: string;
  remote_url?: string;
  branch: string;
  last_commit: string;
  total_commits: number;
  contributors: Contributor[];
}

interface Contributor {
  name: string;
  email: string;
  commits: number;
  expertise_areas: string[];
  activity_pattern: ActivityPattern;
}
```

### Onboarding Data Model

```typescript
interface OnboardingProfile {
  user_id: string;
  experience_level: 'junior' | 'mid' | 'senior';
  technology_background: string[];
  learning_preferences: LearningPreference[];
  progress: OnboardingProgress;
  personalized_path: LearningPath;
}

interface LearningPath {
  phases: LearningPhase[];
  estimated_duration: number;
  current_phase: number;
  completion_percentage: number;
}
```

### Query Context Model

```typescript
interface QueryContext {
  user_query: string;
  current_file?: string;
  selected_text?: string;
  workspace_context: WorkspaceContext;
  conversation_history: Message[];
  user_profile: OnboardingProfile;
}

interface WorkspaceContext {
  open_files: string[];
  recent_changes: GitChange[];
  current_branch: string;
  uncommitted_changes: boolean;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

### Property 1: Knowledge Graph Construction Completeness
*For any* repository with git history, commit messages, and PR discussions, when the system analyzes the codebase, the resulting knowledge graph should contain nodes for all major entities (files, commits, authors, decisions) and relationships linking code decisions to authors, timestamps, and file locations.
**Validates: Requirements 1.1, 6.1, 6.2**

### Property 2: Anti-Hallucination Grounding
*For any* query about code decisions or codebase information, the system's response should be grounded in actual repository data (commits, files, documentation) and should not fabricate non-existent code patterns, files, or decisions.
**Validates: Requirements 1.2, 1.3**

### Property 3: Incremental Update Consistency
*For any* code change in a repository, when the knowledge graph is updated, only the affected nodes and relationships should be modified, and the resulting graph should remain consistent with the new repository state.
**Validates: Requirements 1.4, 6.3, 8.4**

### Property 4: Temporal Intelligence Preservation
*For any* code decision or change, the system should preserve and link the temporal context including WHY decisions were made, WHO made them, WHEN they occurred, and HOW they relate to the current code state.
**Validates: Requirements 1.5, 7.1, 7.2, 7.5**

### Property 5: WebView Message Passing Round Trip
*For any* message sent from the WebView to the extension, the message should be processed correctly and a corresponding response should be received back in the WebView with the same request ID.
**Validates: Requirements 2.2, 2.4**

### Property 6: VS Code API Integration Consistency
*For any* file operation requested through the agent tools, the operation should be executed using VS Code's file system APIs and should affect the actual workspace files visible in the VS Code interface.
**Validates: Requirements 2.3, 2.4**

### Property 7: Data Persistence Round Trip
*For any* user preferences, session state, or knowledge graph data, after saving and restarting VS Code, the restored data should be equivalent to the original data.
**Validates: Requirements 2.5, 6.4, 9.1, 9.2**

### Property 8: Agent Tools Completeness
*For any* required operation type (file operations, git operations, command execution), the agent tools should provide the necessary capabilities to perform that operation successfully.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 9: Multi-Tool Orchestration
*For any* multi-step operation requiring multiple agent tools, the system should coordinate the tools in the correct sequence and each step should complete successfully before the next begins.
**Validates: Requirements 3.4**

### Property 10: Asynchronous Process Management
*For any* long-running command, the process manager should execute it asynchronously without blocking the user interface, and the command should complete successfully.
**Validates: Requirements 3.5**

### Property 11: Provider Failover Continuity
*For any* conversation context, when the primary AI provider fails and the system switches to the fallback provider, the conversation context and user experience should remain continuous and uninterrupted.
**Validates: Requirements 4.3, 4.4**

### Property 12: Manual Provider Selection Respect
*For any* user-configured AI provider preference, the system should use the selected provider for queries and respect the user's choice until manually changed.
**Validates: Requirements 4.5**

### Property 13: Personalized Learning Path Generation
*For any* completed onboarding questionnaire, the system should generate a customized learning path that matches the user's experience level, technology background, and learning preferences.
**Validates: Requirements 5.2**

### Property 14: Expert Identification Accuracy
*For any* code area or component, the expert identification system should identify contributors with the highest expertise based on contribution patterns, commit frequency, and code ownership.
**Validates: Requirements 5.3**

### Property 15: Predictive Context Relevance
*For any* user query or current context, the system's file predictions and next step suggestions should be relevant to the user's current task and codebase context.
**Validates: Requirements 5.4**

### Property 16: Adaptive Recommendation Evolution
*For any* user interaction pattern, the onboarding accelerator should adapt its recommendations to better match the user's demonstrated preferences and progress.
**Validates: Requirements 5.5**

### Property 17: Knowledge Graph Query Traversal
*For any* relationship query on the knowledge graph, the system should provide correct traversal capabilities that return all connected nodes within the specified depth and relationship types.
**Validates: Requirements 6.5**

### Property 18: Knowledge Preservation Across Contributors
*For any* decision context or rationale created by a team member, the knowledge should remain accessible and accurate even after that team member is no longer active in the repository.
**Validates: Requirements 7.3**

### Property 19: Evolution Pattern Recognition
*For any* codebase with sufficient history, the temporal intelligence should identify meaningful patterns in code evolution and decision-making that reflect actual development trends.
**Validates: Requirements 7.4**

### Property 20: Progress Reporting Accuracy
*For any* long-running operation like knowledge graph construction, the system should provide accurate progress feedback that reflects the actual completion percentage.
**Validates: Requirements 8.3**

### Property 21: Resource Management Cleanup
*For any* memory usage scenario where thresholds are exceeded, the system should implement cleanup strategies that free memory while preserving essential functionality.
**Validates: Requirements 8.5**

### Property 22: Data Recovery Resilience
*For any* detected data corruption, the system should successfully detect the corruption and initiate recovery procedures that restore functionality.
**Validates: Requirements 9.3**

### Property 23: Backup and Restore Integrity
*For any* knowledge graph backup, the backup should be restorable and should produce a knowledge graph equivalent to the original.
**Validates: Requirements 9.4**

### Property 24: Export Import Portability
*For any* knowledge graph export, when imported on a different machine, the imported knowledge graph should be functionally equivalent to the original.
**Validates: Requirements 9.5**

### Property 25: Local Processing Privacy
*For any* codebase analysis operation, all source code processing should occur locally without transmitting proprietary code content to external services.
**Validates: Requirements 10.1**

### Property 26: Query Anonymization Security
*For any* query sent to AI providers, the query should be properly anonymized to remove proprietary code content while preserving the semantic meaning necessary for response generation.
**Validates: Requirements 10.2**

### Property 27: Secure Storage Protection
*For any* persistent data stored by the system, the data should be stored using secure mechanisms that protect against unauthorized access.
**Validates: Requirements 10.3**

### Property 28: User Privacy Control Effectiveness
*For any* user request to delete or modify their data retention settings, the system should successfully implement the requested changes and provide confirmation.
**Validates: Requirements 10.4**

## Error Handling

The system implements comprehensive error handling across all layers:

### Knowledge Graph Errors
- **Corruption Detection**: Validates graph integrity on load and during operations
- **Recovery Mechanisms**: Automatic backup restoration and incremental rebuilding
- **Graceful Degradation**: Continues operation with partial knowledge when full graph is unavailable

### AI Provider Errors
- **Automatic Failover**: Seamless switching between Groq and Gemini providers
- **Rate Limit Handling**: Intelligent backoff and request queuing
- **Response Validation**: Ensures responses meet quality and grounding standards

### File System Errors
- **Permission Handling**: Graceful handling of file access restrictions
- **Path Validation**: Prevents access to files outside the workspace
- **Atomic Operations**: Ensures file operations complete fully or not at all

### Git Integration Errors
- **Repository State Validation**: Handles detached HEAD, merge conflicts, and corrupted repositories
- **Network Failures**: Graceful handling of remote repository access issues
- **History Parsing Errors**: Robust parsing of malformed commit messages and metadata

### WebView Communication Errors
- **Message Timeout Handling**: Automatic retry and user notification for failed messages
- **Context Synchronization**: Maintains consistency between extension and WebView state
- **Resource Loading Failures**: Fallback mechanisms for failed resource loads

## Testing Strategy

The CodeMemory system employs a comprehensive dual testing approach combining unit tests for specific scenarios and property-based tests for universal correctness guarantees.

### Property-Based Testing Configuration

**Testing Framework**: The system uses `fast-check` for TypeScript/JavaScript property-based testing, configured to run a minimum of 100 iterations per property test to ensure comprehensive input coverage.

**Test Organization**: Each correctness property from the design document is implemented as a single property-based test, tagged with the format: **Feature: codememory, Property {number}: {property_text}**

**Property Test Examples**:

```typescript
// Property 1: Knowledge Graph Construction Completeness
test('Knowledge graph construction from repository data', () => {
  fc.assert(fc.property(
    repositoryGenerator(), // Generates repositories with various git histories
    async (repo) => {
      const knowledgeGraph = await buildFromRepository(repo.path);

      // Verify all major entities are present
      expect(knowledgeGraph.hasNodesForAllCommits(repo.commits)).toBe(true);
      expect(knowledgeGraph.hasNodesForAllAuthors(repo.authors)).toBe(true);
      expect(knowledgeGraph.hasNodesForAllFiles(repo.files)).toBe(true);

      // Verify relationships are properly linked
      expect(knowledgeGraph.hasValidRelationships()).toBe(true);
    }
  ), { numRuns: 100 });
});

// Property 2: Anti-Hallucination Grounding
test('Responses grounded in actual repository data', () => {
  fc.assert(fc.property(
    repositoryGenerator(),
    queryGenerator(),
    async (repo, query) => {
      const response = await queryCodebase(repo, query);

      // Verify response is grounded in actual data
      expect(response.hasSourceAttribution()).toBe(true);
      expect(response.referencesOnlyExistingFiles(repo)).toBe(true);
      expect(response.referencesOnlyExistingCommits(repo)).toBe(true);
    }
  ), { numRuns: 100 });
});
```

### Unit Testing Strategy

**Complementary Coverage**: Unit tests focus on specific examples, edge cases, and integration points that property tests cannot easily cover:

- **Specific Configuration Scenarios**: Testing specific AI provider configurations
- **Error Condition Handling**: Testing specific error scenarios and recovery paths
- **Integration Points**: Testing VS Code API integration with specific mock scenarios
- **Edge Cases**: Testing boundary conditions like empty repositories or corrupted data

**Unit Test Examples**:

```typescript
// Specific example: Empty repository handling
test('handles empty repository gracefully', async () => {
  const emptyRepo = createEmptyRepository();
  const knowledgeGraph = await buildFromRepository(emptyRepo.path);

  expect(knowledgeGraph.nodes.size).toBe(0);
  expect(knowledgeGraph.isValid()).toBe(true);
});

// Integration test: VS Code API integration
test('integrates with VS Code file system APIs', async () => {
  const mockVSCode = createMockVSCodeAPI();
  const fileOp = new FileSystemTool(mockVSCode);

  await fileOp.readFile('test.ts');

  expect(mockVSCode.workspace.fs.readFile).toHaveBeenCalledWith(
    expect.objectContaining({ path: expect.stringContaining('test.ts') })
  );
});
```

### Testing Coverage Requirements

**Property Test Coverage**: Every correctness property (Properties 1-28) must have a corresponding property-based test that validates the universal behavior across generated inputs.

**Unit Test Coverage**: Critical paths, error conditions, and integration points must have unit test coverage to complement property-based testing.

**Integration Test Coverage**: End-to-end workflows including onboarding, knowledge graph construction, and query processing must be tested with realistic scenarios.

**Performance Test Coverage**: While not part of property-based testing, performance characteristics must be validated through dedicated performance tests for large repositories and high query volumes.

The dual testing approach ensures both correctness (through property-based testing) and reliability (through unit and integration testing), providing comprehensive validation of the CodeMemory system's complex functionality.
