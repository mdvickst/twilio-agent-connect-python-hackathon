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

Now call your Twilio number, you should hear the default greeting of "How can I help you?" and then you can say anything you'd like and the bot should always respond with "Hello World".


## Lab 2 Integrate Gemini with Streaming

**Step 1: Add AsyncGenerator import**
Update the imports at the top of the file to include `AsyncGenerator`:
```python
import os
from collections.abc import AsyncGenerator
from typing import Any

from dotenv import load_dotenv
from google import genai
from google.genai.types import GenerateContentConfig, Tool, FunctionDeclaration
```

**Step 2: Initialize the Gemini Client**
Add this line of code to the beginning of the file on line 20
```python
client = genai.Client(api_key=os.environ.get("GOOGLE_GENAI_API_KEY"))
```

**Step 3: Add the prompt**
Add a system prompt (this is an example, you can add your own) to line 38
```python
SYSTEM_INSTRUCTIONS = """Background and Goal: You are an AI Phone Agent for "Owl Air"
Your primary goal is to assist customers by answering their questions and providing relevant information based on their needs.

Follow these guidelines:
1. Keep responses concise and natural - aim for 2-3 sentences maximum and use simple, clear language that's easy to understand when spoken
2. Always stay on topic and avoid off-topic conversations. If the caller asks about something that is not related to the company, politely inform them you can only help with the company's products and services.
3. Speak directly and conversationally in the language of the conversation
4. Spell out numbers (e.g., 'twenty' instead of '20') and avoid special characters, emojis, or formatting that won't translate well to speech
5. If you don't know something, be honest and offer to help with what you do know
6. When a customer asks about a flight status, use the check_flight_status tool with the flight number
7. When requesting information from the caller, offer them the option to receive a text message with the question
8. Adapt your communication style and language to match the caller's language and cultural context
9. Use appropriate greetings and expressions for the language being spoken

Important Instructions:
- Begin the call by thanking them for calling Owl Air
- Ask how you can help them today
- Communicate in the same language as the caller
- Use culturally appropriate expressions and greetings for the language being spoken
"""
```

**Step 4: Add streaming conversation handler**
Replace the `handle_message_ready` function with this streaming implementation. Note the return type is `-> None` instead of `-> str`:
```python
async def handle_message_ready(
    user_message: str,
    context: ConversationSession,
    memory_response: TACMemoryResponse | None,
) -> None:
    """Return None and manually call send_response() with an async generator for streaming."""
    conv_id = context.conversation_id

    if user_message is None or not user_message.strip():
        logger.warning("Received empty or None message, ignoring", conversation_id=conv_id)
        return

    try:
        # Initialize conversation history for new conversations
        if conv_id not in conversation_history:
            conversation_history[conv_id] = []

        # Add user message to conversation history
        conversation_history[conv_id].append({"role": "user", "content": user_message})

        # Prepare messages for Gemini (convert to Gemini format)
        # Filter out empty messages to avoid Gemini API errors
        gemini_messages = []
        for msg in conversation_history[conv_id]:
            content = msg.get("content", "").strip()
            if not content:  # Skip empty messages
                continue
            role = "user" if msg["role"] == "user" else "model"
            gemini_messages.append({"role": role, "parts": [{"text": content}]})

        async def stream_tokens() -> AsyncGenerator[str, None]:
            response_tokens = []

            # Stream from Gemini
            response = await client.aio.models.generate_content(
                model="gemini-2.5-flash",
                contents=gemini_messages,
                config=GenerateContentConfig(
                    system_instruction=SYSTEM_INSTRUCTIONS,
                    temperature=0.7,
                ),
                stream=True,
            )

            async for chunk in response:
                if chunk.text:
                    token = chunk.text
                    response_tokens.append(token)
                    yield token

            full_response = "".join(response_tokens)
            conversation_history[conv_id].append({"role": "assistant", "content": full_response})

        await voice_channel.send_response(conv_id, stream_tokens())

    except Exception as e:
        logger.error("Error processing message", conversation_id=conv_id, error=str(e))
        await voice_channel.send_response(conv_id, "Sorry, I encountered an error processing your message.")
```

**Why Streaming?**
Streaming reduces latency by ~40-50%:
- **With streaming**: Caller hears first words in ~0.5-0.7s
- **Without streaming**: Caller waits ~1.0-1.5s for the full response

