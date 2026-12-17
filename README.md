# Smart Email Assistant

AI-powered email reply generator. Paste an email, pick a tone, and get a professional, context-aware reply drafted by a large language model (Google Gemini) through a Spring Boot REST API and a React front end.

## Features

- Generates a reply from the pasted email content, without a subject line
- Optional tone: professional, casual or friendly
- One-click **Copy to Clipboard** for the generated reply
- Loading and error states in the UI
- Stateless REST API, so any client can call it (web app, scripts, a future browser extension)

## How it works

```mermaid
sequenceDiagram
    participant UI as React app (Vite + MUI)
    participant API as Spring Boot API
    participant LLM as Gemini API
    UI->>API: POST /api/email/generate {emailContent, tone}
    API->>API: Build prompt from email + tone
    API->>LLM: generateContent request (WebClient)
    LLM-->>API: JSON response
    API->>API: Extract candidates[0].content.parts[0].text
    API-->>UI: Reply text
```

1. The React app sends the email text and tone to `POST /api/email/generate`.
2. `EmailGeneratorController` hands the request to `EmailGeneratorServive`, which builds a prompt and calls the Gemini `generateContent` endpoint with Spring WebFlux's `WebClient`.
3. The service parses the model's JSON response and returns the generated text.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 3.5, Spring Web, Spring WebFlux (`WebClient`), Lombok, Maven |
| Frontend | React, Vite, Material UI, Axios |
| AI | Google Gemini API (`generateContent`) |

## Project structure

```
.
├── email-writer/          Spring Boot backend (Maven)
│   └── src/main/java/com/email/writer/
│       ├── EmailWriterApplication.java
│       ├── EmailGeneratorController.java   REST endpoint
│       ├── EmailGeneratorServive.java      prompt building + Gemini call
│       └── EmailRequest.java               request body (emailContent, tone)
├── src/                   React front end (App.jsx, main.jsx)
├── index.html
└── email-writer-ext/      reserved for a browser extension (not implemented yet)
```

## Getting started

### Prerequisites

- JDK 21
- Node.js (current LTS) and npm
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### 1. Configure the API key (never commit it)

The backend reads two properties: `gemini.api.url` and `gemini.api.Key`.

Create `email-writer/config/application.properties`. Spring Boot loads this file automatically when started from the `email-writer` folder, and it is git-ignored:

```properties
gemini.api.Key=YOUR_GEMINI_API_KEY
```

`gemini.api.url` is already set in `src/main/resources/application.properties`. Add it to the file above only if you want to point at a different Gemini model.

Alternatively, pass the key for a single run:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--gemini.api.Key=YOUR_GEMINI_API_KEY"
```

### 2. Run the backend

```bash
cd email-writer
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

The API starts on <http://localhost:8080>.

### 3. Run the front end

From the repository root:

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually <http://localhost:5173>). The app calls `http://localhost:8080/api/email/generate`.

## API reference

### `POST /api/email/generate`

Request body (`application/json`):

| Field | Type | Required | Description |
|---|---|---|---|
| `emailContent` | string | yes | The email you want to reply to |
| `tone` | string | no | For example `professional`, `casual`, `friendly` |

Example:

```bash
curl -X POST http://localhost:8080/api/email/generate \
  -H "Content-Type: application/json" \
  -d '{"emailContent":"Hi, can we move tomorrow'"'"'s meeting to 3 PM?","tone":"professional"}'
```

Response: `200 OK` with the generated reply as plain text.

Notes:

- If the model's response cannot be parsed, the endpoint returns a text message beginning with `Error processing request:`.
- CORS is currently open to all origins (`@CrossOrigin("*")`). Restrict it before deploying.

## Testing

```bash
cd email-writer
./mvnw test
```

The suite currently contains a Spring context-load test.

## Security

- Keep API keys out of version control. Use the git-ignored `config/application.properties` shown above or an environment-specific mechanism.
- If a key has ever been committed, revoke it in Google AI Studio and create a new one.

## Roadmap

- Browser extension that drafts replies inside the mail client (`email-writer-ext/` is a placeholder)
- Unit tests for prompt building and response parsing
- Tone presets and reply-length control
- Restrict CORS and add request validation and rate limiting
- Dockerfile and one-command local setup

## Author

Anushka Pandey: [GitHub](https://github.com/aanushkapandey) · [LinkedIn](https://linkedin.com/in/27anushka)m/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
