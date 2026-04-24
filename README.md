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

## Lab 1: Hello World!
**Step 1: Install Dependencies**

```bash
git clone https://github.com/twilio-innovation/twilio-agent-connect-python.git
cd twilio-agent-connect-python
```

**Step 2: Add Google GenAI Package**
add `"google-genai>=1.71.1",` to the end of the dependencies section in **pyproject.toml** on line 27.

It should look like this:
```python
dependencies = [
    "pydantic>=2.0.0,<3",
    "httpx>=0.27.0,<1",
    "twilio>=9.8.3,<10",
    "google-genai>=1.71.1",
]
```

Now install dependencies with
```bash
make sync
```

**Step 3: Create a file for Gemini backed TAC Server and copy the example .env file**
```bash
mkdir getting_started/examples/gemini
cd getting_started/examples/gemini
touch vertex_api.py
cp ../.env.example .env
```

**Step 4: Add your values to the .env file**
Fill in values for the following:
```
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_API_KEY=SKxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
TWILIO_CONVERSATION_CONFIGURATION_ID=conv_configuration_xxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_VOICE_PUBLIC_DOMAIN=your-domain.ngrok.app
```

Then remove `TWILIO_CONVERSATIONS_SERVICE_SID` and `OPENAI_API_KEY` and add `GOOGLE_GENAI_АРІ_KEY`. Add your Gemini API Key.

**Step 5: Add the scaffolding for TAC**

Paste the following in getting_started/examples/gemini/vertex_api.py:
```python
import os
from typing import Any


from dotenv import load_dotenv
from google import genai
from google.genai.types import GenerateContentConfig, Tool, FunctionDeclaration

from tac import TAC, TACConfig
from tac.channels.sms import SMSChannel, SMSChannelConfig
from tac.channels.voice import VoiceChannel, VoiceChannelConfig
from tac.core.logging import get_logger
from tac.models.session import ConversationSession
from tac.models.tac import TACMemoryResponse
from tac.server import TACFastAPIServer

load_dotenv()

logger = get_logger(__name__)

# Initialize TAC with configuration from environment variables
# TAC handles conversation orchestration and optional memory retrieval
tac = TAC(config=TACConfig.from_env())

# Create channel handlers for Voice and SMS
# Channels process Twilio webhooks and manage conversation lifecycle
voice_channel = VoiceChannel(tac, config=VoiceChannelConfig(auto_retrieve_memory=True, options={"welcome_greeting": "Welcome to Owl Air, how can I help you today?"}))
sms_channel = SMSChannel(tac, config=SMSChannelConfig(auto_retrieve_memory=True))


# Store conversation history per conversation
# This maintains context across multiple turns in a conversation
conversation_history: dict[str, list[dict[str, str]]] = {}


async def handle_message_ready(
    user_message: str,
    context: ConversationSession,
    memory_response: TACMemoryResponse | None,
) -> str:
    return "Hello World"

# Register the message handler callback
# TAC will invoke this function whenever a message needs processing
tac.on_message_ready(handle_message_ready)

if __name__ == "__main__":
    # TACFastAPIServer creates a FastAPI app with all required endpoints:
    # - /twiml: Voice call webhook (returns TwiML with ConversationRelay)
    # - /ws: WebSocket endpoint for Voice channel
    # - /webhook: SMS webhook endpoint
    # - /conversation-relay-callback: Voice status callback
    server = TACFastAPIServer(
        tac=tac, voice_channel=voice_channel, messaging_channels=[sms_channel]
    )
    server.start()

```

Run the server with:
```bash
uv run python vertex_api.py
```
Log in to the Twilio Console. Locate your Twilio number and update the incoming Voice Webhook to the value you set for TWILIO_VOICE_PUBLIC_DOMAIN + "/twiml". Ensure the domain is running on port 8000.

Now call your Twilio number, you should hear the default greeting of "How can I help you?" and then you can say anything you'd like and the bot should always respond with "Hello World".