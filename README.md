## Lab 3 Streaming Tool Calls with Thinking

In this lab, you'll add tool calling capabilities to your streaming agent so it can check flight status information while maintaining the low-latency streaming benefits. You'll also enable **ThinkingConfig** to see the model's reasoning process.

**Step 1: Add mock flight data and tool function**

Add this code after the `conversation_history` declaration (around line 36, before `SYSTEM_INSTRUCTIONS`):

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

**Step 2: Add ThinkingConfig import**

Update your imports at the top to include `ThinkingConfig`:
```python
from google.genai.types import GenerateContentConfig, ThinkingConfig, Tool, FunctionDeclaration
```

**Step 3: Replace the stream_tokens function with tool-aware streaming**

Now we need to update the `stream_tokens()` function inside `handle_message_ready` to handle tool calls while still streaming. Replace the entire `stream_tokens()` function with this updated version:

```python
async def stream_tokens() -> AsyncGenerator[str, None]:
    """Stream tokens from Gemini API with tool call support."""
    response_tokens = []

    # Stream from Gemini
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

                # Yield text content (skip thought/thinking parts)
                if hasattr(part, 'text') and part.text and not getattr(part, 'thought', False):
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

            final_tokens = []
            async for chunk in final_stream:
                if chunk.candidates and chunk.candidates[0].content.parts:
                    for part in chunk.candidates[0].content.parts:
                        if hasattr(part, 'thought') and part.thought:
                            logger.info("Model thinking (final response)", conversation_id=conv_id, thought=part.thought)

                        if hasattr(part, 'text') and part.text and not getattr(part, 'thought', False):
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
```

**Step 4: Update error handling for streaming**

Replace the error handling at the end of `handle_message_ready` to use streaming:

```python
    except Exception as e:
        logger.error("Error processing message", conversation_id=conv_id, error=str(e))
        # Send error message through the channel
        async def error_stream() -> AsyncGenerator[str, None]:
            yield "Sorry, I encountered an error processing your message."
        await voice_channel.send_response(conv_id, error_stream())
```

**What changed from Lab 2?**
- Added `tools=[check_flight_status_tool]` and `thinking_config=ThinkingConfig(include_thoughts=True)` to the streaming config
- Added logic to detect function calls in the stream chunks
- When a function call is detected, we execute the tool and then create a **second stream** with the tool result
- Both the initial response and tool-result response are streamed for maximum performance

**What is ThinkingConfig?** `ThinkingConfig(include_thoughts=True)` allows you to see Gemini's reasoning process before it generates a response. This is especially useful when debugging tool calling behavior or understanding how the model makes decisions. The thinking appears in the stream chunks and is logged to the console.

**Step 5: Test streaming tool calls with thinking**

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
2. **Stream** any initial response text
3. **Detect** when it needs to use the `check_flight_status` tool
4. **Execute** the tool to look up flight information
5. **Stream** the final response with status details

**Performance benefits**: By streaming both before and after the tool call, you maintain the low latency benefits:
- Initial acknowledgment can stream immediately (~0.5-0.7s)
- Tool execution happens in parallel with the user hearing the response
- Final results stream as soon as available

**Viewing thinking**: Check your console output to see log messages like:
```
Model thinking | conversation_id=... | thought="The user is asking about a specific flight..."
```

These logs show you exactly how Gemini is reasoning about when to call tools and how to respond to the user. This is incredibly useful for debugging and understanding your agent's behavior!
