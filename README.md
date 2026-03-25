# Public API Playground

This is a complete frontend beginner-friendly playground featuring beautiful Glassmorphism design, Tabs navigation, and **6 dynamic API integrations** using purely HTML, CSS, and Vanilla JavaScript.

## Files
- `index.html`: Contains all the semantic HTML layout elements for the 6 API cards and the Tab container. 
- `style.css`: Offers modern responsive grid layouts, custom variables for Light/Dark mode, floating gradients, load spinners, hover animations, and a polished Premium look.
- `script.js`: Provides clear logic fetching from 6 different APIs using `fetch` with `async/await`. Handles UI states (loading, success, error) and toasts seamlessly.
- `ReactApp.jsx`: An included optional React version that perfectly replicates the Vanilla JS components' styles and functionality. Drop it into a `create-vite` or `create-react-app` setup to test it!

## Features 
1. **Dog Finder:** Fetches random dogs, parses the breed dynamically using string splitting from the URL and supports copying image link.
2. **Joke Generator:** Simple setup and punchline generator API.
3. **Random User Profile:** Fetches and unpacks random user metadata like profile pictures, name, age, gender, email, and location.
4. **Meme Generator:** Connects to Imgflip API to grab a random popular meme format.
5. **Pokémon Info:** Queries the PokéAPI to display a random Generation 1 Pokémon sprite, height, weight, Types, and Abilities.
6. **Cat Facts:** Fetches random short facts about cats!
7. **Tabs Navigation:** Instantly sort and filter your cards.
8. **Theme Toggle:** Supports Dark and Light themes.
9. **Toast Notifier:** Beautiful notification popup shown on copy actions.

## Getting Started
Simply double click on `index.html` to open it in your web browser. No compilation or dependencies required!
Alternatively, you can run a local server:
```bash
python3 -m http.server 3000
```
Then navigate to `http://localhost:3000`.
