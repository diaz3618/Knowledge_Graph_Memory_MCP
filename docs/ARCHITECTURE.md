# Architecture Documentation

## Overview

The Knowledge Graph Memory Server is a Model Context Protocol (MCP) server implementation that provides persistent memory capabilities for Claude through a local knowledge graph. It enables Claude to remember information about users across chat sessions by storing and managing entities, relations, and observations in a graph structure.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Claude / Client                         │
│                    (MCP Client Application)                     │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               │ MCP Protocol (stdio/stdio)
                               │
┌──────────────────────────────▼──────────────────────────────────┐
│                    Knowledge Graph MCP Server                   │
│  ┌────────────────────────────────────────────────────────┐     │
│  │              McpServer (SDK Instance)                  │     │
│  │  - Handles MCP Protocol                                │     │
│  │  - Tool Registration & Execution                       │     │
│  │  - Schema Validation (Zod)                             │     │
│  └───────────────────────────┬────────────────────────────┘     │
│                              │                                  │
│  ┌───────────────────────────▼────────────────────────────┐     │
│  │         KnowledgeGraphManager                          │     │
│  │  - Entity Management (CRUD)                            │     │
│  │  - Relation Management (CRUD)                          │     │
│  │  - Observation Management                              │     │
│  │  - Graph Queries (search, open)                        │     │
│  └──────────────────────────┬─────────────────────────────┘     │
│                             │                                   │
└─────────────────────────────┼───────────────────────────────────┘
                              │
                              │ File I/O
                              │
┌─────────────────────────────▼────────────────────────────────────┐
│                    File System Storage                           │
│                     memory.jsonl (JSONL)                         │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │ {"type":"entity","name":"...","entityType":"...",...}   │     │
│  │ {"type":"relation","from":"...","to":"...",...}         │     │
│  │ ...                                                     │     │
│  └─────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. McpServer (SDK Component)

The MCP Server instance handles all protocol-level communication:

- **Transport Layer**: Uses `StdioServerTransport` for stdin/stdout communication
- **Tool Registration**: Registers 9 tools for graph operations
- **Schema Validation**: Uses Zod schemas to validate input/output
- **Request Handling**: Routes tool calls to appropriate manager methods

### 2. KnowledgeGraphManager

The central business logic component that manages the knowledge graph:

```typescript
class KnowledgeGraphManager {
  constructor(memoryFilePath: string)
  
  // Graph Loading & Persistence
  private loadGraph(): Promise<KnowledgeGraph>
  private saveGraph(graph: KnowledgeGraph): Promise<void>
  
  // Entity Operations
  createEntities(entities: Entity[]): Promise<Entity[]>
  deleteEntities(entityNames: string[]): Promise<void>
  
  // Relation Operations
  createRelations(relations: Relation[]): Promise<Relation[]>
  deleteRelations(relations: Relation[]): Promise<void>
  
  // Observation Operations
  addObservations(observations: {...}[]): Promise<{...}[]>
  deleteObservations(deletions: {...}[]): Promise<void>
  
  // Query Operations
  readGraph(): Promise<KnowledgeGraph>
  searchNodes(query: string): Promise<KnowledgeGraph>
  openNodes(names: string[]): Promise<KnowledgeGraph>
}
```

### 3. File Storage System

Uses JSONL (JSON Lines) format for persistent storage:

- **Format**: One JSON object per line
- **Types**: Each line has a `type` field (`entity` or `relation`)
- **Location**: Configurable via `MEMORY_FILE_PATH` environment variable
- **Migration**: Automatic migration from legacy `memory.json` to `memory.jsonl`

## Data Model

### Knowledge Graph Structure

```
┌─────────────────────────────────────────────────────────────┐
│                     KnowledgeGraph                          │
├─────────────────────────────────────────────────────────────┤
│  entities: Entity[]                                         │
│  relations: Relation[]                                      │
└─────────────────────────────────────────────────────────────┘
         │                           │
         │                           │
         ▼                           ▼
┌──────────────────────┐    ┌──────────────────────┐
│       Entity         │    │      Relation        │
├──────────────────────┤    ├──────────────────────┤
│  name: string        │    │  from: string        │
│  entityType: string  │    │  to: string          │
│  observations: []    │    │  relationType: string│
└──────────────────────┘    └──────────────────────┘
         │
         │
         ▼
┌──────────────────────┐
│    Observation       │
├──────────────────────┤
│  content: string     │
│  (stored in array)   │
└──────────────────────┘
```

