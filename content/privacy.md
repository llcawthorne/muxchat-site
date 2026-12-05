---
title: Privacy Policy
description: How MuxChat protects your API keys in Apple Keychain, sends direct device-to-provider requests, and processes voice dictation on-device.
---

**Effective Date:** December 4, 2026

MuxChat is a Bring-Your-Own-Key (BYOK) multi-model AI client built so your
prompts, replies, and API keys never pass through developer servers.

## Data Not Collected

MuxChat operates with **zero developer servers, zero user accounts, zero AI
proxy relays, zero analytics, zero tracking SDKs, and zero ads**. The
developer never sees your prompts, model responses, or API keys.

## Direct Device-to-Provider Requests

Your prompts and conversation context go **directly from your Mac, iPad, or
iPhone** to the AI endpoints or local models you explicitly configure. Each
provider you enable has its own privacy policy governing requests sent to its
API.

## Apple Keychain Storage

API keys are stored exclusively in the system **Apple Keychain** on your device.
Keys are never exported, logged, or sent to any third party other than their
configured provider endpoint.

## Local Thread Persistence

Conversations, summaries, pinned threads, and provider settings are stored
locally on your device in Application Support and UserDefaults.

## On-Device Voice Dictation &amp; Speech

- **Dictation:** Uses Apple's **on-device Speech Recognition**
  (`requiresOnDeviceRecognition = true`). Microphone access is used only while
  actively recording, and audio is never sent to MuxChat or third-party
  transcription APIs.
- **Read-Aloud:** Spoken reply playback uses Apple's on-device
  `AVSpeechSynthesizer`.

## Apple Watch Companion

Prompts dictated on Apple Watch are relayed locally to your paired iPhone via
Apple `WatchConnectivity`. All API keys remain exclusively in your iPhone
Keychain.

## Subscriptions &amp; Billing

All 14-day free trials, Unlimited Annual subscriptions, and Unlimited Lifetime
purchases are processed directly by Apple via StoreKit 2.

## Contact

If you have questions about this Privacy Policy, email
[muxchat@cawthorne.dev](mailto:muxchat@cawthorne.dev).
