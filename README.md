# Dai Phan's Personal Chatbot API

A FastAPI-based chatbot API that simulates conversation with Dai Phan based on his LinkedIn profile and personal summary.

## Features

- Responds to questions about Dai's career, background, skills, and experience
- Records user contact information for follow-up
- Tracks unanswerable questions
- Sends notifications via Pushover
- Ready for integration with Next.js frontend

## Setup

1. Clone the repository
2. Create a `.env` file with the following variables:
   ```
   OPENAI_API_KEY=your_openai_api_key
   OPENAI_BASE_URL=https://api.openai.com/v1 (optional)
   PUSHOVER_TOKEN=your_pushover_token
   PUSHOVER_USER=your_pushover_user
   ```
3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

## Running the API

```bash
python chatbot.py
```

The API will be available at `http://localhost:8000`.

## API Endpoints

### POST /api/chat

Send a message to the chatbot.

**Request Body:**

```json
{
  "message": "Tell me about Dai's skills",
  "history": [
    {
      "role": "user",
      "content": "Hi there"
    },
    {
      "role": "assistant",
      "content": "Hello! I'm Dai Phan's digital assistant. How can I help you today?"
    }
  ]
}
```

**Response:**

```json
{
  "response": "Dai is a software engineer with expertise in..."
}
```

### GET /api/health

Check if the API is running.

**Response:**

```json
{
  "status": "ok"
}
```

## Next.js Integration

To integrate with a Next.js frontend, make API calls to the endpoints above. Example:

```javascript
// Example Next.js API call
async function sendMessage(message, history) {
  const response = await fetch("http://localhost:8000/api/chat", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      message,
      history,
    }),
  });

  return await response.json();
}
```