### Entity

Represents a node in the knowledge graph:

```typescript
interface Entity {
  name: string;           // Unique identifier
  entityType: string;     // Classification (e.g., "person", "organization")
  observations: string[]; // Array of facts about the entity
}
```

**Example**:

```json
{
  "name": "John_Smith",
  "entityType": "person",
  "observations": [
    "Speaks fluent Spanish",
    "Graduated in 2019",
    "Prefers morning meetings"
  ]
}
```

### Relation

Represents a directed edge between entities:

```typescript
interface Relation {
  from: string;        // Source entity name
  to: string;          // Target entity name
  relationType: string; // Relationship type (active voice)
}
```

**Example**:

```json
{
  "from": "John_Smith",
  "to": "Anthropic",
  "relationType": "works_at"
}
```

### Observations

Discrete pieces of information attached to entities:

- **Atomic**: One fact per observation
- **Independent**: Can be added/removed individually
- **String-based**: Simple text storage

## MCP Tools API

The server exposes 9 tools through the MCP protocol:

### Graph Construction Tools

#### 1. create_entities

Creates new entities in the knowledge graph.

**Input**:

```typescript
{
  entities: Array<{
    name: string
    entityType: string
    observations: string[]
  }>
}
```

**Behavior**:

- Ignores entities with existing names (no duplicates)
- Returns only newly created entities

#### 2. create_relations

Creates directed relations between entities.

**Input**:

```typescript
{
  relations: Array<{
    from: string
    to: string
    relationType: string
  }>
}
```

**Behavior**:

- Skips duplicate relations
- Relations stored in active voice
- Returns only newly created relations

#### 3. add_observations

Adds observations to existing entities.

**Input**:

```typescript
{
  observations: Array<{
    entityName: string
    contents: string[]
  }>
}
```

**Behavior**:

- Fails if entity doesn't exist
- Prevents duplicate observations
- Returns added observations per entity

### Graph Modification Tools

#### 4. delete_entities

Removes entities and cascades to relations.

**Input**:

```typescript
{
  entityNames: string[]
}
```

**Behavior**:

- Cascading deletion: removes all relations involving deleted entities
- Silent operation if entity doesn't exist

#### 5. delete_observations

Removes specific observations from entities.

**Input**:

```typescript
{
  deletions: Array<{
    entityName: string
    observations: string[]
  }>
}
```

**Behavior**:

- Silent operation if observation doesn't exist

#### 6. delete_relations

Removes specific relations from the graph.

**Input**:

```typescript
{
  relations: Array<{
    from: string
    to: string
    relationType: string
  }>
}
```

**Behavior**:

- Silent operation if relation doesn't exist

### Graph Query Tools

#### 7. read_graph

Retrieves the entire knowledge graph.

**Input**: None

**Output**: Complete graph with all entities and relations

#### 8. search_nodes

Searches for nodes based on a query string.

**Input**:

```typescript
{
  query: string
}
```

**Search Scope**:

- Entity names
- Entity types
- Observation content

**Output**: Subgraph containing matching entities and relations between them

#### 9. open_nodes

Retrieves specific nodes by name.

**Input**:

```typescript
{
  names: string[]
}
```

**Output**: Subgraph with requested entities and relations between them

## Data Flow

### Tool Execution Flow

