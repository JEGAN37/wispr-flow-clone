# Wispr Flow Clone – Voice to Text Desktop App

## Overview
A cross-platform desktop application that enables push-to-talk voice input and real-time speech-to-text transcription using Deepgram.

Built as part of a technical assignment to demonstrate AI-powered desktop application development.

## Tech Stack
- Tauri (Desktop Framework)
- Vue + TypeScript
- Web Audio API
- Deepgram Streaming Speech-to-Text API

## Features
- Push-to-talk voice input
- Microphone permission handling
- Real-time transcription
- Animated, polished UI
- Cross-platform desktop support

## Architecture
- UI Layer: Vue components for interaction
- Audio Layer: Web Audio API with raw PCM streaming
- Transcription Layer: Deepgram WebSocket API
- Desktop Layer: Tauri for native integration

## Key Decisions
- Used raw PCM audio streaming instead of MediaRecorder for reliable real-time transcription
- Explicit WebSocket lifecycle handling
- Environment variables used for API key security

## Known Limitations
- Minimal UI controls (focus on core workflow)
- Single-language transcription

## Setup Instructions
1. Clone the repository
2. Create a `.env` file: ```env        //VITE_DEEPGRAM_KEY=your_deepgram_api_key_here//
3. Install dependencies:npm install
4. Run the app:npm run tauri dev

