
# LesNoise

**A collaborative review platform for creative projects.**

LesNoise brings visual feedback and project reviews into a shared workspace, allowing users to communicate directly within a review session instead of relying on scattered messages and emails.

This repository contains the React frontend of the application.

[Explore LesNoise](https://lesnoise.com)

## What users can do

- Create an account and access a personal dashboard
- Access project review sessions
- Leave contextual comments directly on visual content
- View feedback from other participants in real time
- Resolve and reopen comments
- Manage authentication and password recovery

## Under the Hood

LesNoise is built as a decoupled full-stack application, with a React frontend communicating with a Ruby on Rails API.

```text
React Frontend
      │
      ├── REST API / JWT Authentication
      │          │
      │      Rails API
      │          │
      │      PostgreSQL
      │
      └── WebSocket Connection
                 │
             Action Cable
                 │
               Redis
```

The frontend and backend are maintained in separate repositories, allowing independent development and deployment.

## Real-Time Collaboration

One of the main technical challenges was keeping review sessions synchronized between connected users.

Action Cable provides WebSocket communication between the Rails backend and the React application.

Each review session has a dedicated broadcast stream, allowing comment updates to reach participants within the corresponding session.

This enables collaborative feedback without requiring users to manually refresh the page.

## Visual Feedback System

Rather than displaying feedback exclusively in a traditional discussion thread, LesNoise associates comments with positions on visual content.

The interface connects visual markers with their corresponding comments, creating a more contextual review experience.

Comments can be resolved or reopened as the review progresses.

## Authentication & Navigation

The application uses JWT-based authentication in combination with the Rails API.

Client-side routing separates public authentication pages from dashboard and review interfaces.

Main application routes include:

| Route | Purpose |
| --- | --- |
| `/login` | User authentication |
| `/dashboard` | Personal workspace |
| `/reviews/:id` | Individual review session |

## Technologies

| Technology | Role |
| --- | --- |
| React | Component-based user interface |
| JavaScript | Application and interaction logic |
| React Router | Client-side navigation |
| Vite | Development and build tooling |
| CSS | Custom interface styling |
| REST API | Frontend-backend communication |
| JWT | Authentication |
| Action Cable | Real-time communication |
| Vercel | Frontend deployment |

## Development

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
```

The frontend requires access to the corresponding Rails API and Action Cable endpoint for authentication, data persistence and real-time functionality.

API and WebSocket endpoints are configured through environment variables.

## Project Preview

### Dashboard

<img width="1460" height="671" alt="Capture d&#39;écran 2026-12-12 002251" src="https://github.com/user-attachments/assets/f71c97a2-14e0-4b36-8085-00fbab894d44" />

### Interactive Review Session

<img width="1771" height="910" alt="image" src="https://github.com/user-attachments/assets/ec18ae45-262f-45bf-bd7c-3464c55d4f02" />


## About the Project

LesNoise is an independently developed full-stack SaaS project exploring real-time collaboration, API-driven architecture and interactive user interfaces.

Designed and developed by **Emilia Grama**.

[Developer portfolio](https://emiliagrama.com)
