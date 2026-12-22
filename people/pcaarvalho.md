---
github: pcaarvalho
name: Pedro Neto
headline: Founder of Scrokroad | AI infrastructure, LLM gateways and inference APIs
availability: open-to-offers
open_to: consulting, contract, collaboration
work_mode: remote
timezone: UTC-3
areas: LLM gateways, inference APIs, tool calling, streaming, Rust, Python, TypeScript
links: https://scrokroad.com, https://www.linkedin.com/in/pedro-carvalho-5270bb341/
---

## What I can do for you

I build inference APIs that let developers run open-weight models with the SDKs and coding agents they already use. I can trace why a client rejects a streamed response or loses a tool result between turns, then write a regression test for the fix.

## Proof of work

- [Mullama #93 — Tool use for Anthropic Messages](https://github.com/local-llm-net/mullama/pull/93) (merged). I added support for `tools`, `tool_choice` and system prompts made of text blocks to Mullama’s `/v1/messages` endpoint. I wrote Rust unit tests and an integration test using Anthropic’s Python SDK. With Qwen2.5 running locally, I verified that the SDK could assemble a streamed tool call and that the model could respond after receiving a tool result.

## Experience

I founded [Scrokroad](https://scrokroad.com), where I develop an LLM gateway compatible with OpenAI Chat Completions and Anthropic Messages. Developers can inspect each request to see which model handled it, how many tokens it used and what it cost.

## How to reach me

I’m open to remote consulting, contract work and open-source collaboration. [Message me on LinkedIn](https://www.linkedin.com/in/pedro-carvalho-5270bb341/) with the model and client you’re working with.
