<!-- Sync Impact Report:
     Version change: N/A → 1.0.0
     Modified principles: N/A (new constitution)
     Added sections: All principles and sections for AI-powered Todo Chatbot
     Removed sections: N/A
     Templates requiring updates: .specify/templates/plan-template.md (✅ updated), .specify/templates/spec-template.md (✅ updated), .specify/templates/tasks-template.md (✅ updated)
     Follow-up TODOs: None
-->

# AI-Powered Todo Chatbot Constitution
<!-- Phase III: AI-Powered Todo Chatbot that builds on existing authenticated full-stack Todo application -->

## Core Principles

### I. Stateless Architecture (NON-NEGOTIABLE)
<!-- First principle: MCP tools and FastAPI server must be stateless -->
Backend FastAPI server and MCP tools must be completely stateless; all conversation state and task data must persist only in Neon Serverless PostgreSQL. This ensures scalability, reliability, and deterministic behavior across all system components.
<!-- Rationale: Scalability requirements, deterministic behavior, production-readiness -->

### II. MCP-Only Data Access (NON-NEGOTIABLE)
<!-- Second principle: AI agent must never access DB directly -->
The AI agent must never access the database directly and must manage tasks exclusively through MCP tools. This creates a clean separation of concerns and ensures all data operations go through proper authentication and validation layers.
<!-- Rationale: Security, user isolation, audit trail, proper validation -->

### III. Natural Language Task Operations
<!-- Third principle: Chatbot must support all Basic-level task features via natural language -->
The chatbot must support all Basic-level task features (add, list, update, complete, delete) via natural language using OpenAI Agents SDK. Users must be able to perform all core task operations through conversational interface.
<!-- Rationale: Core functionality requirement, user experience, feature completeness -->

### IV. Authentication Reuse
<!-- Fourth principle: Reuse existing Better Auth + JWT implementation -->
Authentication is already implemented (Better Auth + JWT from Phase II) and must be reused without modification. No new authentication systems may be created or existing ones modified.
<!-- Rationale: Security, consistency, time efficiency, proven implementation -->

### V. Frontend Integration Constraints
<!-- Fifth principle: OpenAI ChatKit integration only inside existing Next.js chat route -->
The frontend must integrate OpenAI ChatKit inside an existing Next.js chat route only; no new frontend architecture changes are allowed. This maintains system stability and focuses effort on AI integration.
<!-- Rationale: Risk mitigation, stability, scope control, resource efficiency -->

### VI. Scalability and Determinism
<!-- Sixth principle: System must be scalable, deterministic, and production-oriented -->
The system must be scalable, deterministic, and production-oriented. All components must handle concurrent users, maintain consistent behavior, and meet production deployment standards.
<!-- Rationale: Production readiness, performance, reliability -->

### VII. MCP Architecture Compliance
<!-- Seventh principle: All behavior must be spec-driven, tool-first, and aligned with MCP architecture principles -->
All behavior must be spec-driven, tool-first, and aligned with MCP architecture principles. No memory-based implementations, deprecated APIs, or outdated patterns are allowed.
<!-- Rationale: Modern architecture, maintainability, consistency, tool-first approach -->

### VIII. Context-7 MCP Skill Usage (NON-NEGOTIABLE)
<!-- Eighth principle: Context-7 MCP skill must be used for all API/SDK references -->
Whenever any code is written, updated, or referenced, Claude must use the Context-7 MCP skill to ensure all APIs, SDK usage, and patterns are modern, correct, and up to date. This guarantees the most current and correct implementation patterns.
<!-- Rationale: Code quality, modern patterns, API correctness, tool compliance -->

## AI Agent Behavior Rules
<!-- Additional constraints for AI agent behavior -->

The AI agent must:
- Only use MCP tools for all data operations
- Respect user authentication and authorization boundaries
- Handle natural language queries for all Basic-level task features
- Maintain conversation context using only database-persisted state
- Follow established error handling patterns from existing codebase
- Respond to users in a helpful, consistent, and professional manner

## MCP Tool Governance Rules
<!-- Additional constraints for MCP tool development -->

MCP tools must:
- Be completely stateless with no internal memory storage
- Access database only through existing SQLModel models
- Implement proper authentication and user isolation
- Follow existing API conventions from backend CLAUDE.md
- Include proper error handling and validation
- Support all Basic-level task operations (add, list, update, complete, delete)

## Stateless Architecture Guarantees
<!-- Additional constraints for architecture -->

All system components must:
- Store no conversation state in memory
- Store no task data in memory
- Rely solely on Neon PostgreSQL for persistence
- Support horizontal scaling without shared state
- Maintain deterministic behavior regardless of instance count
- Implement proper cleanup of temporary data

## Security and User Isolation Requirements
<!-- Additional constraints for security -->

The system must:
- Ensure users can only access their own tasks and conversations
- Use existing JWT authentication tokens for all operations
- Validate user permissions on every MCP tool call
- Implement proper rate limiting and abuse prevention
- Follow all security patterns established in Phase II
- Log all sensitive operations for audit purposes

## Evaluation Criteria for Phase III Success
<!-- Criteria to judge successful completion -->

The system will be considered successful when:
- [ ] AI chatbot supports all Basic-level task features via natural language
- [ ] All data operations occur through MCP tools only
- [ ] Authentication is reused from Phase II without modification
- [ ] Frontend integrates OpenAI ChatKit in existing route
- [ ] System demonstrates stateless, scalable architecture
- [ ] All components pass security and user isolation validation
- [ ] Performance meets production requirements
- [ ] Code uses Context-7 MCP skill for all API references

## Development Workflow
<!-- Process requirements for development -->

All development must:
- Follow spec-driven development methodology
- Use Context-7 MCP skill for API/SDK research
- Maintain backward compatibility with existing authentication
- Follow existing code patterns and conventions from CLAUDE.md files
- Include comprehensive testing for all new functionality
- Pass all existing tests and not break existing functionality

## Governance
<!-- Constitution governance rules -->

This constitution supersedes all other development practices for Phase III. All code changes must verify compliance with these principles. Complexity must be justified with clear benefits. Use this constitution for runtime development guidance and decision-making. Any changes to these principles require formal amendment process with documentation, approval, and migration planning.

**Version**: 1.0.0 | **Ratified**: 2026-01-06 | **Last Amended**: 2026-01-06
