# 5-Minute Presentation Script

## 1) Problem Statement (Approx. 1 minute)

Good morning everyone.  
Today I am presenting our project: **AI Legal Terms Explainer Chatbot**.

The problem we are solving is simple but very important: legal language is difficult for normal people to understand.  
Most contracts, terms and conditions, and legal notices use technical wording such as *indemnify*, *jurisdiction*, and *breach*.  
Because of this, non-lawyers often accept agreements without fully understanding their rights and responsibilities.

So the gap is clear: people need legal content in plain language, quickly and accurately.

## 2) Our Solution (Approx. 1 minute)

We built an AI-powered chatbot that takes legal text as input and returns:

1. A plain English explanation  
2. A short summary  
3. A real-life example or analogy

This format helps users understand both the meaning and the practical impact of a legal clause.

We also added optional highlighting of difficult legal terms and short definitions, so users can learn legal vocabulary while reading.

## 3) Technology Used (Approx. 1 minute)

Our architecture is full-stack:

- **Frontend:** HTML, CSS, and Vanilla JavaScript
  - Chat-style UI, responsive design, loading spinner, dark mode toggle
- **Backend:** Node.js with Express
  - API endpoint: `POST /api/explain`
- **AI Integration:** OpenAI API
  - We use a structured prompt and return JSON output
  - If API key is not available, the app uses a mock fallback response so the demo still works

This makes the project practical for both development and demonstration environments.

## 4) Demo Walkthrough (Approx. 1.5 minutes)

Let me explain the user flow:

1. User opens the chatbot interface in the browser.
2. User pastes a legal sentence, for example:
   - “This agreement shall be governed by the laws of India…”
3. On clicking **Send**, the app shows a loading animation.
4. Backend receives the text at `/api/explain`.
5. AI processes it using our internal prompt and returns structured fields.
6. UI displays:
   - Plain English interpretation
   - Short summary
   - Real-life example
   - Difficult terms with definitions, when available

This gives fast, digestible legal understanding without requiring legal training.

## 5) Future Scope and Closing (Approx. 0.5 minutes)

There are many ways to extend this project:

- Contract risk detection and red-flag highlighting
- PDF upload for full contract analysis
- Multi-language support
- Saved chat history and user accounts
- Voice interaction for accessibility

To conclude: our chatbot improves legal accessibility by converting complex legal text into language normal users can understand and act on.  
Thank you.
