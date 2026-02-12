# Usage:
 - Go to https://wandb.ai/authorize and export your API key in your env or pass it to the liteLLM command below directly
 - `pip install litellm[proxy]`
 - `docker run -rm -d --name litellm-redis -p 63791:63791 redis:alpine`
 - `WANDB_API_KEY="YOUR_API_KEY" litellm --config proxy.yaml --port 12020`
 - `alias claude="ANTHROPIC_BASE_URL=http://0.0.0.0:12020 ANTHROPIC_AUTH_TOKEN='' CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 claude"`
 - Note: If agents are getting stuck on tools, uncomment the system prompt in the litellm proxy. Some models need that

# Customization:
 - Defaults to mapping Sonnet, Opus & Haiku to Kimi-K2.5
 - Set the model field in proxy.yaml to the inference model you want to use in place Kimi. Make sure to keep `openai/` prefix
