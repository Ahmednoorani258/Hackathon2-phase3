# Research: AI-Powered Todo Chatbot

## Phase 0: Architecture Research

### OpenAI Agents SDK Integration
- **Decision**: Use OpenAI Assistant API with custom tools instead of deprecated Agents SDK
- **Rationale**: OpenAI has deprecated the Agents SDK in favor of Assistants API which provides better tool integration and state management
- **Alternatives considered**: OpenAI Functions API, LangChain, custom agent framework

### MCP (Model-Context Protocol) Implementation
- **Decision**: Implement MCP server using Official MCP SDK to expose task operations as tools
- **Rationale**: MCP provides standardized way to expose backend functionality while maintaining stateless architecture as required by constitution
- **Alternatives considered**: Direct function calling, REST API integration, GraphQL mutations

### Frontend Integration with OpenAI ChatKit
- **Decision**: Use OpenAI's Chat Completions API with frontend components instead of ChatKit
- **Rationale**: ChatKit may not provide the customization needed for integration with existing Next.js auth system
- **Alternatives considered**: Custom chat UI, third-party chat libraries, OpenAI Playground components

### State Management Architecture
- **Decision**: Implement conversation state persistence in PostgreSQL with FastAPI managing state retrieval
- **Rationale**: Required by constitution to maintain stateless architecture with no memory storage
- **Alternatives considered**: Redis caching, in-memory stores, file-based persistence

### Authentication Flow
- **Decision**: Reuse Better Auth + JWT from Phase II with JWT passed in API headers
- **Rationale**: Required by constitution to reuse existing authentication without modification
- **Alternatives considered**: OAuth tokens, session cookies, custom auth headers

## Phase 1: Technical Implementation Research

### Backend Architecture
- FastAPI endpoint for chat interactions with JWT authentication middleware
- OpenAI Assistant service that connects to custom tools via MCP
- MCP server implementation for task operations following stateless principles
- SQLModel models for conversations and messages with proper relationships
- Rate limiting middleware implementation using slowapi or similar

### Frontend Architecture
- Custom chat UI components using Next.js and Tailwind CSS
- JWT token passing via Authorization header to backend APIs
- Integration with existing Better Auth authentication state
- Message streaming implementation for real-time responses

### Data Models
- Conversation model with user_id foreign key for isolation
- Message model with conversation_id relationship and sender type
- TaskOperation model to track AI-identified operations
- Proper indexing on user_id and conversation_id for performance

### Security Considerations
- Input validation and sanitization for all user messages
- SQL injection prevention via SQLModel parameterized queries
- Rate limiting at 100 requests/minute per IP as specified
- JWT validation on all protected endpoints
- MCP tool authentication validation

### OpenAI Integration Patterns
- **Decision**: Use OpenAI Assistants API with custom tools for task operations
- **Rationale**: Provides best integration with function calling for our MCP tools
- **Implementation**: Create assistant with tools that map to our MCP task operations

### MCP Server Implementation
- **Decision**: Use Official MCP SDK to create standardized tool server
- **Rationale**: Ensures compliance with MCP specification and proper tool governance
- **Implementation**: Create MCP server that exposes create_task, list_tasks, update_task, delete_task, complete_task tools

## Key Findings

1. **OpenAI Assistants API**: Recommended approach over deprecated Agents SDK for better tool integration
2. **MCP Tool Design**: Each basic task operation needs to be exposed as a separate MCP tool with proper authentication validation
3. **State Management**: Conversation state must be retrieved from DB for each interaction to maintain statelessness
4. **Authentication Integration**: JWT tokens must be passed through the entire stack from frontend to MCP tools
5. **Performance**: Need to implement proper timeout handling and error recovery for AI processing
6. **Security**: MCP tools must validate user permissions on every call to maintain user isolation