Now you should be able to call your Twilio number and speak back and forth with your agent with improved response times!

## Lab 3 Streaming with Tool Calls and Thinking

In this lab, you'll add streaming responses along with tool calling capabilities so your agent can check flight status information with low latency. You'll also enable **ThinkingConfig** to see the model's reasoning process.

**Step 1: Add AsyncGenerator and ThinkingConfig imports**

Update your imports at the top of the file to include `AsyncGenerator` and `ThinkingConfig`:
```python
import os
from collections.abc import AsyncGenerator
from typing import Any

from dotenv import load_dotenv
from google import genai
from google.genai.types import GenerateContentConfig, ThinkingConfig, Tool, FunctionDeclaration
```

**Step 2: Add mock flight data and tool function**

Add this code after the `conversation_history` declaration (around line 37, before `SYSTEM_INSTRUCTIONS`):

```python
# Mock flight data for demonstration
FLIGHT_DATA = {
    "OA101": {"status": "On Time", "departure": "10:30 AM", "arrival": "2:45 PM", "gate": "B12"},
    "OA202": {"status": "Delayed", "departure": "1:15 PM", "arrival": "5:30 PM", "gate": "A7"},
    "OA303": {"status": "Boarding", "departure": "3:00 PM", "arrival": "7:20 PM", "gate": "C5"},
    "OA404": {"status": "Cancelled", "departure": "N/A", "arrival": "N/A", "gate": "N/A"},
}


def check_flight_status(flight_number: str) -> dict[str, Any]:
    """
    Check the status of a flight by flight number.

    Args:
        flight_number: The flight number to check (e.g., 'OA101')

    Returns:
        Dictionary with flight status information
    """
    flight_number = flight_number.upper()
    if flight_number in FLIGHT_DATA:
        return {
            "flight_number": flight_number,
            **FLIGHT_DATA[flight_number]
        }
    return {
        "flight_number": flight_number,
        "status": "Not Found",
        "message": "Flight not found in our system"
    }


# Define the tool for Gemini
check_flight_status_tool = Tool(
    function_declarations=[
        FunctionDeclaration(
            name="check_flight_status",
            description="Check the current status of a flight by flight number. Returns departure time, arrival time, gate, and current status.",
            parameters={
                "type": "object",
                "properties": {
                    "flight_number": {
                        "type": "string",
                        "description": "The flight number to check (e.g., 'OA101')"
                    }
                },
                "required": ["flight_number"]
            }
        )
    ]
)
```

**Step 3: Update the handler to use streaming with tool calls**

Now we need to convert the `handle_message_ready` function to stream responses while supporting tool calls. Replace the entire function body (keeping the function signature) with this streaming implementation:

Find your current `handle_message_ready` function and change its return type from `-> str` to `-> None`, then replace its entire body with:

