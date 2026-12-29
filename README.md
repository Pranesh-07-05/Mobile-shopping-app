# Mobile Shopping App (`MobileCart`)

## Project Overview
A lightweight, responsive static frontend landing page and sign-in UI prototype for **MobileCart**, showcasing Samsung smartphones with smooth CSS animations and a clean gradient aesthetic.

> **Scope Note:** This repository is a **frontend UI prototype only**. Backend authentication, product catalog pages, shopping cart state, and payment processing are not implemented yet.

## Problem Statement
Provides an approachable, animated entry experience and sign-in form layout for a mobile-first smartphone storefront prototype before connecting a full backend or e-commerce framework.

## Key Features
- Animated hero landing page (`index.html`) with floating smartphone preview image and fade-in transitions.
- Responsive layout across desktop and mobile screen sizes.
- Working **Get Started** navigation from `index.html` to `login.html`.
- Clean sign-in UI (`login.html`) with client-side email/password validation and a **Back to Home** link.
- Zero build step or external npm dependencies required.

## Technology Stack
- **Markup & Styling:** HTML5, CSS3 (inline styles, CSS animations, responsive media queries)
- **Interactivity:** Vanilla JavaScript
- **External Media:** Unsplash smartphone image URL

## Project Architecture
```text
index.html (Landing Page)
   │  "Get Started" button → login.html
   ▼
login.html (Static Sign-In Prototype)
   │  Client-side validation notice + "Back to Home" → index.html
   ▼
index.html
```

## Folder Structure
```text
Mobile-shopping-app/
├── .gitignore
├── index.html      # Landing page
├── login.html      # Sign-in UI prototype (client-side validation only)
└── README.md
```

## Installation Instructions
No dependencies or build tools are required. Simply clone the repository:
```bash
git clone https://github.com/Pranesh-07-05/Mobile-shopping-app.git
cd Mobile-shopping-app
```

## Environment Variable Setup
No environment variables or API keys are required.

## How to Run the Application
- **Option 1:** Open `index.html` directly in any modern web browser.
- **Option 2 (recommended local server):**
  ```bash
  python -m http.server 8000
  ```
  Then open `http://localhost:8000`.

*(Note: The hero image loads from Unsplash, so an internet connection is needed for the image to display.)*

## Screenshots
*No screenshots are currently committed to this repository.*

## API Documentation
Not applicable — this is a static frontend prototype with no backend API.

## Future Improvements
- Add a local smartphone product image fallback under `assets/` for offline viewing.
- Implement a product listing page, filtering, search, and shopping cart using `localStorage` or a backend API.
- Connect `login.html` to a real authentication backend with hashed passwords and session management.
- Separate CSS and JavaScript into dedicated files as the app grows.
