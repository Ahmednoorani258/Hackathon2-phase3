# Tasks: AI-Powered Todo Chatbot

## Phase 1: Setup and Project Initialization

- [ ] T001 Create backend directory structure: src/models, src/routes, src/services, src/middleware
- [ ] T002 Create frontend directory structure: src/components/chat, src/app/chat, src/lib
- [ ] T003 Install backend dependencies: fastapi, uvicorn, openai, fastapi-mcp, sqlmodel, psycopg2-binary, python-jose[cryptography], passlib[bcrypt]
- [ ] T004 Install frontend dependencies: react, next, tailwindcss, @types/react, @types/node
- [ ] T005 Set up database migration tool (alembic) for Neon PostgreSQL

## Phase 2: Foundational Components

- [ ] T006 [P] Create SQLModel models for Conversation, Message, and TaskOperation entities in backend/src/models/conversation.py
- [ ] T007 [P] Create database connection setup in backend/src/db.py with Neon PostgreSQL
- [ ] T008 [P] Create JWT authentication middleware in backend/src/middleware/auth.py using existing Better Auth secrets
- [ ] T009 [P] Create rate limiting middleware in backend/src/middleware/rate_limit.py (100 requests/minute per IP)
- [ ] T010 [P] Create conversation service in backend/src/services/conversation_service.py with CRUD operations
- [ ] T011 [P] Create API client utility in frontend/src/lib/api.ts with JWT token handling
- [ ] T012 [P] Create authentication utility in frontend/src/lib/auth.ts to integrate with existing Better Auth

## Phase 3: User Story 1 - Natural Language Task Management (Priority: P1)

**Story Goal**: Implement core functionality allowing users to manage tasks using natural language in a chat interface.

**Independent Test**: Can be fully tested by logging in, starting a chat session, and using natural language to create, list, update, complete, and delete tasks, verifying all operations persist correctly in the database.

- [ ] T013 [US1] Create frontend chat interface component in frontend/src/components/chat/ChatInterface.tsx with message display and input
- [ ] T014 [US1] Create frontend chat page in frontend/src/app/chat/page.tsx with authentication check
- [ ] T015 [US1] Create backend chat route in backend/src/routes/chat.py with JWT validation
- [ ] T016 [US1] Create OpenAI Assistant service in backend/src/services/ai_agent.py using Assistants API
- [ ] T017 [US1] Create MCP server implementation in backend/src/services/mcp_server.py with create_task tool
- [ ] T018 [US1] Implement create_task MCP tool with user authentication validation in backend/src/routes/mcp_tools.py
- [ ] T019 [US1] Implement list_tasks MCP tool with user authentication validation
- [ ] T020 [US1] Implement update_task MCP tool with user authentication validation
- [ ] T021 [US1] Implement delete_task MCP tool with user authentication validation
- [ ] T022 [US1] Implement complete_task MCP tool with user authentication validation
- [ ] T023 [US1] Connect AI agent to MCP tools for task operations
- [ ] T024 [US1] Implement frontend chat API call to backend with JWT token passing
- [ ] T025 [US1] Test natural language task creation: "Add a task to buy groceries" creates task in database
- [ ] T026 [US1] Test natural language task listing: "Show me my tasks" displays user's tasks
- [ ] T027 [US1] Test natural language task completion: "Mark the first task as complete" updates task status

## Phase 4: User Story 2 - Secure Chat Authentication (Priority: P1)

**Story Goal**: Implement secure authentication for chat sessions to ensure tasks and conversations remain private.

**Independent Test**: Can be fully tested by attempting to access chat endpoints without valid JWT, with expired JWT, and with valid JWT, verifying proper access control.

- [ ] T028 [US2] Enhance JWT middleware to validate tokens for all chat endpoints
- [ ] T029 [US2] Implement 401 Unauthorized response for invalid/missing tokens in chat endpoints
- [ ] T030 [US2] Create frontend authentication redirect for expired JWT during chat sessions
- [ ] T031 [US2] Test unauthenticated access to chat endpoint returns 401
- [ ] T032 [US2] Test authenticated access to chat endpoint with valid JWT works correctly
- [ ] T033 [US2] Test expired JWT handling in frontend chat interface

## Phase 5: User Story 3 - MCP Tool Integration (Priority: P1)

**Story Goal**: Ensure AI agent interacts with tasks only through MCP tools to maintain proper authentication and validation layers.

**Independent Test**: Can be fully tested by monitoring the AI agent's behavior to ensure it only uses MCP tools for data operations and never accesses the database directly.

