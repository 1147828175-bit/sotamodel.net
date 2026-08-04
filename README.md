<img width="1280" height="661" alt="Screenshot 2026-08-04 at 18 04 14" src="https://github.com/user-attachments/assets/4e15f677-a6e4-4bc7-87c1-ffc4339f6c35" /># sotamodel.net
Access frontier models at zero cost

Base URL
https://www.sotamodel.net

API Key
sk-your-token

Format
OpenAI / Anthropic Compatible



curl https://www.sotamodel.net/v1/messages \
  -H "x-api-key: sk-your-token" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-fable-5-max",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'

  Replace base_url and api_key to use with any OpenAI- or Anthropic-compatible client
