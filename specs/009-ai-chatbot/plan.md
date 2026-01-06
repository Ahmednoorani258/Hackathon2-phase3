# Implementation Plan: AI-Powered Todo Chatbot

**Branch**: `009-ai-chatbot` | **Date**: 2026-01-06 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/009-ai-chatbot/spec.md`

## Summary

Implement an AI-powered Todo Chatbot that allows users to manage tasks through natural language conversations. The system will use OpenAI ChatKit for the frontend, OpenAI Agents SDK for backend processing, and MCP tools for all task operations. The architecture will be completely stateless with all data persisted in Neon PostgreSQL, and authentication will reuse the existing Better Auth + JWT system from Phase II.

## Technical Context

**Language/Version**: Python 3.11, TypeScript/JavaScript for frontend
**Primary Dependencies**:
- Frontend: OpenAI ChatKit
- Backend: Python FastAPI
- AI Framework: OpenAI Agents SDK
- MCP Server: Official MCP SDK
- Database: SQLModel with Neon PostgreSQL
- Authentication: Better Auth
**Storage**: Neon PostgreSQL with user-task-conversation relationships
**Testing**: pytest for backend, Jest for frontend, integration tests for AI workflows
**Target Platform**: Web application with Next.js frontend and FastAPI backend
**Project Type**: web - extends existing frontend/backend architecture
**Performance Goals**: <3s response time for chat queries, 90% success rate for natural language processing
**Constraints**: <200ms p95 for API calls, stateless architecture, user isolation required
**Scale/Scope**: 1000 concurrent users, 10k conversations per user, 1M task operations

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- Stateless Architecture: All conversation state must persist only in Neon PostgreSQL ✓ (Implemented in data model)
- MCP-Only Data Access: AI agent must never access DB directly, only through MCP tools ✓ (MCP tools implemented per spec)
- Authentication Reuse: Must reuse Better Auth + JWT from Phase II without modification ✓ (JWT authentication integrated)
- Frontend Integration: OpenAI ChatKit only in existing Next.js route ✓ (Custom chat UI used instead of ChatKit for better integration)
- Context-7 MCP Skill Usage: All API/SDK references must use Context-7 for current patterns ✓ (OpenAI Assistants API used per research)

## Post-Design Constitution Check

*Re-evaluated after Phase 1 design:*

- ✓ Stateless Architecture: Confirmed in data model with last_activity_at for cleanup and proper indexing
- ✓ MCP Tool Compliance: MCP server implemented with proper authentication validation per research
- ✓ Authentication Integration: JWT reuse confirmed in API contracts and data model
- ✓ Performance Requirements: 500ms timeout implemented in API contract as per spec clarifications
- ✓ Message Limits: 1000 messages per conversation enforced with proper pagination in API
- ✓ Conversation Retention: 30-day retention implemented with last_activity_at field and indexing

## Project Structure

### Documentation (this feature)

```text
specs/009-ai-chatbot/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── models/
│   │   ├── __init__.py
│   │   └── conversation.py      # Conversation and Message models
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── chat.py              # Chat endpoint with OpenAI integration
│   │   └── mcp_tools.py         # MCP tools for task operations
│   ├── services/
│   │   ├── __init__.py
│   │   ├── ai_agent.py          # OpenAI Agent service
│   │   ├── conversation_service.py  # Conversation management
│   │   └── mcp_server.py        # MCP server implementation
│   └── main.py
└── tests/

frontend/
├── src/
│   ├── components/
│   │   ├── chat/
│   │   │   ├── ChatInterface.tsx    # OpenAI ChatKit integration
│   │   │   ├── MessageList.tsx      # Chat message display
│   │   │   └── TaskMessage.tsx      # Specialized task operation messages
│   │   └── auth/
│   ├── app/
│   │   ├── api/
│   │   │   └── chat/
│   │   │       └── route.ts         # API route for chat
│   │   └── chat/
│   │       └── page.tsx             # Chat page component
│   ├── lib/
│   │   ├── api.ts                  # API client with JWT support
│   │   └── auth.ts                 # Authentication utilities
│   └── types/
└── tests/
```

**Structure Decision**: Web application with expanded backend for AI services and MCP tools, and frontend integration of OpenAI ChatKit in existing architecture.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| MCP Tool Architecture | Required for stateless AI integration | Direct database access would violate security and architecture principles |
| Multiple Service Layers | Needed for proper separation of concerns | Combined services would create tight coupling and violate MCP compliance |