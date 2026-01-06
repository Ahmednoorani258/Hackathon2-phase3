# Quickstart: AI-Powered Todo Chatbot

## Development Setup

### Prerequisites
- Python 3.11+ with pip
- Node.js 18+ with npm
- PostgreSQL database (Neon recommended)
- OpenAI API key
- Better Auth configured from Phase II

### Environment Variables
```bash
# Backend (.env)
OPENAI_API_KEY=your_openai_api_key
DATABASE_URL=postgresql://user:password@host:port/dbname
JWT_SECRET=your_jwt_secret_from_phase_ii
NEON_DATABASE_URL=your_neon_database_url

# Frontend (.env.local)
NEXT_PUBLIC_OPENAI_API_KEY=your_openai_api_key
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000/api
```

## Running the Application

### Backend Setup
```bash
cd backend
pip install -r requirements.txt
# Install additional dependencies for AI and MCP
pip install openai fastapi-mcp python-multipart
uvicorn main:app --reload --port 8000
```

### Frontend Setup
```bash
cd frontend
npm install
# No need for OpenAI ChatKit - using custom components
npm run dev
```

## Key Endpoints

### Chat API
- `POST /api/chat` - Process user messages and return AI responses
- `GET /api/conversations` - List user's conversations
- `GET /api/conversations/{id}` - Get specific conversation with messages
- `POST /api/conversations` - Create new conversation

### MCP Tools
- MCP server runs on `/mcp` endpoint
- Exposes tools: create_task, list_tasks, update_task, delete_task, complete_task

## Development Workflow

### Adding New MCP Tools
1. Define the tool function in `backend/src/routes/mcp_tools.py`
2. Register the tool with the MCP server in `backend/src/services/mcp_server.py`
3. Ensure the tool validates user authentication
4. Test the tool through the AI agent

### Frontend Chat Integration
1. Use the custom chat components in `frontend/src/components/chat/`
2. Ensure JWT tokens are passed with all API calls
3. Handle authentication state properly

## Testing

### Backend Tests
```bash
cd backend
pytest tests/ -v
```

### Frontend Tests
```bash
cd frontend
npm test
```

## Architecture Notes

### State Management
- All conversation state stored in PostgreSQL
- No session state in backend memory
- MCP tools are stateless and authenticate each call

### Authentication Flow
1. User logs in via Better Auth (from Phase II)
2. JWT token is stored in frontend
3. Token is passed with all chat API requests
4. MCP tools validate JWT on each call
5. User isolation is enforced at database level

## Troubleshooting

### Common Issues
- **Authentication errors**: Verify JWT token is being passed correctly
- **MCP tools not working**: Check that MCP server is properly registered
- **AI responses too slow**: Verify OpenAI API key and network connectivity
- **Database connection issues**: Check DATABASE_URL configuration

### Debugging Tips
- Enable detailed logging in backend for API calls
- Use database client to verify conversation/message creation
- Check MCP server logs for tool execution
- Verify rate limiting is working properly