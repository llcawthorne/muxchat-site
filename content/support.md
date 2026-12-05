---
title: Support
description: Get help with MuxChat, BYOK API billing, gateway setup, on-device voice dictation, and the Apple Watch companion.
---

Need help configuring a provider, troubleshooting an API response, or sharing
feedback? Email us anytime at
[muxchat@cawthorne.dev](mailto:muxchat@cawthorne.dev). You can also check the
[Setup Guide](/setup/) for step-by-step gateway instructions.

## Frequently Asked Questions

### How does BYOK billing work?

MuxChat is a Bring-Your-Own-Key client with zero token markup. Any API token
usage is billed directly by your chosen AI provider or gateway (or free if you
use local Ollama, free-tier Gemini, or `:free` OpenRouter models).

### What is included in the free tier vs. paid unlock?

The **Free Tier** includes up to **3 real registered providers** free forever,
plus **unlimited Mock providers** for offline testing. Upgrading to **Unlimited
Annual** (`$9.99/year` after a 14-day free trial) or **Unlimited Lifetime**
(`$24.99` one-time) unlocks unlimited providers across Mac, iPad, iPhone, and
Apple Watch.

### How do shared gateway keys work?

Models imported from the same gateway (such as OpenRouter or AWS Bedrock) share
one Apple Keychain entry. If an API key expires or you rotate it, updating it
on one model automatically updates every sibling model from that gateway.

### Does voice dictation use my API quota?

No. MuxChat uses Apple's on-device Speech Recognition (`requiresOnDeviceRecognition`),
so dictating prompts consumes zero Whisper or third-party API credits and keeps
your audio on-device.

### How does the Apple Watch companion work?

MuxChat Watch (`watchOS 11+`) lets you dictate a prompt from your wrist, toggle
**Brief Replies**, swipe color-coded model cards with the Digital Crown, listen
aloud, or retry failed models. Prompts relay locally to your paired iPhone via
`WatchConnectivity`, keeping your API keys in iPhone Keychain and saving the
full thread to your iPhone.
