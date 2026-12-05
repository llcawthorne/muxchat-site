---
title: Setup Guide
description: Connect OpenRouter, AWS Bedrock, LiteLLM Proxy, NanoGPT, Vercel AI Gateway, direct APIs, or local Ollama to MuxChat in minutes.
jumpLinks:
  - id: openrouter
    label: OpenRouter (Recommended)
  - id: aws-bedrock
    label: AWS Bedrock
  - id: litellm
    label: LiteLLM Proxy
  - id: nanogpt
    label: NanoGPT
  - id: vercel
    label: Vercel AI Gateway
  - id: hybrid
    label: Hybrid & Local
  - id: keychain
    label: Shared Keychain & Live Models
---

A **Multi-Model Gateway** is the fastest way to start with MuxChat: one API
key and one balance unlock dozens of frontier models, live model discovery, and
shared Keychain key rotation—while still letting you mix in direct keys (like
Google Gemini) or local Ollama models.

## 1. OpenRouter (Recommended Default) {#openrouter}

**Why pick it:** One pay-as-you-go balance (0% token markup) unlocks Claude,
GPT, Gemini, DeepSeek, Grok, and `:free` models like Llama 3.3 70B.

- **Endpoint:** `https://openrouter.ai/api/v1/chat/completions` *(pre-filled in
  MuxChat)*
- **Console:** [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)

**Steps:**

1. Create an OpenRouter account and optionally add $5–$10 in pay-as-you-go
   credits (or test with `:free` models first).
2. Open **Settings → API Keys** and create a new API key.
3. In MuxChat, choose **Add Provider → Multi-Model Gateways → OpenRouter**,
   paste your key, tap **Fetch Live Models**, and check off the models you want
   to compare.

## 2. AWS Bedrock (Native Converse API) {#aws-bedrock}

**Why pick it:** Pay-per-token through your own personal or work AWS account
(works with AWS Free Tier credits) across Anthropic Claude, Amazon Nova,
DeepSeek R1, Meta Llama, Mistral, and more—using Amazon Bedrock's modern
**Bearer API keys** with no IAM SigV4 signing headaches.

- **Endpoint:** `https://bedrock-runtime.<region>.amazonaws.com` *(pick your
  AWS region directly in MuxChat, e.g., `us-east-1`, `us-west-2`,
  `eu-central-1`, or `ap-northeast-1`)*
- **Console:** [console.aws.amazon.com/bedrock/home#/api-keys](https://console.aws.amazon.com/bedrock/home#/api-keys)

**Steps:**

1. Sign in to the **Amazon Bedrock Console** in your chosen AWS region and open
   **API Keys**.
2. Generate a Bedrock API key (Bearer token) for that region and ensure your
   desired models or inference profiles are accessible.
3. In MuxChat, choose **Add Provider → Multi-Model Gateways → AWS Bedrock**,
   select your matching AWS region, paste the Bearer key, and tap **Fetch Live
   Models** to discover cross-region inference profiles and foundation models.

> **Tip:** Because all Bedrock models share one Keychain entry in MuxChat,
> rotating an expiring Bedrock key on one model updates all sibling Bedrock
> models at once.

## 3. LiteLLM Proxy (Self-Hosted) {#litellm}

**Why pick it:** Unify local models (Ollama, vLLM, Qwen, Llama) and cloud APIs
behind your own self-hosted gateway on your Mac, home server, or Tailscale
tailnet.

- **Endpoint:** `http://localhost:4000/v1/chat/completions` *(or your LAN IP,
  `.local` hostname, or Tailscale `.ts.net` URL—MuxChat supports local
  networking and Tailscale out of the box)*
- **Docs:** [docs.litellm.ai/docs/simple_proxy](https://docs.litellm.ai/docs/simple_proxy)

**Steps:**

1. Start LiteLLM Proxy on your Mac, LAN server, or Tailscale host (default port
   `4000`).
2. In MuxChat, choose **Add Provider → Multi-Model Gateways → LiteLLM Proxy**
   and enter your proxy URL.
3. Enter your proxy master key if configured (optional if auth is disabled
   locally), tap **Fetch Live Models**, and select your configured model
   aliases.

## 4. NanoGPT (No-Expiry Pay-as-You-Go) {#nanogpt}

**Why pick it:** Simple pay-per-prompt wallet whose credits never expire,
covering OpenAI, Anthropic Claude, Google Gemini, DeepSeek, and more through
one OpenAI-compatible key.

- **Endpoint:** `https://api.nano-gpt.com/api/v1/chat/completions`
  *(pre-filled in MuxChat)*
- **Console:** [nano-gpt.com/api](https://nano-gpt.com/api)

**Steps:**

1. Create a NanoGPT account and add pay-as-you-go credit.
2. Copy your API key from the NanoGPT API settings page.
3. In MuxChat, choose **Add Provider → Multi-Model Gateways → NanoGPT**, paste
   your key, tap **Fetch Live Models**, and pick any models to compare.

## 5. Vercel AI Gateway {#vercel}

**Why pick it:** Access OpenAI, Anthropic, Google, xAI, and Mistral behind one
unified OpenAI-compatible gateway tied to your existing Vercel account.

- **Endpoint:** `https://ai-gateway.vercel.sh/v1/chat/completions`
  *(pre-filled in MuxChat)*
- **Docs:** [vercel.com/docs/ai-gateway](https://vercel.com/docs/ai-gateway)

**Steps:**

1. Open **AI Gateway** in your Vercel dashboard and generate an AI Gateway API
   key.
2. In MuxChat, choose **Add Provider → Multi-Model Gateways → Vercel AI
   Gateway**, paste your key, and tap **Fetch Live Models** (models use
   `creator/model` IDs such as `anthropic/claude-sonnet-4.6`).
3. Check off the models you want in your comparison swarm.

## Direct, Local &amp; Hybrid Setups {#hybrid}

> **Mix &amp; Match Example:** Pair **AWS Bedrock** (for Claude, Nova, and
> DeepSeek) with a direct **Google Gemini** key (free tier available) and a
> local **Ollama** model running on your Mac or Tailscale (`.ts.net`) server.
>
> **Try Without Any Keys:** Add built-in **Mock Providers** anytime to test
> Stepped Reveal, Fastest First, and Retry Failed completely offline.

## Shared Keychain Credentials &amp; Fetch Live Models {#keychain}

- **Shared Keychain Credentials:** Models imported from the same gateway share
  one secure Apple Keychain entry. When you rotate an expiring key on one
  model, every sibling model from that gateway updates automatically.
- **Fetch Live Models:** Instead of typing model IDs by hand, MuxChat queries
  your configured gateway directly from your device so you can check off
  available models in seconds.
