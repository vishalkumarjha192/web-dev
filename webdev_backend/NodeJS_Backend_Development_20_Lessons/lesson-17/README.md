# Lesson 17 – Integrating Generative AI APIs with Node.js

> Category: AI backend

## Learning objectives
Understand generative AI, LLMs, model APIs, API keys, fetch/Axios, prompt engineering, streaming, rate limits, tokens and mocking.

## Generative AI and LLMs
Generative AI creates content such as text, code, images or audio. An LLM is trained to process and generate language. An API is a programmatic interface to a hosted model; calling an API is different from training or hosting a model.

## API key security
Store provider credentials on the backend:
```env
AI_API_KEY=your_private_key
```
Never expose private AI keys in browser code or commit them to Git.

## fetch example
```js
const response = await fetch(process.env.AI_API_URL, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${process.env.AI_API_KEY}`
  },
  body: JSON.stringify({
    messages: [{ role: 'user', content: 'Explain Node.js' }]
  })
});

if (!response.ok) throw new Error(`Provider error: ${response.status}`);
const result = await response.json();
```
Endpoint and request format depend on the provider/model; APIs are not interchangeable.

## Axios
```bash
npm install axios
```
```js
const axios = require('axios');
const response = await axios.post(
  process.env.AI_API_URL,
  { prompt: 'Explain Express' },
  { headers: { Authorization: `Bearer ${process.env.AI_API_KEY}` } }
);
```

## Prompt engineering
Specify role/context, task, constraints, output format, examples and relevant input. Treat model output as untrusted; validate before using it in sensitive operations.

## Express AI flow
```text
Frontend -> Express route -> Controller -> AI service -> Provider
Frontend <- JSON or stream <- Controller <----------------------+
```

## Streaming
Streaming sends partial output as generated. Common approaches include Server-Sent Events (SSE) and provider-specific streaming protocols. Handle client disconnects, timeouts and provider errors.

## Tokens, cost and rate limits
Track input/output tokens, set budgets and output caps, apply per-user limits and use bounded retries with backoff. Mock provider responses in Jest to avoid real cost and make tests deterministic.

## Interview / viva
1. What is generative AI?
2. What is an LLM?
3. API vs model?
4. Why keep API keys on backend?
5. fetch vs Axios?
6. What is prompt engineering?
7. What is streaming?
8. What are tokens and rate limits?

## Assignments
1. Build an Express endpoint that calls an AI provider.
2. Add environment-based API key configuration.
3. Add validation, timeout and error handling.
4. Add streaming.
5. Mock provider responses in tests.
