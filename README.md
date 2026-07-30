<p align="center">
  <img src="assets/benny-banner.svg" alt="Benny AI Employee Benefits Assistant banner" width="100%">
</p>

<h1 align="center">Benny AI Employee Benefits Assistant</h1>

<p align="center">
  An authenticated conversational assistant that connects employee benefits information with secure business workflows.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Portfolio-Case%20Study-2563EB?style=flat-square" alt="Portfolio case study">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/OpenAI-AI%20Integration-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/MongoDB-Data-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Firebase-Authentication-FFCA28?style=flat-square&logo=firebase&logoColor=111827" alt="Firebase">
</p>

> [!IMPORTANT]
> This repository is a **portfolio case study**, not the production codebase. Proprietary source code, internal benefits documents, system prompts, credentials, employee data, and private business rules are intentionally excluded.

## Overview

Benny is an internal AI-assisted benefits coordinator designed to help authenticated employees navigate common benefits questions and related workflows through a conversational interface.

The application combines streaming AI responses, secure authentication, conversation history, structured quick actions, persistent threads, and administrative usage metrics in one employee-facing experience.

| Area | What the application supports |
|---|---|
| **Conversational support** | Natural-language employee questions with streaming AI responses |
| **Secure access** | Firebase-backed authentication and protected API routes |
| **Persistent conversations** | Saved threads, chat history, and reusable conversation context |
| **Employee workflows** | Quick actions for time-off requests, incident reporting, benefits information, HR support, and directory access |
| **Administration** | Aggregate user, thread, message, and recent-activity metrics |
| **Reliability** | Input validation, sanitization, rate limiting, structured logging, and error handling |

## Application Preview

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Secure Login</strong><br><br>
      <img src="screenshots/login.png" alt="Benny login screen">
      <br><sub>Authenticated employee access with persistent-session support.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Account Registration</strong><br><br>
      <img src="screenshots/signup.png" alt="Benny signup screen">
      <br><sub>Account creation workflow with email and password validation.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>AI Assistant and Quick Actions</strong><br><br>
      <img src="screenshots/assistant-quick-actions.png" alt="Benny assistant with quick actions">
      <br><sub>Conversational support paired with common employee workflow shortcuts.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>Conversation History</strong><br><br>
      <img src="screenshots/conversation-history.png" alt="Benny conversation history">
      <br><sub>Persistent threads and chat-history navigation for returning users.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <strong>Administrative Analytics</strong><br><br>
  <img src="screenshots/admin-analytics.png" alt="Benny administrative analytics" width="92%">
  <br><sub>Aggregate usage metrics and thread-management tools with identifying data anonymized.</sub>
</p>

## Core Capabilities

### Conversational AI

- OpenAI-powered employee support
- Streaming responses for a more responsive chat experience
- Conversation context and persistent thread history
- Clear reminders to verify important benefits information
- Structured quick actions alongside open-ended chat

### Authentication and security

- Firebase authentication and token verification
- Protected backend routes
- Server-side input validation and sanitization
- Rate limiting and centralized error handling
- Separation of credentials and environment configuration

### Data and administration

- MongoDB and Mongoose models for users, threads, and chat logs
- Thread creation, retrieval, update, and deletion workflows
- Structured message logging
- Administrative metrics for users, threads, messages, and recent activity
- Usage visibility without exposing private data in this public case study

## System Architecture

```mermaid
flowchart LR
    U[Authenticated Employee] --> UI[Web Chat Interface]
    UI --> AUTH[Firebase Authentication]
    UI --> API[Node.js / Express API]
    API --> VERIFY[Token Verification and Security Middleware]
    VERIFY --> THREADS[Thread and Conversation Services]
    VERIFY --> ACTIONS[Structured Quick Actions]
    THREADS --> AI[OpenAI Integration]
    THREADS --> DB[(MongoDB)]
    ACTIONS --> WORKFLOWS[Employee Workflow Links and Forms]
    DB --> ADMIN[Administrative Metrics]
```

### Request flow

1. An employee authenticates through Firebase.
2. The client sends the verified token with protected API requests.
3. Express middleware validates the user and request payload.
4. Conversation services load or create the relevant thread.
5. The OpenAI integration generates a streamed response.
6. Messages and thread metadata are stored in MongoDB.
7. Aggregate usage data is surfaced through the administrative dashboard.

## Technology Stack

| Layer | Technologies |
|---|---|
| **Backend** | Node.js, Express |
| **AI integration** | OpenAI API, streaming responses, prompt orchestration |
| **Database** | MongoDB, Mongoose |
| **Authentication** | Firebase Authentication, Firebase Admin |
| **Frontend** | HTML, CSS, JavaScript, responsive chat UI |
| **API design** | REST endpoints, thread CRUD, streaming endpoints |
| **Security** | Validation, sanitization, rate limiting, protected routes |
| **Deployment** | Render |

## My Contributions

I worked across backend architecture, conversational AI integration, authentication, persistence, frontend behavior, deployment, and production debugging.

- Built Node.js and Express backend services for the assistant
- Integrated OpenAI-powered conversational responses and streaming delivery
- Implemented Firebase Admin authentication and protected API access
- Designed MongoDB and Mongoose models for users, threads, chat logs, and metrics
- Developed thread-management and chat-history APIs
- Connected structured business information and employee quick actions to the assistant experience
- Added validation, sanitization, rate limiting, logging, and error handling
- Created administrative metrics for users, threads, messages, and recent activity
- Diagnosed deployment, authentication, database, routing, and API-integration issues
- Improved user experience through responsive chat behavior, typing states, and workflow shortcuts

## Engineering Challenges Addressed

- Maintaining secure access across authenticated frontend and backend requests
- Streaming assistant responses while preserving reliable conversation state
- Persisting threads and chat history without exposing sensitive employee information
- Combining open-ended AI chat with deterministic business workflows
- Separating internal benefits content and credentials from public-facing documentation
- Improving deployment reliability across Firebase, MongoDB, OpenAI, and Render integrations

## Repository Contents

```text
.
├── assets/
│   └── benny-banner.svg
├── screenshots/
│   ├── admin-analytics.png
│   ├── assistant-quick-actions.png
│   ├── conversation-history.png
│   ├── login.png
│   ├── signup.png
│   └── README.md
└── README.md
```

## Confidentiality and Source Availability

This project was completed in a professional company environment. The production source code, internal benefits documents, employee information, credentials, system prompts, private links, and proprietary business rules are not distributed through this repository.

The material presented here is limited to sanitized screenshots, high-level architecture, technical context, and a description of my engineering contributions.

## Contact

- **Portfolio:** [jorgen-fosgate.jorgengilfosgate.workers.dev](https://jorgen-fosgate.jorgengilfosgate.workers.dev)
- **GitHub:** [github.com/Zackirito14](https://github.com/Zackirito14)
- **LinkedIn:** [Jorgen Gil F. Fosgate](https://www.linkedin.com/in/jorgen-gil-fosgate-000a391b4/)

<p align="center">
  Built and documented by <strong>Jorgen Gil F. Fosgate</strong>
</p>