- [ ] T034 [US3] Add logging to MCP tools to track when they are called by the AI agent
- [ ] T035 [US3] Implement strict authentication validation in all MCP tools (create, list, update, delete, complete)
- [ ] T036 [US3] Create MCP tool usage validation to ensure AI agent doesn't access database directly
- [ ] T037 [US3] Test that create_task MCP tool is called when AI processes "Add task" request
- [ ] T038 [US3] Test that list_tasks MCP tool is called when AI processes "Show tasks" request
- [ ] T039 [US3] Verify AI agent never makes direct database queries outside of MCP tools

## Phase 6: User Story 4 - Stateless Architecture (Priority: P1)

**Story Goal**: Maintain completely stateless backend services to enable horizontal scaling without shared state issues.

**Independent Test**: Can be fully tested by running multiple backend instances and verifying conversation state persists correctly in the database rather than in memory.

- [ ] T040 [US4] Implement conversation state retrieval from database for each chat request
- [ ] T041 [US4] Remove any in-memory conversation state storage from backend
- [ ] T042 [US4] Update last_activity_at timestamp on conversation access in database
- [ ] T043 [US4] Implement conversation cleanup service for 30-day retention policy
- [ ] T044 [US4] Implement message count validation to enforce 1000 message limit per conversation
- [ ] T045 [US4] Test conversation state retrieval works across multiple backend instances
- [ ] T046 [US4] Test backend instance restart preserves conversation state from database

## Phase 7: Conversation Management Features

- [ ] T047 [P] Implement conversation listing endpoint GET /api/conversations with pagination
- [ ] T048 [P] Implement conversation detail endpoint GET /api/conversations/{id} with messages
- [ ] T049 [P] Implement conversation creation endpoint POST /api/conversations
- [ ] T050 [P] Implement message listing endpoint GET /api/conversations/{id}/messages with pagination
- [ ] T051 [P] Create frontend conversation list component in frontend/src/components/chat/ConversationList.tsx
- [ ] T052 [P] Create frontend message list component in frontend/src/components/chat/MessageList.tsx
- [ ] T053 [P] Create frontend task operation display component in frontend/src/components/chat/TaskMessage.tsx
- [ ] T054 Implement conversation title auto-generation (max 50 chars) from first message
- [ ] T055 Implement proper indexing for conversation queries (user_id, last_activity_at, created_at)
- [ ] T056 Implement proper indexing for message queries (conversation_id, timestamp)

## Phase 8: Error Handling and Edge Cases

- [ ] T057 Implement MCP server unavailable error handling with appropriate user feedback
- [ ] T058 Implement malformed natural language request handling with clarification prompts
- [ ] T059 Implement database unavailable error handling during chat sessions
- [ ] T060 Implement timeout handling for AI processing (500ms limit) with 408 response
- [ ] T061 Implement conversation token limit handling for long conversations
- [ ] T062 Add input validation and sanitization for all user messages to prevent injection

## Phase 9: Polish & Cross-Cutting Concerns

- [ ] T063 Implement comprehensive logging for all chat interactions and MCP tool calls
- [ ] T064 Add performance monitoring for AI response times and success rates
- [ ] T065 Write comprehensive tests for all backend endpoints and services
- [ ] T066 Write comprehensive tests for all frontend components and authentication flows
- [ ] T067 Document API endpoints with updated OpenAPI specification
- [ ] T068 Create deployment configuration for backend and frontend
- [ ] T069 Perform end-to-end testing of all user stories with acceptance criteria
- [ ] T070 Validate all constitutional requirements are met (stateless, MCP-only, auth reuse, etc.)

## Dependencies

- User Story 2 (Authentication) must be completed before User Story 1 (Task Management) can be fully tested
- Foundational components (Phase 2) must be completed before any user stories
- Database models must be created before services that use them
- MCP server and tools must be implemented before AI agent can use them

## Parallel Execution Examples

**User Story 1 Parallel Tasks**:
- T013 (Frontend chat interface) and T015 (Backend chat route) can be developed in parallel
- T017 (MCP server) and T016 (AI agent) can be developed in parallel
- T018-022 (MCP tools) can be developed in parallel by different developers

**User Story 3 Parallel Tasks**:
- T034 (Logging) and T035 (Validation) can be implemented in parallel
- T037-038 (Individual tool tests) can be executed in parallel

## Implementation Strategy

**MVP Scope (User Story 1)**: Basic chat interface with create/list/complete tasks via natural language, authenticated with JWT, using MCP tools for database access.

**Incremental Delivery**:
1. MVP: Chat interface + create task functionality
2. Add: list, update, delete, complete task operations
3. Add: conversation management features
4. Add: authentication and security enhancements
5. Add: error handling and polish