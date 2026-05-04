# AI Legal Terms Explainer Chatbot

An AI-powered full-stack chatbot that converts difficult legal language into simple, plain English for non-lawyers.

## Features

- ChatGPT-style chat interface with user and bot message bubbles.
- Input legal terms, clauses, or contract snippets.
- AI-generated output in three parts:
  - Plain English explanation
  - Short summary
  - Real-life example
- Optional difficult legal term highlighting with short definitions.
- Loading spinner while the AI response is being generated.
- Responsive modern UI with light/dark theme toggle.
- Validation and robust error handling.
- OpenAI API integration with automatic mock fallback when API key is not configured.

## Tech Stack

- Frontend: HTML, CSS, Vanilla JavaScript
- Backend: Node.js + Express
- AI Integration: OpenAI API (`gpt-4o-mini`) with mock function fallback

## Project Structure

```text
project/
 ├── client/
 │    ├── index.html
 │    ├── style.css
 │    ├── script.js
 ├── server/
 │    ├── server.js
 │    ├── routes.js
 ├── package.json
 ├── README.md
 ├── PRESENTATION_SCRIPT.md
```

## Installation and Run

1. Clone or download this project.
2. Open terminal in the project root.
3. Install dependencies:

```bash
npm install
```

4. (Optional) Set OpenAI API key:
   - PowerShell:
   ```powershell
   $env:OPENAI_API_KEY="your_api_key_here"
   ```
   - Or set it in your system/user environment variables.
5. Start the server:

```bash
npm start
```

6. Open the app in browser:
   - [http://localhost:3000](http://localhost:3000)

## API Usage

### Endpoint

- `POST /api/explain`

### Request Body

```json
{
  "text": "legal text here"
}
```

### Response Body

```json
{
  "simplified": "Easy explanation in plain English",
  "summary": "Short summary",
  "example": "Real-life example/analogy",
  "difficultTerms": [
    { "term": "governed", "definition": "officially controlled by law or rules" }
  ]
}
```

### Error Example

```json
{
  "error": "Input text is required."
}
```

## Sample Testing Inputs

Try these in the UI:

1. `This agreement shall be governed by the laws of India and subject to the exclusive jurisdiction of courts in Delhi.`
2. `The party of the first part agrees to indemnify and hold harmless the party of the second part from all liabilities arising from breach of warranty.`
3. `Any dispute arising out of or in connection with this contract shall be resolved by arbitration in accordance with applicable statutory provisions.`

## Error Handling Included

- Empty text validation on frontend and backend.
- Graceful API/network error display in the chat.
- Fallback mock response if OpenAI key is missing or AI call fails.
- Global Express error middleware for unexpected server exceptions.

## Screenshots

Add screenshots after running the app:

- `docs/screenshot-chat-light.png` (placeholder)
- `docs/screenshot-chat-dark.png` (placeholder)
- `docs/screenshot-response-example.png` (placeholder)

## Future Enhancements

- Multi-language simplification (Hindi, Spanish, etc.)
- Clause risk scoring and red-flag detection
- User authentication and chat history
- Upload and parse full PDF contracts
- Voice input/output support
