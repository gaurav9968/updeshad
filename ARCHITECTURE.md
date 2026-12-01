# Architecture

A high-level overview of Updeshad. Source code, AI prompts, API details and infrastructure details are private.

## Components

| Component | Role |
|---|---|
| Mobile app | Provides charts, chat, voice calls, reading, listening and Android widgets |
| Website | Provides public pages, free tools and the signed-in experience |
| API | Connects the app, website, Alexa skill and admin panel to shared data and services |
| Astrology engine | Calculates charts, life periods, planet movements, compatibility and daily scores |
| AI layer | Adds chart details to questions and manages the AI providers |
| Alexa skill | Answers questions and gives dates and reminders by voice |
| Admin panel | Manages users, plans, payments, support, campaigns and content |
| Storage | Uses MySQL for application data |

## How a question is answered

```mermaid
sequenceDiagram
  participant U as User
  participant A as App or website
  participant S as Updeshad API
  participant E as Astrology engine
  participant P as AI provider
  U->>A: Asks a question
  A->>S: Sends the question
  S->>S: Checks the account and plan
  S->>E: Gets the chart and current timing
  E-->>S: Returns the results
  S->>P: Sends the question with chart details
  alt Provider is unavailable
    S->>P: Tries a backup provider
  end
  P-->>S: Returns the answer
  S-->>A: Sends the answer
  A-->>U: Shows the answer
```

## Calculations and AI

| Task | Method |
|---|---|
| Planet positions and birth chart | Calculated by code |
| Life periods and compatibility score | Calculated by code |
| Daily scores | Calculated from fixed rules |
| Chat answers | Written by AI using chart details |

The birth chart stays the same, so its main data is saved and reused. Information that changes with the date is calculated separately.

## How one-time payments are applied

```mermaid
flowchart LR
  P[Razorpay payment] --> C[Checkout confirmation]
  P --> W[Razorpay webhook]
  C --> K{Already<br/>recorded?}
  W --> K
  K -->|No| G[Record and apply<br/>the purchase]
  K -->|Yes| N[Do not apply<br/>it again]
```

Checkout usually confirms a payment quickly. The webhook can still confirm it if the customer closes the page. MySQL allows only one record for each payment, even if both confirmations arrive together.

## Design decisions

**Calculations are separate from AI.** Chart results don't depend on which AI provider writes the answer. The written answer can still vary or contain mistakes.

**The main products share one API.** The app, website and Alexa skill use the same backend for accounts and plans.

**AI providers can be changed.** The server can move between providers without an app update.

**Palm photos stay in the browser.** The palm reading preview uses on-device hand detection, custom line detection and fixed rules. It doesn't upload the photo.

**Content covers different faiths.** The library includes books from several faiths, and people can choose a path for more relevant remedies.

---

© 2026 Gaurav Bansal / Slackroid. All rights reserved. See [LICENSE](LICENSE).
