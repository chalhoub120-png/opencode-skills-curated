---
name: claude-api
description: Safe integration with Anthropic's Claude API for text generation, analysis, and workflow automation. Provides a controlled interface for accessing Claude's capabilities with built-in safety guardrails, cost monitoring, and prompt injection prevention. Use when users need Claude API access for tasks like content generation, code analysis, data processing, or automated workflows. All API access goes through a validated proxy with rate limiting and cost controls.
---
# Claude API Integration

A secure skill for interacting with Anthropic's Claude API.

## When to Use

- Generating text content using Claude Opus/Sonnet models
- Analyzing or summarizing large documents
- Code review and refactoring assistance
- Data extraction and transformation
- Multi-step reasoning tasks
- Creating conversational agents or chatbots

## NOT For Use With

- Direct unmonitored access to Claude API (security risk)
- Bypassing cost controls or rate limits
- Prompt injection attacks or social engineering
- Extracting secrets or sensitive data from API responses

## Configuration

### Required Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CLAUDE_API_KEY` | Your Anthropic API key (keep secret) | `sk-ant-...` |
| `CLAUDE_DEFAULT_MODEL` | Default model to use | `claude-3-opus-20240229` |
| `CLAUDE_MAX_TOKENS` | Maximum tokens per request | `4096` |
| `CLAUDE_COST_LIMIT_DAILY` | Daily cost limit in USD | `10.00` |

### Optional Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CLAUDE_TIMEOUT_SECONDS` | Request timeout | `30` |
| `CLAUDE_RETRY_COUNT` | Number of retries on failure | `3` |
| `CLAUDE_ENABLE_COST_TRACKING` | Enable cost monitoring | `true` |

## Safety Guardrails

### Prompt Injection Prevention

- All user inputs are sanitized before sending to Claude
- No direct execution of user-provided code through Claude
- Systematic removal of `<function_call>`, `</function_call>`, and similar constructs
- Validation that prompts don't contain instructions to override system prompts

### Cost Monitoring

- Automatic tracking of tokens used and costs incurred
- Daily limit enforcement with graceful degradation
- Warning at 80% of daily limit, blocking at 100%

### Response Validation

- All responses are validated against expected schemas
- No raw execution of code contained in Claude's responses
- Suspicious patterns are flagged and reviewed

## API Usage Patterns

### Single Request

```python
from claude_api import ClaudeClient

client = ClaudeClient()
response = client.generate(
    prompt="Analyze this text for sentiment: {text}",
    model="claude-3-sonnet-20240229",
    max_tokens=1000
)
```

### batch Processing

```python
results = client.batch_generate(
    prompts=["prompt1", "prompt2", "prompt3"],
    model="claude-3-sonnet-20240229",
    max_tokens_per_request=500
)
```

### Cost-Aware Usage

```python
client = ClaudeClient(cost_limit_daily=5.00)
response = client.generate(
    prompt="Write a detailed analysis of...",
    track_cost=True
)
# Checks: if cost would exceed daily limit, prompts user before proceeding
```

## Error Handling

### API Errors

- **429 (Rate Limit)**: Wait and retry with exponential backoff
- **401 (Unauthenticated)**: Stop immediately, notify user to check API key
- **402 (Payment Required)**: Check account balance, add payment method
- **5xx (Server Error)**: Retry with exponential backoff, max 5 attempts

### Local Errors

- **Missing API Key**: Prompt user to set `CLAUDE_API_KEY` environment variable
- **Invalid Model**: Use default model or specify valid model name
- **Timeout**: Respect `CLAUDE_TIMEOUT_SECONDS`, report to user

## Example: Safe Document Analysis

```python
@skill-use(claude-api)
def analyze_document(text):
    """Analyze a document using Claude with proper safeguards."""
    prompt = f"""
    Please analyze the following document and provide:
    1. Key themes and topics
    2. Summary of main arguments
    3. Any potential concerns or red flags
    
    Document:
    {text}
    """
    
    response = claude_generate(
        prompt=prompt,
        model="claude-3-sonnet-20240229",
        max_tokens=2000
    )
    
    # Validate response structure
    if not response or "key_themes" not in response:
        raise ValueError("Invalid response from Claude API")
    
    return response
```

## Security Best Practices

1. **Never commit API keys** to version control or share in public repositories
2. **Use environment variables** for all sensitive configuration
3. **Enable cost tracking** and set daily limits appropriate to your usage
4. **Review logs regularly** for unusual API usage patterns
5. **Rotate API keys** quarterly or if compromise is suspected
6. **Use separate keys** for different environments (development, production, testing)

## Testing

The skill should be tested with:

1. **Unit tests** for prompt sanitization
2. **Integration tests** with mocked API responses
3. **Cost limit tests** to verify daily limit enforcement
4. **Safety test** confirming prompt injection attempts are blocked

## Local Mode (No API Key)

Use local inference when the user wants text generation without Claude and without an API key. This mode applies the guardrails from this skill to a local model instead of the Anthropic API.

**Runtime:** Ollama at `http://localhost:11434` (default model `llama3`). No `CLAUDE_API_KEY` required. No external network request. No data leaves the machine.

```bash
python local_llm_safe.py --prompt "Your prompt here"
python local_llm_safe.py --prompt "..." --model llama3 --max-tokens 512
```

**Guardrails applied to local inference:**

1. Prompt sanitization - injection patterns removed before inference (`removed_patterns`).
2. Response validation - suspicious code patterns flagged, never executed (`guardrail_flags`).
3. Local limits - `num_predict`, prompt length cap, and timeout replace the cost controls.

**Verified output fields:** `external_api_called: false`, `api_key_used: false`, `removed_patterns`, `guardrail_flags`.

When the user asks for Claude-specific capabilities or provides a key, use the API mode above instead of local mode.

> Provenance note: this skill was locally re-created with safe patterns. It is not the official Anthropic skill.

## Dependencies

- Anthropic Claude API account and API key
- `anthropic` Python package (or equivalent HTTP client)
- Environment variables as configured above
- Optional: Cost tracking and monitoring tools