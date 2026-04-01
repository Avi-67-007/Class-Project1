🌞 Daily Motivation Dashboard
A React-based web app that delivers daily motivational quotes with a personal like system — built to sharpen core React skills like state management, API integration, and localStorage persistence.

📌 Project Overview
The Daily Motivation Dashboard fetches random quotes from a public API and lets users interact with them — liking their favorites, tracking a running count, and browsing their full liked collection. It's designed to simulate a real-world micro-app while covering essential React fundamentals in a focused, beginner-friendly scope.

🎯 What This App Does

Fetches a fresh random quote from https://api.quotable.io/random on load and on demand
Displays the quote text and author name cleanly
Lets users like or unlike a quote with a toggle ❤️
Shows a live count of total liked quotes
Lists all previously liked quotes in a dedicated section
Saves liked quotes to localStorage so they persist across browser sessions
Disables the "New Quote" button while a fetch is in progress, showing a loading indicator


🧠 Concepts Practiced
ConceptWhere It's UseduseStateQuote, author, loading state, liked quotes arrayuseEffectFetching quote on mount, syncing to localStorageArray state updatesAdding/removing quotes from liked listConditional renderingLoading text, liked state toggleRe-fetching data"New Quote" button triggers a fresh API calllocalStoragePersisting liked quotes between sessions

🗂️ State Structure
jsconst [quote, setQuote] = useState("")
const [author, setAuthor] = useState("")
const [loading, setLoading] = useState(false)
const [likedQuotes, setLikedQuotes] = useState([])

🔌 API Used
Quotable API — https://api.quotable.io/random
Returns a random quote object with content (the quote text) and author fields. No API key required.

✨ Bonus Features

Liked Quotes List — scrollable section showing all quotes the user has liked
localStorage Persistence — likes survive page refresh via useLocalStorage pattern


🚀 Getting Started
bashnpm create vite@latest motivation-dashboard -- --template react
cd motivation-dashboard
npm install
npm run dev
No extra packages required — this project intentionally uses only React built-ins to keep the focus on core concepts.

📚 Learning Outcomes
By completing this project you'll be comfortable with toggling items in an array state, disabling UI during async operations, re-triggering useEffect with a dependency, and syncing React state with localStorage.