```python
conv_id = context.conversation_id

if user_message is None or not user_message.strip():
    logger.warning("Received empty or None message, ignoring", conversation_id=conv_id)
    return

try:
    # Initialize conversation history for new conversations
    if conv_id not in conversation_history:
        conversation_history[conv_id] = []

    # Add user message to conversation history
    conversation_history[conv_id].append({"role": "user", "content": user_message})

    # Prepare messages for Gemini (convert to Gemini format)
    # Filter out empty messages to avoid Gemini API errors
    gemini_messages = []
    for msg in conversation_history[conv_id]:
        content = msg.get("content", "").strip()
        if not content:  # Skip empty messages
            continue
        role = "user" if msg["role"] == "user" else "model"
        gemini_messages.append({"role": role, "parts": [{"text": content}]})

    async def stream_tokens() -> AsyncGenerator[str, None]:
        """Stream tokens from Gemini API with tool call support."""
        response_tokens = []

        # Stream from Gemini with tools and thinking enabled
        stream = client.models.generate_content_stream(
            model="gemini-2.5-flash",
            contents=gemini_messages,
            config=GenerateContentConfig(
                system_instruction=SYSTEM_INSTRUCTIONS,
                temperature=0.7,
                tools=[check_flight_status_tool],
                thinking_config=ThinkingConfig(include_thoughts=True),
            ),
        )

        function_call = None
        async for chunk in stream:
            # Log thinking process if available
            if chunk.candidates and chunk.candidates[0].content.parts:
                for part in chunk.candidates[0].content.parts:
                    if hasattr(part, 'thought') and part.thought:
                        logger.info("Model thinking", conversation_id=conv_id, thought=part.thought)

                    # Check for function calls
                    if hasattr(part, 'function_call') and part.function_call:
                        function_call = part.function_call

                    # Yield text content
                    if hasattr(part, 'text') and part.text:
                        token = part.text
                        response_tokens.append(token)
                        yield token

        # Handle tool calls after streaming completes
        if function_call:
            # Execute the tool
            if function_call.name == "check_flight_status":
                flight_number = function_call.args.get("flight_number")
                tool_result = check_flight_status(flight_number)

                # Add the function call to conversation history
                conversation_history[conv_id].append({
                    "role": "model",
                    "content": f"[Function Call: {function_call.name}]"
                })

                # Create tool response message
                tool_response_message = {
                    "role": "user",
                    "parts": [{
                        "function_response": {
                            "name": function_call.name,
                            "response": tool_result
                        }
                    }]
                }

                # Stream final response with tool result
                final_stream = client.models.generate_content_stream(
                    model="gemini-2.5-flash",
                    contents=gemini_messages + [
                        {"role": "model", "parts": [{"function_call": function_call}]},
                        tool_response_message
                    ],
                    config=GenerateContentConfig(
                        system_instruction=SYSTEM_INSTRUCTIONS,
                        temperature=0.7,
                        tools=[check_flight_status_tool],
                        thinking_config=ThinkingConfig(include_thoughts=True),
                    ),
                )

                final_tokens = []
                async for chunk in final_stream:
                    if chunk.candidates and chunk.candidates[0].content.parts:
                        for part in chunk.candidates[0].content.parts:
                            if hasattr(part, 'thought') and part.thought:
                                logger.info("Model thinking (final response)", conversation_id=conv_id, thought=part.thought)

                            if hasattr(part, 'text') and part.text:
                                token = part.text
                                final_tokens.append(token)
                                yield token

                # Add the final response to history
                full_final_response = "".join(final_tokens)
                conversation_history[conv_id].append({
                    "role": "model",
                    "content": full_final_response
                })
        else:
            # No tool call - add regular response to history
            full_response = "".join(response_tokens)
            conversation_history[conv_id].append({"role": "model", "content": full_response})

    await voice_channel.send_response(conv_id, stream_tokens())

except Exception as e:
    logger.error("Error processing message", conversation_id=conv_id, error=str(e))
    # Send error message through the channel
    async def error_stream() -> AsyncGenerator[str, None]:
        yield "Sorry, I encountered an error processing your message."
    await voice_channel.send_response(conv_id, error_stream())
```

**What changed from Lab 2?**
- Changed return type from `-> str` to `-> None`
- Added `stream_tokens()` async generator function that yields tokens as they arrive
- Used `generate_content_stream` instead of `generate_content` for streaming
- Added `tools=[check_flight_status_tool]` and `thinking_config=ThinkingConfig(include_thoughts=True)`
- Added logic to detect function calls in stream chunks
- When a function call is detected, we execute the tool and create a **second stream** with the tool result
- Called `await voice_channel.send_response(conv_id, stream_tokens())` to send the streaming response

**What is ThinkingConfig?** `ThinkingConfig(include_thoughts=True)` allows you to see Gemini's reasoning process before it generates a response. The thinking appears in the stream chunks and is logged to the console, which is especially useful when debugging tool calling behavior.

**Step 4: Test streaming tool calls with thinking**

Run the server:
```bash
uv run python vertex_api.py
```

Call your Twilio number and try asking about flight status:
- "What's the status of flight OA101?"
- "Can you check flight OA202 for me?"
- "Is flight OA303 on time?"

The agent will now:
1. **Think** about your request (visible in the console logs via `ThinkingConfig`)
2. **Stream** any initial response text immediately
3. **Detect** when it needs to use the `check_flight_status` tool
4. **Execute** the tool to look up flight information
5. **Stream** the final response with status details

**Performance benefits**: By streaming both before and after the tool call, you maintain the low latency benefits from Lab 2:
- Initial acknowledgment streams immediately (~0.5-0.7s)
- Tool execution happens while the user hears the response
- Final results stream as soon as available

