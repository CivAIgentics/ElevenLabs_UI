# Voice Chat COM AI - ElevenLabs Widget

A voice chat widget with real-time transcription capabilities, powered by ElevenLabs AI agents and branded by COM AI TEAM.

## Features

- **Real-time Transcription**: Displays both user and AI messages as they are spoken during voice conversations
- **Voice & Text Chat**: Supports both voice and text-based conversations
- **Custom Branding**: Shows "Powered by COM AI TEAM" below the widget
- **Live Audio Visualization**: Real-time visual feedback with animated orb during conversations
- **Connection Status**: Clear visual indicators for connection state
- **Message History**: Persistent conversation history with copy functionality
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## Setup

### Prerequisites

1. ElevenLabs API Key
2. ElevenLabs Agent ID

### Environment Variables

Add the following to your `.env` file:

```bash
NEXT_PUBLIC_ELEVENLABS_AGENT_ID=your_agent_id_here
```

### Installation

1. Add the widget to your project using the registry system
2. Configure your ElevenLabs agent ID in the environment variables
3. Deploy or run locally

## Usage

The widget provides two interaction modes:

### Voice Mode
1. Click the microphone icon to start a voice conversation
2. Speak naturally - your words will be transcribed in real-time
3. The AI responds with voice and the transcription appears in the chat
4. Click the phone icon to end the call

### Text Mode
1. Type your message in the input field
2. Press Enter or click the send button
3. The AI responds with text

## Customization

You can customize the widget by modifying:

- **Agent Configuration**: Update `DEFAULT_AGENT` in `page.tsx`
- **Branding Text**: Change the "Powered by COM AI TEAM" text in the component
- **Visual Theme**: Adjust colors and styling using Tailwind CSS classes
- **Orb Colors**: Modify the Orb component's color props

## Technical Details

- Built with Next.js and React
- Uses `@elevenlabs/react` for conversation management
- Real-time audio processing with Web Audio API
- WebRTC for voice communication
- WebSocket for text-only mode

## API Reference

The widget uses the ElevenLabs Conversation API with the following callbacks:

- `onConnect`: Triggered when connection is established
- `onDisconnect`: Triggered when connection ends
- `onMessage`: Receives messages in real-time (enables transcription display)
- `onError`: Handles connection and conversation errors

## License

This widget is part of the ElevenLabs UI component library.
