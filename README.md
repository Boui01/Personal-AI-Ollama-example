# Personal AI Agent

**A Self-Hosted AI Assistant Powered by Ollama**

Personal AI Agent is a locally hosted AI assistant that allows users to interact with Large Language Models (LLMs) through a web-based interface.

The project integrates **Angular**, **ASP.NET Core**, and **Ollama** to create a flexible AI assistant that runs on local hardware, reducing dependency on external AI services and providing greater control over data and AI model execution.

## Preview

<!-- Replace these placeholders with your actual screenshots -->

### AI Chat Interface

![AI Chat Interface](docs/images/chat-interface.png)

### Application Interface

![Application Interface](docs/images/application-interface.png)

## Tech Stack

| Technology | Purpose |
|---|---|
| Angular 21 | Frontend |
| TypeScript | Frontend Development |
| Tailwind CSS | UI Styling |
| ASP.NET Core (.NET 10) | Backend REST API |
| C# | Backend Development |
| Ollama | Local LLM Runtime |
| Qwen3.5:9b | Local AI Model |

## Features

### AI Chat
- Interact with locally hosted AI models.
- Send messages through a web-based chat interface.
- Communicate with Ollama through the backend API.
- Designed for future model flexibility.

### Local AI Processing
- Run AI models directly on your own machine.
- No dependency on external commercial AI APIs for local inference.
- Keep AI model execution under your control.

### Backend API
- ASP.NET Core REST API architecture.
- Dedicated API endpoints for AI communication.
- HTTP client integration with Ollama.
- CORS configuration for frontend communication.

### Project File Access
- Backend file access endpoints for reading project files.
- Path validation to help prevent directory traversal.
- Designed to support future AI-assisted coding workflows.

## Architecture

The application follows a frontend-backend architecture:

```text
┌─────────────────────────────┐
│       Angular Frontend      │
│       Web Application       │
└──────────────┬──────────────┘
               │ HTTP REST API
               ▼
┌─────────────────────────────┐
│      ASP.NET Core API       │
│          .NET 10            │
└──────────────┬──────────────┘
               │ HTTP
               ▼
┌─────────────────────────────┐
│           Ollama            │
│       Local LLM Runtime     │
│                             │
│         qwen3.5:9b            │
└─────────────────────────────┘
```

## Project Structure

```text
AI-Ollama-Model/
│
├── Backend/
│   └── Personal_AI/
│       └── Personal_AI/
│           ├── Controllers/
│           ├── Services/
│           ├── Program.cs
│           └── Personal_AI.csproj
│
└── Frontend/
    └── Personal_AI_Frontend/
        ├── src/
        ├── public/
        └── package.json
```

## Getting Started

### Prerequisites

- Windows / Linux
- .NET 10 SDK
- Node.js and npm
- Angular CLI
- Ollama

### 1. Install Ollama

Download and install Ollama:

https://ollama.com/

Pull the AI model:

```bash
ollama pull qwen3.5:9b
```

Start Ollama:

```bash
ollama serve
```

### 2. Run Backend

Navigate to the backend project:

```bash
cd Backend/Personal_AI/Personal_AI
```

Run the application:

```bash
dotnet restore
dotnet run
```

### 3. Run Frontend

Navigate to the frontend project:

```bash
cd Frontend/Personal_AI_Frontend
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve
```

Open your browser:

```text
http://localhost:4200
```

## Security & Privacy

- AI inference runs locally through Ollama.
- Backend communicates with Ollama through a local endpoint.
- File access is subject to backend path validation.
- The Ollama service is intended to remain accessible only to the local backend.

**Note:** Local AI processing does not automatically guarantee complete application security. Production deployment requires additional authentication, authorization, and network security considerations.

## Roadmap

- [x] Angular web-based chat interface
- [x] ASP.NET Core backend API
- [x] Ollama integration
- [x] Local LLM communication
- [x] Basic project file reading endpoint
- [ ] Improved AI context management
- [ ] AI-assisted project code analysis
- [ ] File editing with explicit user approval
- [ ] Multi-model support
- [ ] Chat history management
- [ ] Improved agent tool execution

## License

This project is currently under development.