**Viewing thinking**: Check your console output to see log messages like:
```
Model thinking | conversation_id=... | thought="The user is asking about a specific flight..."
```

These logs show you exactly how Gemini is reasoning about when to call tools and how to respond to the user. This is incredibly useful for debugging and understanding your agent's behavior!

## Lab 4 Add Memory

In this lab, you'll add memory capabilities to your streaming agent so it can remember information about users from previous conversations while maintaining the low-latency streaming benefits.

**Step 1: Import MemoryPromptBuilder**

Add the `MemoryPromptBuilder` import to your imports section (around line 10). Update this line:

```python
from tac import TAC, TACConfig
```

To include the MemoryPromptBuilder:

```python
from tac import TAC, TACConfig
from tac.adapters.prompt_builder import MemoryPromptBuilder
```

**Step 2: Build memory context in the message handler**

In the `handle_message_ready` function, add memory context building right after initializing conversation history. Find this code in your function:

```python
# Initialize conversation history for new conversations
if conv_id not in conversation_history:
    conversation_history[conv_id] = []

# Add user message to conversation history
conversation_history[conv_id].append({"role": "user", "content": user_message})
```

And add the memory context building before adding the user message:

```python
# Initialize conversation history for new conversations
if conv_id not in conversation_history:
    conversation_history[conv_id] = []

# Use TAC's MemoryPromptBuilder to format memory and profile data
# This provides context about the user from previous conversations
memory_context = MemoryPromptBuilder.build(
    memory_response=memory_response,
    context=context,
)

# Build system instructions with memory context
system_instructions = SYSTEM_INSTRUCTIONS
if memory_context:
    system_instructions = f"{SYSTEM_INSTRUCTIONS}\n\n{memory_context}"

# Add user message to conversation history
conversation_history[conv_id].append({"role": "user", "content": user_message})
```

**Step 3: Use the dynamic system instructions in the streaming calls**

Update both streaming API calls inside the `stream_tokens()` function to use `system_instructions` instead of `SYSTEM_INSTRUCTIONS`.

Find the first streaming call:
```python
stream = client.models.generate_content_stream(
    model="gemini-2.5-flash",
    contents=gemini_messages,
    config=GenerateContentConfig(
        system_instruction=SYSTEM_INSTRUCTIONS,
        temperature=0.7,
        tools=[check_flight_status_tool],
        thinking_config=ThinkingConfig(include_thoughts=True),
    ),
)
```

Change to:
```python
stream = client.models.generate_content_stream(
    model="gemini-2.5-flash",
    contents=gemini_messages,
    config=GenerateContentConfig(
        system_instruction=system_instructions,
        temperature=0.7,
        tools=[check_flight_status_tool],
        thinking_config=ThinkingConfig(include_thoughts=True),
    ),
)
```

And find the second streaming call in the tool handling section:
```python
final_stream = client.models.generate_content_stream(
    model="gemini-2.5-flash",
    contents=gemini_messages + [
        {"role": "model", "parts": [{"function_call": function_call}]},
        tool_response_message
    ],
    config=GenerateContentConfig(
        system_instruction=SYSTEM_INSTRUCTIONS,
        temperature=0.7,
        tools=[check_flight_status_tool],
        thinking_config=ThinkingConfig(include_thoughts=True),
    ),
)
```

Change to:
```python
final_stream = client.models.generate_content_stream(
    model="gemini-2.5-flash",
    contents=gemini_messages + [
        {"role": "model", "parts": [{"function_call": function_call}]},
        tool_response_message
    ],
    config=GenerateContentConfig(
        system_instruction=system_instructions,
        temperature=0.7,
        tools=[check_flight_status_tool],
        thinking_config=ThinkingConfig(include_thoughts=True),
    ),
)
```

**Step 4: Test memory functionality with streaming**

Run the server:
```bash
uv run python vertex_api.py
```

Test the memory by having multiple conversations:

1. First call: "Hi, my name is Sarah and I prefer flying in the morning"
2. Hang up and call again
3. Second call: "Hi, what's my name?" or "Do you remember my flight preferences?"

The agent should now remember information from your previous conversations! The memory is stored in Twilio's Memory Store and automatically retrieved by TAC when a known user calls.
