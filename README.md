# Twilio Agent Connect Hackathon with Gemini (TAC)

Twilio Agent Connect (TAC) is a powerful Python library designed to simplify the development of intelligent,
context-aware applications using Twilio's communication technologies. TAC provides seamless integration with Twilio's
Memory Store and Conversation Configuration, enabling you to build LLM-powered agents with persistent memory and conversation context.

## Key Features

- **SMS Channel Support**: Built-in webhook handling for Twilio SMS conversations
- **Voice Channel Support**: WebSocket protocol handling for Twilio Voice with ConversationRelay
- **Memory Management**: Automatic integration with Twilio Memory for persistent user context
- **Conversation Lifecycle**: Automatic tracking of conversation sessions and state
- **Type-Safe**: Full type hints and Pydantic models throughout
- **Callback-Based**: Simple `on_message_ready` callback for LLM integration with optional memory retrieval
- **Production Ready**: Comprehensive test coverage and error handling

## Pre-requisites

- Python 3.10 or newer required
- Vertex API Key

## Getting Started

**Step 1: Install Dependencies**

```bash
git clone https://github.com/twilio-innovation/twilio-agent-connect-python.git
cd twilio-agent-connect-python
make setup  # Open http://localhost:8080
```

**Step 2: Create a file for Gemini backed TAC Server and copy the example .env file**
```bash
mkdir getting_started/examples/gemini
cd getting_started/examples/gemini
touch vertex_api.py
cp ../.env.example .env
```

**Step 3: 
