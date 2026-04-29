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
            async for chunk in await client.aio.models.generate_content_stream(
                model="gemini-2.5-flash",
                contents=gemini_messages,
                config=GenerateContentConfig(
                    system_instruction=SYSTEM_INSTRUCTIONS,
                    temperature=0.7,
                ),
            ):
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