```
┌───────┐
│Client │
└───┬───┘
    │ 1. Tool Call Request
    │    (e.g., create_entities)
    ▼
┌────────────┐
│ McpServer  │
└─────┬──────┘
      │ 2. Schema Validation (Zod)
      │
      │ 3. Extract Parameters
      ▼
┌──────────────────────┐
│KnowledgeGraphManager │
└──────────┬───────────┘
           │ 4. Load Graph from File
           │    (memory.jsonl)
           ▼
      ┌─────────┐
      │  File   │
      │ System  │
      └────┬────┘
           │ 5. Parse JSONL
           │
           │ 6. Return KnowledgeGraph
           ▼
┌──────────────────────┐
│KnowledgeGraphManager │
└──────────┬───────────┘
           │ 7. Apply Operation
           │    (create, delete, etc.)
           │
           │ 8. Save Updated Graph
           ▼
      ┌─────────┐
      │  File   │
      │ System  │
      └────┬────┘
           │ 9. Write JSONL
           │
           │ 10. Return Result
           ▼
┌────────────┐
│ McpServer  │
└─────┬──────┘
      │ 11. Format Response
      │     (text + structuredContent)
      ▼
┌───────┐
│Client │
└───────┘
```

### File Storage Flow

#### Writing to Storage

```
KnowledgeGraph
     │
     │ Convert to JSONL
     ▼
┌─────────────────────────────────────┐
│ {"type":"entity",...}               │
│ {"type":"entity",...}               │
│ {"type":"relation",...}             │
│ {"type":"relation",...}             │
└─────────────────────────────────────┘
     │
     │ Write atomically
     ▼
memory.jsonl (File System)
```

#### Reading from Storage

```
memory.jsonl (File System)
     │
     │ Read entire file
     ▼
┌─────────────────────────────────────┐
│ Line 1: {"type":"entity",...}       │
│ Line 2: {"type":"entity",...}       │
│ Line 3: {"type":"relation",...}     │
└─────────────────────────────────────┘
     │
     │ Parse each line
     │ Group by type
     ▼
KnowledgeGraph {
  entities: [...],
  relations: [...]
}
```

## Configuration & Deployment

### Environment Variables

```bash
MEMORY_FILE_PATH="/path/to/custom/memory.jsonl"
```

- **Default**: `memory.jsonl` in server directory
- **Supports**: Absolute and relative paths
- **Backward Compatibility**: Auto-migrates from `memory.json` to `memory.jsonl`

### Deployment Options

#### 1. NPX (Direct Execution)

```bash
npx -y @modelcontextprotocol/server-memory
```

**Characteristics**:

- Quick setup
- Uses npm registry
- Memory stored in npm cache directory

#### 2. Docker Container

```bash
docker run -i -v claude-memory:/app/dist --rm mcp/memory
```

**Characteristics**:

- Isolated environment
- Persistent volume for memory storage
- Reproducible deployments

#### 3. VS Code Integration

Installed via MCP configuration in VS Code:

- `.vscode/mcp.json` (workspace-level)
- User-level MCP configuration

### Build Process

```
Source (TypeScript)
     │
     │ tsc (TypeScript Compiler)
     ▼
Compiled (JavaScript in dist/)
     │
     │ chmod +x (Make executable)
     ▼
Executable (dist/index.js with shebang)
     │
     │ Docker Build (Optional)
     ▼
Container Image (mcp/memory)
```

## Communication Protocol

### MCP Protocol

The server uses the Model Context Protocol with stdio transport:

```
┌─────────────────────────────────────────────────┐
│              MCP Message Format                 │
├─────────────────────────────────────────────────┤
│  Request:                                       │
│  {                                              │
│    "jsonrpc": "2.0",                            │
│    "id": 1,                                     │
│    "method": "tools/call",                      │
│    "params": {                                  │
│      "name": "create_entities",                 │
│      "arguments": { ... }                       │
│    }                                            │
│  }                                              │
│                                                 │
│  Response:                                      │
│  {                                              │
│    "jsonrpc": "2.0",                            │
│    "id": 1,                                     │
│    "result": {                                  │
│      "content": [{ "type": "text", ... }],      │
│      "structuredContent": { ... }               │
│    }                                            │
│  }                                              │
└─────────────────────────────────────────────────┘
```

### Transport Layer

- **Type**: stdio (Standard Input/Output)
- **Direction**: Bidirectional
- **Format**: JSON-RPC 2.0
- **Benefits**:
  - Universal compatibility
  - No network configuration required
  - Process isolation

