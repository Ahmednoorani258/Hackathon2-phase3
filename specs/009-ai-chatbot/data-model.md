# Data Model: AI-Powered Todo Chatbot

## Database Schema Changes

### New Tables

#### conversations
- id: UUID (Primary Key)
- user_id: UUID (Foreign Key to users table)
- title: String (auto-generated from first message, max 50 chars)
- created_at: DateTime (default: now)
- updated_at: DateTime (default: now, auto-update)
- last_activity_at: DateTime (default: now, auto-update)
- metadata: JSONB (for future extensibility)

#### messages
- id: UUID (Primary Key)
- conversation_id: UUID (Foreign Key to conversations table)
- sender: String (enum: 'user', 'assistant', max 20 chars)
- content: Text (the message content)
- timestamp: DateTime (default: now)
- metadata: JSONB (for AI-specific metadata)
- (Note: Maximum 1000 messages per conversation)

#### task_operations
- id: UUID (Primary Key)
- conversation_id: UUID (Foreign Key to conversations table)
- message_id: UUID (Foreign Key to messages table)
- operation_type: String (enum: 'create', 'list', 'update', 'delete', 'complete', max 20 chars)
- parameters: JSONB (operation-specific parameters)
- status: String (enum: 'pending', 'completed', 'failed', max 20 chars)
- created_at: DateTime (default: now)

## Updated Tables

### tasks (existing)
- No structural changes required
- Already has user_id foreign key for user isolation
- Will be accessed exclusively through MCP tools

### users (existing from Phase II)
- No changes required
- Will be accessed through existing authentication system

## Relationships

### Conversations to Users
- conversations.user_id → users.id (many-to-one)
- Each conversation belongs to exactly one user
- Enforces user isolation at database level

### Messages to Conversations
- messages.conversation_id → conversations.id (many-to-one)
- Each message belongs to exactly one conversation
- Cascade delete: when conversation is deleted, messages are deleted

### Task Operations to Conversations and Messages
- task_operations.conversation_id → conversations.id (many-to-one)
- task_operations.message_id → messages.id (many-to-one)
- Each task operation belongs to one conversation and one message

## Indexes

### Required Indexes
- conversations.user_id_idx: B-tree index on user_id for user isolation queries
- conversations.last_activity_at_idx: B-tree index on last_activity_at for cleanup queries (30-day retention)
- conversations.created_at_idx: B-tree index on created_at for chronological ordering
- messages.conversation_id_idx: B-tree index on conversation_id for conversation retrieval
- messages.timestamp_idx: B-tree index on timestamp for message ordering
- task_operations.conversation_id_idx: B-tree index on conversation_id for task operation queries
- task_operations.status_idx: B-tree index on status for filtering operations by status

### Unique Constraints
- No unique constraints needed beyond primary keys

## Access Patterns

### Read Operations
1. Get all conversations for a user: Filter by user_id
2. Get conversation with all messages: Join conversations with messages by conversation_id
3. Get task operations for a conversation: Filter task_operations by conversation_id
4. Get recent conversations: Order by last_activity_at with user_id filter

### Write Operations
1. Create new conversation: Insert into conversations with user_id
2. Add message to conversation: Insert into messages with conversation_id
3. Log task operation: Insert into task_operations with conversation_id and message_id
4. Update conversation activity: Update last_activity_at on conversation access

### Cleanup Operations
1. Delete old conversations: Filter by last_activity_at older than 30 days
2. Trim long conversations: Remove oldest messages when count exceeds 1000

## Security Considerations

### User Isolation
- All queries must filter by user_id to ensure users only see their own data
- Foreign key constraints enforce referential integrity
- No direct access to other users' conversations or messages

### Data Privacy
- Conversation and message content is stored encrypted at rest
- No PII beyond what's necessary for functionality
- Proper access logging for audit purposes

## Performance Considerations

### Large Conversations
- Implement pagination for message retrieval (1000 message limit)
- Automatic cleanup of conversations older than 30 days
- Efficient indexing for common query patterns

### Query Optimization
- Use indexes for all common query patterns
- Batch operations where appropriate
- Connection pooling for database access

## Migration Strategy

### Phase 1: Schema Creation
1. Create conversations table with proper indexes including last_activity_at
2. Create messages table with proper indexes
3. Create task_operations table with proper indexes
4. Verify foreign key constraints

### Phase 2: Data Population
1. No data migration needed from existing tables
2. New tables will be populated as users start using chatbot

### Phase 3: Validation
1. Verify foreign key constraints work properly
2. Test user isolation queries
3. Validate all indexes are functioning
4. Test cleanup queries for 30-day retention
5. Test message limit enforcement for 1000 messages per conversation