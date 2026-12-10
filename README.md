# BOOKVERSE

BOOKVERSE is a responsive, browser-based campus library experience that helps readers discover books based on interests, subjects, reading level, mood, goals, and career ambitions.

## Features

- Search for books, subjects, and authors
- Browse and filter the catalog by subject, interest, purpose, difficulty, availability, page count, and rating
- Receive personalized recommendations through the AI Matchmaker
- Discover reader personalities with Book DNA
- Follow structured reading journeys
- Match subjects and books to syllabuses
- Explore book-to-career pathways
- Find hidden gems and trending subjects
- Maintain a personal shelf with reading status and favorites
- Track reading progress, XP, streaks, challenges, and badges
- Compare books and reserve selected titles
- Join reading circles and share reviews or community posts
- Access demo authentication and account profiles
- Manage the catalog and view library metrics through the admin interface
- Switch between light and dark themes

## Project Structure

- `index.html` - Application markup and page sections
- `style.css` - Responsive layouts, themes, components, and animations
- `data.js` - Book catalog, moods, career mappings, and shared data
- `app.js` - Routing, UI rendering, recommendations, authentication, catalog management, and local application state

## Getting Started

BOOKVERSE has no build step or package dependencies. It can run directly in a modern browser.

### Open directly

Open `index.html` from the project folder.

### Run with a local server

Using Visual Studio Code:

1. Install an extension such as Live Server.
2. Open `index.html`.
3. Start Live Server.

Using Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Data and Persistence

The application stores state in the browser using `localStorage`. This includes:

- User and session data
- Personal profile and preferences
- Reading shelf and progress
- Favorites and reservations
- Reading circles and community posts
- Theme selection
- Admin catalog changes
- XP, streaks, and challenge progress

Data is stored locally in the current browser and is not synchronized with a server. Clearing browser storage removes the saved application state.

The original catalog is defined in `data.js`. Admin catalog edits are kept separately in browser storage.

## Browser Support

Use a current version of Chrome, Edge, Firefox, or Safari. JavaScript and browser `localStorage` must be enabled.
