# Technical Manual: React Router Navigation

## Overview
This project is a React application that uses React Router (`react-router-dom`) to enable navigation between multiple pages. The main components involved are:
- `App.jsx`: The root component that sets up routing and displays the navigation menu.
- `Navbar.jsx`: The navigation bar with links to each page.
- `Home.jsx`, `About.jsx`, `Contact.jsx`: Individual page components.

## How Navigation Works
1. **React Router Setup**
   - The app uses `<BrowserRouter>` (aliased as `Router`) to enable client-side routing.
   - `<Routes>` and `<Route>` components define the available routes and their corresponding page components.

2. **Navbar Component**
   - Located in `src/components/Navbar.jsx`.
   - Uses `<Link>` from `react-router-dom` to create navigation links to `/`, `/about`, and `/contact`.
   - Clicking a link updates the URL and renders the corresponding page without a full page reload.

3. **Page Components**
   - Each page (Home, About, Contact) is a simple React component in `src/pages/`.
   - The content changes based on the current route.

## File Structure
```
src/
  App.jsx           # Main app, sets up Router and routes
  components/
    Navbar.jsx      # Navigation bar with links
  pages/
    Home.jsx        # Home page
    About.jsx       # About page
    Contact.jsx     # Contact page
```

## How to Add a New Page
1. Create a new file in `src/pages/`, e.g., `Profile.jsx`.
2. Add a new `<Route path="/profile" element={<Profile />} />` in `App.jsx` inside `<Routes>`.
3. Add a new `<Link to="/profile">Profile</Link>` in `Navbar.jsx`.

## How It Works
- When a user clicks a link in the Navbar, React Router updates the URL and renders the corresponding page component.
- No full page reload occurs; navigation is fast and seamless.

## Dependencies
- `react-router-dom`: Handles routing and navigation.

## Example
```jsx
// In Navbar.jsx
<Link to="/about">About</Link>

// In App.jsx
<Route path="/about" element={<About />} />
```

## Notes
- All navigation is handled client-side.
- The app can be extended with more pages and nested routes as needed.
