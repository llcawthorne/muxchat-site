---
title: Privacy Policy
description: How MuxChat protects your API keys in Apple Keychain, requires per-provider data-sharing permission, handles Mac/iOS and Watch dictation, and handles optional support emails.
---

**Effective Date:** December 7, 2026

MuxChat is a Bring-Your-Own-Key (BYOK) multi-model AI client built so your
prompts, replies, and API keys never pass through developer servers.

## Data Not Collected

MuxChat operates with **zero developer servers, zero user accounts, zero AI
proxy relays, zero analytics, zero tracking SDKs, and zero ads**. The
developer never sees your prompts, model responses, or API keys.

## Direct Device-to-Provider Requests & Sharing Permissions

Your prompts and conversation context go **directly from your Mac, iPad, or
iPhone** to the AI endpoints or local models you explicitly configure. Each
provider you enable has its own privacy policy governing requests sent to its
API.

- **Explicit Per-Provider Permission:** Before MuxChat sends any chat prompt,
  retry, context compaction request, or iPhone-relayed Watch prompt to an
  external AI provider, gateway, self-hosted endpoint, or Apple Private Cloud
  Compute, you must explicitly grant data-sharing permission for that provider.
- **Endpoint-Bound & Revocable:** Permission is tied to the specific configured
  endpoint destination. If you change a provider's endpoint, permission resets
  until you approve the new destination. You can revoke permission or disable a
  provider at any time in that provider's settings.
- **On-Device & Offline Modes:** Built-in Mock providers and on-device Apple
  Intelligence run locally and do not send conversation data to external
  endpoints.

## Apple Keychain Storage

API keys are stored exclusively in the system **Apple Keychain** on your device.
Keys are never exported, logged, or sent to any third party other than their
configured provider endpoint.

## Local Thread Persistence

Conversations, summaries, pinned threads, and provider settings are stored
locally on your device in Application Support and UserDefaults.

## Voice Dictation, Speech & Apple Watch

- **Mac, iPad & iPhone Dictation:** Composer voice dictation uses Apple's
  **on-device Speech Recognition** (`requiresOnDeviceRecognition = true`).
  Microphone access is used only while actively recording, and audio is never
  sent to MuxChat or third-party transcription APIs.
- **Apple Watch Dictation & Relay:** Prompt input on Apple Watch uses watchOS's
  native system dictation (`TextFieldLink`), which is processed by Apple
  according to your Apple Watch Dictation settings (on-device on supported
  Apple Watch models or via Apple's system Dictation service). Once transcribed,
  the prompt text is relayed locally to your paired iPhone via Apple
  `WatchConnectivity`; all API keys remain exclusively in your iPhone Keychain.
- **Read-Aloud:** Spoken reply playback uses Apple's on-device
  `AVSpeechSynthesizer`.

## Subscriptions & Billing

All 2-week free trials, Annual subscriptions, and Lifetime purchases are
processed directly by Apple via StoreKit 2.

## Optional Support Emails

Contacting support is completely optional. If you email
[muxchat@cawthorne.dev](mailto:muxchat@cawthorne.dev), your email address and
any information you choose to include are used solely to reply to your support
request or feedback, and are never sold, shared for marketing, or linked to
in-app usage.

## Contact

If you have questions about this Privacy Policy, email
[muxchat@cawthorne.dev](mailto:muxchat@cawthorne.dev).
