# HuggingFace Chatbot - Specification

## 1. Project Overview

- **Project Name**: HuggingFace AI Chatbot
- **Type**: Single-page web application
- **Core Functionality**: A chatbot that uses HuggingFace's free Inference API to generate AI responses
- **Target Users**: Anyone wanting to interact with AI models through a clean interface

## 2. UI/UX Specification

### Layout Structure

- **Container**: Centered chat container (max-width: 800px)
- **Header**: Fixed top header with title and subtitle
- **Chat Area**: Scrollable message container taking remaining viewport height
- **Input Area**: Fixed bottom input bar with message input and send button

### Responsive Breakpoints

- Mobile: < 600px (full width, smaller padding)
- Desktop: >= 600px (centered container with margins)

### Visual Design

#### Color Palette (Dark Theme)

- **Background (body)**: #0d0d0d (near black)
- **Background (chat container)**: #1a1a1a (dark gray)
- **User message bubble**: #2d2d2d (medium dark)
- **AI message bubble**: #1e3a5f (dark blue accent)
- **Primary accent**: #00d4ff (cyan/electric blue)
- **Secondary accent**: #ff6b6b (coral red for errors)
- **Text (primary)**: #e8e8e8 (off-white)
- **Text (secondary)**: #888888 (gray)
- **Input background**: #252525
- **Input border**: #3d3d3d
- **Input border focus**: #00d4ff

#### Typography

- **Font Family**: 'Outfit' from Google Fonts (modern, clean geometric sans-serif)
- **Header Title**: 28px, font-weight 700
- **Header Subtitle**: 14px, font-weight 400
- **Message Text**: 15px, font-weight 400
- **Input Text**: 15px
- **Timestamp**: 11px, font-weight 300

#### Spacing System

- Container padding: 20px
- Message bubble padding: 14px 18px
- Message gap: 16px
- Input area padding: 16px

#### Visual Effects

- Message bubbles: border-radius 18px (user: top-right corner, AI: top-left corner)
- Subtle box-shadow on chat container: 0 8px 32px rgba(0, 212, 255, 0.1)
- Smooth transitions on all interactive elements (0.2s ease)
- Send button glow effect on hover

### Components

#### Header

- Title: "AI Chatbot" with cyan accent on "AI"
- Subtitle: "Powered by HuggingFace Inference API"
- Small animated gradient line below

#### Message Bubbles

- User messages: Right-aligned, dark gray background
- AI messages: Left-aligned, dark blue background with cyan left border accent
- Each message shows:
  - Message text
  - Timestamp (right-aligned, muted color)
  - Avatar indicator (user: 👤, AI: 🤖)

#### Typing Animation

- Three bouncing dots animation
- Appears in AI message bubble style
- Shows while waiting for API response

#### Input Area

- Text input field with placeholder "Type your message..."
- Send button with arrow icon (→)
- Button changes to loading state during API call
- Enter key sends message

## 3. Functionality Specification

### Core Features

1. **Send Message**: User types message and presses Enter or clicks send
2. **API Integration**: Uses HuggingFace Inference API with free endpoint
3. **Model**: "microsoft/Phi-3-mini-4k-instruct" (lightweight, fast, good for chat)
4. **Display Response**: Shows AI response in chat
5. **Typing Indicator**: Shows animation while waiting for response
6. **Auto-scroll**: Chat scrolls to bottom on new message
7. **Message History**: Stores messages in DOM (clears on refresh)

### User Interactions

- Type message in input field
- Press Enter or click Send button to submit
- Press Shift+Enter for new line (optional)
- Clear chat button in header (optional enhancement)

### API Details

- **Endpoint**: `https://api-inference.huggingface.co/models/microsoft/Phi-3-mini-4k-instruct`
- **Method**: POST
- **Headers**:
  - `Content-Type: application/json`
  - `Authorization: Bearer {HF_TOKEN}` (user needs to provide their token)
- **Body**:

```
json
  {
    "inputs": "<|system|>\nYou are a helpful AI assistant.<|end|>\n<|user|>\n{user_message}<|end|>\n<|assistant|>\n",
    "parameters": {
      "max_new_tokens": 256,
      "temperature": 0.7,
      "top_p": 0.9
    }
  }

```

- **Response**: Parse generated_text from response

### Edge Cases

- Empty message: Do not send, show visual feedback
- API error: Display error message in chat
- Network error: Display "Connection error" message
- Very long response: Handle gracefully with text wrapping

## 4. Acceptance Criteria

### Visual Checkpoints

- [ ] Dark theme applied correctly with specified colors
- [ ] Messages properly aligned (user right, AI left)
- [ ] Typing animation visible during API call
- [ ] Responsive layout works on mobile and desktop
- [ ] Smooth transitions on all interactions

### Functional Checkpoints

- [ ] User can type and send messages
- [ ] API is called with user message
- [ ] AI response displays in chat
- [ ] Typing indicator shows during loading
- [ ] Chat auto-scrolls to latest message
- [ ] Enter key sends message

## 5. Technical Notes

- Single HTML file with embedded CSS and JS (for simplicity)
- Uses Outfit font from Google Fonts
- SVG icons for send button
- No external dependencies beyond Google Fonts
- API token input field for user to enter their HF token (stored in localStorage for convenience)
