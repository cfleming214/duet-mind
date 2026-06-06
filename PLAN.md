# DuetMind

## Overview
DuetMind is a real-time conversational AI app that learns your communication style, personality quirks, and preferences to predict and complete your thoughts naturally. Experience seamless, intuitive conversations where the AI becomes your perfect conversation partner.

## Tech Stack
- **Expo & React Native** — Cross-platform mobile framework with fast iteration
- **Firebase Realtime Database & Cloud Firestore** — Real-time message sync and user profile storage
- **OpenAI API (GPT-4)** — Core AI engine with fine-tuning via user conversation history
- **Redux Toolkit** — State management for conversation threads and AI learning parameters
- **Expo WebSocket** — Low-latency real-time thought completion streaming

## Features
1. **Intelligent Thought Completion** — AI predicts and suggests how to finish your sentences based on learned communication patterns
2. **Vibe Learning Profile** — System builds a dynamic personality model from your conversation history, tone, and word choices
3. **Real-Time Collaborative Chat** — Type naturally while AI provides contextual suggestions mid-thought
4. **Conversation Memory** — AI recalls previous topics, preferences, and inside jokes across sessions
5. **Dual-Mode Interaction** — Switch between "co-pilot" mode (suggestions) and "full chat" mode (independent responses)
6. **Personality Export** — Share your learned AI vibe profile with friends for cross-app consistency
7. **Offline Queue** — Messages compose offline and sync when connection restored
8. **Custom Tone Adjustments** — Fine-tune AI formality level, humor style, and response length preferences

## Key Screens
- **Onboarding & Vibe Setup** — Guided chat to establish initial personality baseline
- **Main Chat Interface** — Dual-pane message view with inline thought completion suggestions
- **Conversation History** — Timeline view of all chats with AI memory summaries
- **Vibe Profile Settings** — Adjust learned personality traits, communication style, and preferences
- **Export & Share** — Generate shareable vibe profiles and manage cross-device sync

## Core Components
- **CompletionSuggestion** — Floating suggestion bar with predicted text completions
- **VibeLearner** — Redux slice managing user personality vector and conversation embeddings
- **RealtimeMessageSync** — WebSocket wrapper for Firebase real-time updates
- **OfflineMessageQueue** — AsyncStorage persistence for offline-first message handling

## Roadmap

### Week 1
- Set up Expo project with Firebase integration and Redux store architecture
- Build core chat UI with message input, display, and suggestion bar components
- Implement basic OpenAI API integration with hardcoded prompt templates

### Week 2–3
- Develop VibeLearner to extract personality vectors from conversation history
- Create fine-tuning pipeline to adapt AI responses to learned user vibe
- Build conversation history screen with search and replay functionality
- Set up offline message queue with AsyncStorage persistence

### Week 4+
- Implement real-time WebSocket streaming for thought completion
- Add conversation memory recall system with semantic similarity search
- Build personality export/share feature with QR code distribution
- Deploy analytics dashboard tracking vibe learning effectiveness
- Optimize embedding generation and response latency

## Monetisation
Freemium model with unlimited basic chat, premium tier ($4.99/month) unlocking advanced vibe customization, conversation memory limits, and offline mode.
