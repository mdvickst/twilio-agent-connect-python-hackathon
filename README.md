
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
            stream = await client.aio.models.generate_content_stream(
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
            stream = await client.aio.models.generate_content_stream(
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
                    final_stream = await client.aio.models.generate_content_stream(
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
                    final_stream = await client.aio.models.generate_content_stream(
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
