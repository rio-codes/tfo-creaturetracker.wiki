## 1. Project Overview

TFO.CreatureTracker is a full-stack web application designed to enhance the gameplay experience for users of [The Final Outpost](https://finaloutpost.net). Built with Next.js and deployed on Vercel, it provides a comprehensive suite of tools for managing creature collections, planning breeding strategies, and tracking research objectives.

This chapter provides a high-level introduction to the application's purpose, core features, architecture, and the technology stack that powers it.

### Core Features

TFO.CreatureTracker offers a range of functionalities tailored to the needs of creature breeders and researchers in The Final Outpost. The primary features include:

*   **Creature Collection Management:** Users can import their creatures directly from the TFO API into a personal, filterable, and sortable collection.
*   **Breeding Pair Creation:** The application allows users to create and manage breeding pairs to organize their breeding projects.
*   **Outcome Prediction:** For any given pair, the tool can predict potential breeding outcomes, calculating probabilities for specific gene combinations.
*   **Research Goal Tracking:** Users can set detailed research goals for both **phenotypes** (the observable traits) and **genotypes** (the specific genetic makeup). The application provides trackers to monitor progress towards these goals.
*   **Breeding History:** A logging system allows users to record breeding events and track the progeny of their pairs, helping to visualize lineage and measure the success of breeding strategies.

### Architecture Diagram

The application is built on a modern, monolithic architecture centered around Next.js. The following diagram illustrates the high-level components and their interactions.

```mermaid
graph TD
    subgraph User Interaction
        User[<br/><b>User</b><br/>Interacts via web browser]
    end

    subgraph "TFO.CreatureTracker (Vercel)"
        Frontend[<b>Next.js Frontend</b><br/>React Server & Client Components<br/>Tailwind CSS, shadcn/ui]
        Backend[<b>Next.js Backend</b><br/>API Route Handlers]
    end

    subgraph "Data & Authentication"
        Auth[<br/><b>NextAuth.js</b><br/>Authentication]
        ORM[<br/><b>Drizzle ORM</b><br/>Type-Safe Queries]
        Database[(<b>PostgreSQL DB</b><br/>Neon)]
    end

    subgraph "External Services"
        Observability[<br/><b>HyperDX</b><br/>Monitoring & Logging]
        Realtime[<br/><b>Supabase</b><br/>Realtime Presence]
        Email[<br/><b>Resend</b><br/>Transactional Emails]
        Storage[<br/><b>Vercel Blob</b><br/>Image Storage]
    end

    User --> Frontend
    Frontend <--> Backend

    Backend --> Auth
    Backend --> ORM
    ORM --> Database

    Backend --> Realtime
    Backend --> Email
    Backend --> Storage
    Backend --> Observability
```

A user interacts with the **Next.js Frontend**, which is built using React Server Components, client components, and styled with Tailwind CSS and shadcn/ui. The frontend sends requests to the **Next.js Backend**, implemented as API Route Handlers.

The backend is responsible for all business logic, including:
*   Handling user authentication via [NextAuth.js](chapter_440.md).
*   Interacting with the **PostgreSQL** database through the type-safe [Drizzle ORM](chapter_430.md).
*   Integrating with various third-party services for specialized tasks:
    *   **Supabase** for realtime features like tracking online users.
    *   **Resend** for sending transactional emails (e.g., password resets).
    *   **Vercel Blob** for storing user-uploaded images.
    *   [HyperDX](chapter_510.md) for application observability and monitoring.

### Technology Stack

The project leverages a modern TypeScript-based stack to ensure type safety, developer productivity, and a high-quality user experience.

*   **Framework:** [Next.js](chapter_710.md) (with App Router)
*   **Language:** TypeScript
*   **Database:** PostgreSQL
*   **ORM:** [Drizzle](chapter_430.md)
*   **Authentication:** [NextAuth.js](chapter_440.md)
*   **UI Library:** React
*   **Styling:** Tailwind CSS
*   **Component Library:** shadcn/ui (built on Radix UI)
*   **Deployment:** Vercel