## Error Handling

### Entity Not Found

```typescript
// addObservations throws when entity doesn't exist
throw new Error(`Entity with name ${entityName} not found`);
```

### File System Errors

```typescript
// loadGraph handles missing file gracefully
if (error.code === "ENOENT") {
  return { entities: [], relations: [] }; // Empty graph
}
throw error; // Re-throw other errors
```

### Silent Failures

Several operations fail silently:

- Deleting non-existent entities
- Deleting non-existent observations
- Deleting non-existent relations

**Rationale**: Idempotency and convenience in batch operations

## Testing Strategy

### Test Structure

```
__tests__/
├── knowledge-graph.test.ts  (Core functionality)
└── file-path.test.ts        (Configuration & migration)
```

### Coverage Areas

1. **Entity Management**
   - Creation with duplicate prevention
   - Deletion with cascade
   - Empty array handling

2. **Relation Management**
   - Creation with duplicate prevention
   - Deletion
   - Cascade on entity deletion

3. **Observation Management**
   - Addition with duplicate prevention
   - Deletion
   - Non-existent entity handling

4. **Query Operations**
   - Full graph reading
   - Search by name/type/content
   - Open specific nodes
   - Relation filtering

5. **File Persistence**
   - JSONL format validation
   - Cross-instance persistence
   - Migration from legacy format

6. **Configuration**
   - Environment variable handling
   - Path resolution (absolute/relative)
   - Backward compatibility

### Test Tools

- **Framework**: Vitest
- **Coverage**: v8 provider
- **Isolation**: Temporary files per test
- **Cleanup**: Automatic file deletion after each test

## Performance Considerations

### Memory Management

- **Full Graph Loading**: Entire graph loaded into memory on each operation
- **Trade-off**: Simplicity vs. scalability
- **Suitable For**: Small to medium-sized graphs (< 10,000 nodes)

### File I/O

- **Strategy**: Read all, modify, write all
- **Atomic Writes**: Full file replacement (not append)
- **Consistency**: Strong (file-level locking by OS)

### Search Performance

```typescript
// O(n) linear search through all entities
const filteredEntities = graph.entities.filter(e => 
  e.name.includes(query) ||
  e.entityType.includes(query) ||
  e.observations.some(o => o.includes(query))
);
```

**Characteristics**:

- No indexing
- Case-insensitive
- Substring matching

## Security Considerations

### File System Access

- **Scope**: Local file system only
- **Path Validation**: Environment variable controlled
- **Isolation**: Per-user memory files

### Input Validation

- **Schema Validation**: Zod schemas enforce type safety
- **SQL Injection**: N/A (no database)
- **Path Traversal**: Limited by environment configuration

### Data Privacy

- **Storage**: Local file system
- **Transmission**: stdio (no network)
- **Encryption**: Not implemented (file-level encryption possible via OS)

## Extension Points

### Custom Storage Backends

The `KnowledgeGraphManager` can be extended to support different storage:

```typescript
class DatabaseKnowledgeGraphManager extends KnowledgeGraphManager {
  private async loadGraph(): Promise<KnowledgeGraph> {
    // Custom database query
  }
  
  private async saveGraph(graph: KnowledgeGraph): Promise<void> {
    // Custom database write
  }
}
```

### Enhanced Search

Current search is basic substring matching. Possible enhancements:

- **Vector Embeddings**: Semantic search
- **Graph Traversal**: BFS/DFS queries
- **Aggregations**: Count, group by type
- **Indexing**: B-tree or hash indexes

### Additional Tools

The MCP server can register additional tools:

```typescript
server.registerTool(
  "analyze_graph",
  {
    title: "Analyze Graph",
    description: "Get statistics about the knowledge graph",
    inputSchema: {},
    outputSchema: { ... }
  },
  async () => {
    // Implementation
  }
);
```

## Migration & Backward Compatibility

### Legacy Format Migration

The system automatically migrates from the old JSON format to JSONL:

```
Before:
memory.json (JSON object)

After:
memory.jsonl (JSON Lines)
```

**Process**:

1. Check for `memory.json` existence
2. Check for `memory.jsonl` absence
3. Rename file if both conditions met
4. Log migration to stderr

**Benefits**:

- Zero user intervention
- One-time operation
- Preserves all data

## Usage Patterns

### Typical Workflow

1. **Initialization**: Claude retrieves memory with `read_graph` or `search_nodes`
2. **Conversation**: User interacts with Claude
3. **Information Gathering**: Claude identifies new facts
4. **Memory Update**: Claude creates/updates entities, relations, observations
5. **Verification**: Optionally read back to confirm updates

### Example Scenario

```
User: "Hi, I'm John Smith and I work at Anthropic"

Claude Process:
1. search_nodes("John Smith")  # Check if known
2. create_entities([{
     name: "John_Smith",
     entityType: "person",
     observations: []
   }])
3. create_entities([{
     name: "Anthropic",
     entityType: "organization",
     observations: []
   }])
4. create_relations([{
     from: "John_Smith",
     to: "Anthropic",
     relationType: "works_at"
   }])

Next Conversation:
1. search_nodes("John")
2. [Retrieves John_Smith entity with work relation]
3. "Hi John! I remember you work at Anthropic..."
```

## Best Practices

### Entity Naming

- Use underscores for spaces: `John_Smith`
- Be consistent with casing
- Use descriptive, unique identifiers

### Relation Types

- Always use active voice: `works_at`, `knows`, `manages`
- Be specific: `manages` > `works_with`
- Keep consistent naming conventions

### Observations

- One fact per observation
- Atomic and independent
- Include context when needed
- Examples:
  - ✅ "Prefers email communication"
  - ✅ "Graduated from MIT in 2019"
  - ❌ "Likes coffee and works remotely" (two facts)

### System Prompts

Configure Claude's behavior with system prompts:

```
Follow these steps for each interaction:

1. User Identification:
   - Assume interaction with default_user
   - Proactively identify user if unknown

2. Memory Retrieval:
   - Begin with "Remembering..." and retrieve relevant info
   - Refer to knowledge graph as "memory"

3. Memory Attention:
   - Watch for: Identity, Behaviors, Preferences, Goals, Relationships

4. Memory Update:
   - Create entities for recurring items
   - Connect with relations
   - Store facts as observations
```

## Monitoring & Debugging

### Logging

The server logs to stderr:

```typescript
console.error("Knowledge Graph MCP Server running on stdio");
console.error("DETECTED: Found legacy memory.json file...");
console.error("COMPLETED: Successfully migrated...");
```

**Rationale**: stdout reserved for MCP protocol messages

### Debugging Tools

1. **Read Graph**: Inspect entire state
2. **Search Nodes**: Verify entity creation
3. **File Inspection**: Directly read `memory.jsonl`

### Common Issues

#### Issue: Memory not persisting

**Cause**: Wrong file path or permissions

**Solution**: Check `MEMORY_FILE_PATH` and file permissions

#### Issue: Duplicate entities created

**Cause**: Inconsistent naming (e.g., "John Smith" vs "John_Smith")

**Solution**: Standardize entity naming conventions

#### Issue: Relations not appearing

**Cause**: Referenced entities don't exist yet

**Solution**: Create entities before creating relations

## Conclusion

The Knowledge Graph Memory Server provides a robust, file-based persistent memory solution for Claude through the Model Context Protocol. Its simple architecture, comprehensive API, and JSONL storage format make it easy to understand, deploy, and extend. The graph-based data model naturally represents relationships and facts, enabling Claude to maintain context across conversations and provide personalized interactions.

### Key Strengths

- ✅ Simple, file-based storage
- ✅ Full graph query capabilities
- ✅ Idempotent operations
- ✅ Multiple deployment options
- ✅ Comprehensive test coverage
- ✅ Backward compatible

### Future Enhancements

- 🔄 Expand compatibility (gemini, codex, cursor, etc)
- 🔄 Advanced search with embeddings
- 🔄 Alternative storage backends
- 🔄 Multi-user support with authentication
- 🔄 Multi-workspace support for multiple projects
