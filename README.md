# Echo 🤖
> A modern, responsive AI chat application built with React, Express.js, and the OpenAI API.

---

## 🚀 Project Vision

Echo is a modern full-stack AI chat application designed to provide a simple, intuitive, and responsive conversational experience through a clean web interface.

The project focuses on building a reliable end-to-end AI chat experience while establishing a modular and maintainable foundation for future expansion. The initial milestone, MVP 1, allows users to submit text prompts and receive AI-generated responses through a secure Express.js backend connected to the OpenAI API.

Echo is also designed as a portfolio-quality application that demonstrates professional software engineering practices, including clean architecture, separation of concerns, maintainable code, comprehensive documentation, and an industry-oriented development workflow.

## ✨ What Does Echo Do?

The first milestone, **MVP 1**, focuses on the core AI chat experience.

- 💬 **Text-based conversations** — Users can enter and submit text prompts through the chat interface.
- 🤖 **AI-generated responses** — Echo sends user prompts to the OpenAI API and displays the generated responses in the conversation.
- 🔄 **Conversation flow** — User messages and AI responses are displayed chronologically within the chat session.
- ⏳ **Request feedback** — The interface provides loading states while waiting for an AI response.
- ⚠️ **Error handling** — The application provides appropriate feedback when a chat request fails.
- 📱 **Responsive interface** — The chat experience is designed to remain usable across desktop, tablet, and mobile devices.

## 🛠️ Tech Stack

### Frontend

- **React** — Frontend application and user interface.
- **Vite** — Frontend development and build tooling.
- **Tailwind CSS** — Responsive and utility-first styling.

### Backend

- **Node.js** — Backend runtime environment.
- **Express.js** — Backend API and server layer.

### Database

- **PostgreSQL** — Relational database planned for persistent data storage.
- **Supabase** — PostgreSQL database platform for future persistence.
- **Prisma ORM** — Database access and schema management for future iterations.

### AI

- **OpenAI API** — AI model integration and response generation.

### Development Tools

- **Git** — Version control.
- **GitHub** — Repository hosting and collaboration.

## 💻 Usage

Echo is designed to be accessible directly through its deployed web application, allowing users to interact with the AI chat without installing the project locally.

### Using Echo

1. Open the Echo web application.
2. Enter a text prompt in the chat interface.
3. Submit the prompt.
4. Wait for the AI response.
5. Continue the conversation through the chat interface.

### Local Development

Developers who want to run Echo locally can follow the [Development Guide](./docs/development.md) for installation, environment configuration, and local execution instructions.

## 🏗️ Architecture

Echo follows a decoupled client-server architecture that separates the frontend application from the backend API and external AI service.

```text
┌─────────────────────┐
│   React Frontend    │
│   Vite + Tailwind   │
└──────────┬──────────┘
           │
           │ HTTP Request
           ▼
┌─────────────────────┐
│   Express Backend   │
│      Node.js        │
└──────────┬──────────┘
           │
           │ OpenAI API Request
           ▼
┌─────────────────────┐
│     OpenAI API      │
└─────────────────────┘
```

## 📂 Project Structure

```text
echo-ai/
│
├── frontend/                  # React + Vite frontend application
├── backend/                   # Express.js backend API
│
├── docs/                      # Project documentation
│   ├── software-requirements-specification.md
│   ├── architecture.md
│   ├── api-specification.md
│   ├── database-design.md
│   ├── roadmap.md
│   └── development.md         # Local development guide
│
├── README.md                  # Project overview
├── LICENSE                    # Project license
├── .gitignore                 # Git ignored files
├── .editorconfig              # Editor configuration
└── .env.example               # Environment variables template
```

## 📚 Documentation

The project documentation is organized into dedicated documents covering the requirements, architecture, technical specifications, development process, and roadmap.

- [Software Requirements Specification](./docs/software-requirements-specification.md)
- [Architecture](./docs/architecture.md)
- [API Specification](./docs/api-specification.md)
- [Database Design](./docs/database-design.md)
- [Development Guide](./docs/development.md)
- [Roadmap](./docs/roadmap.md)

## 🗺️ Roadmap

### MVP 1 — Core AI Chat

- [x] Define project vision and requirements
- [x] Establish project documentation structure
- [ ] Build responsive chat interface
- [ ] Implement frontend-backend communication
- [ ] Integrate OpenAI API through the Express backend
- [ ] Implement loading and error states
- [ ] Validate the complete end-to-end chat flow
- [ ] Prepare the application for deployment

### MVP 2 — Persistent Conversations

- [ ] Integrate PostgreSQL with Supabase
- [ ] Integrate Prisma ORM
- [ ] Implement persistent chat history
- [ ] Support multiple chat sessions
- [ ] Add user authentication
- [ ] Implement conversation management

### MVP 3 — Enhanced AI Experience

- [ ] Implement streaming AI responses
- [ ] Add Markdown rendering
- [ ] Improve conversation navigation
- [ ] Introduce additional AI interaction features

### Future

- [ ] Expand productivity-oriented features
- [ ] Improve scalability and performance
- [ ] Introduce additional AI capabilities

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Before submitting a contribution, please review the project documentation and development guidelines.

For local setup and development instructions, see the [Development Guide](./docs/development.md).

---

## 📄 License

This project is licensed under the MIT License.
