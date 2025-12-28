# RCA Management System - Complete Learning Guide

A deep-dive educational document to help you understand every aspect of this project, from architecture to implementation details.

---

## Table of Contents

1. [How to Build This Project From Scratch](#1-how-to-build-this-project-from-scratch)
2. [File-by-File Deep Explanation](#2-file-by-file-deep-explanation)
3. [Function-Level Explanation](#3-function-level-explanation)
4. [Frontend to Backend to Database Flow](#4-frontend-to-backend-to-database-flow)
5. [API Endpoints Explanation](#5-api-endpoints-explanation)
6. [React Concepts Used](#6-react-concepts-used)
7. [Express and Backend Concepts](#7-express-and-backend-concepts)
8. [Database Design Understanding](#8-database-design-understanding)
9. [AI Integration Logic](#9-ai-integration-logic)
10. [Interview Questions and Answers](#10-interview-questions-and-answers)

---

# 1. How to Build This Project From Scratch

## The Big Picture First

Before writing any code, you need to understand what you are building. Let me break it down:

**The Problem:** Technical teams solve the same problems repeatedly because knowledge is not documented or searchable.

**The Solution:** A system that:
- Stores structured incident reports (RCAs)
- Makes them searchable
- Uses AI to suggest solutions for new problems

**The Architecture:**

```
┌─────────────┐     HTTP      ┌─────────────┐     Mongoose    ┌─────────────┐
│   React     │ ──────────►   │   Express   │ ──────────────► │   MongoDB   │
│  Frontend   │ ◄──────────   │   Backend   │ ◄────────────── │  Database   │
└─────────────┘    JSON       └──────┬──────┘                 └─────────────┘
                                     │
                                     │ API Call
                                     ▼
                              ┌─────────────┐
                              │  Claude AI  │
                              │    API      │
                              └─────────────┘
```

## Which File First? The Development Order

This is crucial to understand. Here is the order I recommend and why:

### Phase 1: Backend Foundation

**Why backend first?**

Because the frontend needs something to talk to. If you build the frontend first, you will be building against imaginary APIs. By building the backend first, you have real endpoints to test against.

**Step 1: package.json (Backend)**

```bash
mkdir backend
cd backend
npm init -y
npm install express mongoose cors dotenv
npm install nodemon --save-dev
```

Why these packages?
- `express` - Web framework for creating APIs
- `mongoose` - ODM (Object Document Mapper) for MongoDB
- `cors` - Allows frontend on different port to talk to backend
- `dotenv` - Loads environment variables from .env file
- `nodemon` - Auto-restarts server when code changes (dev only)

**Step 2: .env and .env.example**

Create these BEFORE server.js because server.js will need them.

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/rca-system
ANTHROPIC_API_KEY=your_key_here
```

Why separate .env.example?
- .env contains real secrets (never commit to git)
- .env.example shows what variables are needed (safe to commit)

**Step 3: server.js**

This is your application's entry point. Create it next because everything else connects to it.

```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const dotenv = require('dotenv');

// Load environment variables FIRST
dotenv.config();

const app = express();

// Middleware
app.use(cors());
app.use(express.json());

// Database connection
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB error:', err));

// Routes will be added here later

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

**Step 4: models/RCA.js**

Create models BEFORE routes and controllers because controllers need to know what data looks like.

```javascript
const mongoose = require('mongoose');

const rcaSchema = new mongoose.Schema({
  title: { type: String, required: true },
  category: { type: String, enum: ['Server', 'Database', 'Network', 'App', 'Security', 'Other'] },
  symptoms: { type: String, required: true },
  rootCause: { type: String, required: true },
  solution: { type: String, required: true },
  prevention: String,
  severity: { type: String, enum: ['Low', 'Medium', 'High', 'Critical'] },
  status: { type: String, enum: ['Open', 'In Progress', 'Resolved', 'Closed'], default: 'Open' },
  tags: [String]
}, { timestamps: true });

// Text index for search
rcaSchema.index({ title: 'text', symptoms: 'text', rootCause: 'text', solution: 'text' });

module.exports = mongoose.model('RCA', rcaSchema);
```

**Step 5: controllers/rcaController.js**

Controllers contain the logic. Create them BEFORE routes because routes will import them.

```javascript
const RCA = require('../models/RCA');

exports.createRCA = async (req, res) => {
  try {
    const rca = await RCA.create(req.body);
    res.status(201).json({ success: true, data: rca });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};

exports.getAllRCAs = async (req, res) => {
  try {
    const rcas = await RCA.find().sort({ createdAt: -1 });
    res.status(200).json({ success: true, data: rcas });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};

// ... more functions
```

**Step 6: routes/rcaRoutes.js**

Routes map URLs to controller functions. Create them after controllers.

```javascript
const express = require('express');
const router = express.Router();
const { createRCA, getAllRCAs } = require('../controllers/rcaController');

router.post('/', createRCA);
router.get('/', getAllRCAs);

module.exports = router;
```

**Step 7: Update server.js to use routes**

```javascript
const rcaRoutes = require('./routes/rcaRoutes');
app.use('/api/rca', rcaRoutes);
```

**Why this order?**

```
.env           → server.js needs config
    ↓
server.js      → Entry point, sets up Express
    ↓
models/        → Define data structure
    ↓
controllers/   → Use models, contain logic
    ↓
routes/        → Use controllers, define URLs
    ↓
Update server.js → Connect routes to app
```

Each file depends on the one before it. This is called **dependency order**.

### Phase 2: Frontend Foundation

**Step 1: Create React app with Vite**

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install axios react-router-dom react-hot-toast lucide-react
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**Step 2: Configure Tailwind (tailwind.config.js)**

```javascript
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: { extend: {} },
  plugins: [],
}
```

**Step 3: src/index.css**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**Step 4: src/services/api.js**

Create the API layer BEFORE components because components will use it.

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:5000/api'
});

export const rcaService = {
  getAll: () => api.get('/rca'),
  create: (data) => api.post('/rca', data),
  getById: (id) => api.get(`/rca/${id}`),
  // ... more methods
};
```

**Step 5: src/App.jsx**

Set up routing structure.

```javascript
import { Routes, Route } from 'react-router-dom';
import Dashboard from './pages/Dashboard';
import CreateRCA from './pages/CreateRCA';

function App() {
  return (
    <Routes>
      <Route path="/" element={<Dashboard />} />
      <Route path="/create" element={<CreateRCA />} />
    </Routes>
  );
}
```

**Step 6: Create pages one by one**

Start with the simplest page (Dashboard), then move to more complex ones.

### Phase 3: AI Integration

Add AI features LAST because:
1. The core functionality should work without AI
2. AI is an enhancement, not a requirement
3. If AI fails, the app should still function

---

# 2. File-by-File Deep Explanation

## Backend Files

### server.js - The Application Entry Point

**Why it exists:** Every Node.js application needs a starting point. This file initializes Express, connects to the database, and starts listening for requests.

**What it does:**

```javascript
const express = require('express');
```
- Imports the Express library
- Express is a framework that makes building web servers easier
- Without Express, you would need to use Node's raw `http` module (much more code)

```javascript
const dotenv = require('dotenv');
dotenv.config();
```
- Loads variables from .env file into `process.env`
- Must be called BEFORE you use any environment variables
- If you put this after mongoose.connect(), the connection string would be undefined

```javascript
const app = express();
```
- Creates an Express application instance
- This `app` object is where you configure everything
- Think of it as the "brain" of your server

```javascript
app.use(cors());
```
- Enables Cross-Origin Resource Sharing
- Without this, browsers block requests from localhost:3000 to localhost:5000
- This is a security feature of browsers called "Same-Origin Policy"

```javascript
app.use(express.json());
```
- Middleware that parses JSON request bodies
- Without this, `req.body` would be undefined
- When frontend sends `{ "title": "Error" }`, this middleware converts it to a JavaScript object

```javascript
mongoose.connect(process.env.MONGODB_URI)
```
- Establishes connection to MongoDB
- Returns a Promise (that is why we can use .then/.catch)
- Connection is maintained throughout the application lifetime

```javascript
app.use('/api/rca', rcaRoutes);
```
- Mounts the RCA routes at /api/rca
- Any request starting with /api/rca goes to rcaRoutes
- This is called "route mounting" or "route prefixing"

```javascript
app.listen(PORT, () => {...});
```
- Starts the HTTP server
- Server listens on the specified port for incoming requests
- The callback runs once the server is ready

### routes/rcaRoutes.js - URL Mapping

**Why it exists:** Separates URL definitions from business logic. Makes code organized and maintainable.

**What it does:**

```javascript
const router = express.Router();
```
- Creates a mini-application capable of handling routes
- Think of it as a "sub-app" that handles a specific set of URLs

```javascript
router.post('/', createRCA);
```
- POST requests to /api/rca (remember, we mounted at /api/rca)
- Calls the createRCA controller function
- POST is used for creating new resources

```javascript
router.get('/', getAllRCAs);
router.get('/:id', getRCAById);
```
- GET requests for reading data
- `:id` is a route parameter - it captures whatever is in that URL position
- /api/rca/abc123 → req.params.id = "abc123"

```javascript
module.exports = router;
```
- Exports the router so server.js can import it
- CommonJS syntax (Node.js default)

### controllers/rcaController.js - Business Logic

**Why it exists:** Contains the actual logic for each operation. Keeps routes file clean.

**Pattern:** Each controller function follows this pattern:

```javascript
exports.functionName = async (req, res) => {
  try {
    // 1. Get data from request
    // 2. Do something with it (database operation)
    // 3. Send success response
  } catch (error) {
    // 4. Send error response
  }
};
```

**Let me explain createRCA in detail:**

```javascript
exports.createRCA = async (req, res) => {
```
- `exports.createRCA` - Makes function available to other files
- `async` - Allows using `await` inside (for database operations)
- `req` - Request object (contains data from client)
- `res` - Response object (used to send data back)

```javascript
const { title, category, symptoms, rootCause, solution, prevention, severity, tags } = req.body;
```
- Destructuring assignment - extracts fields from request body
- This is the data the frontend sent
- Could also write: `const title = req.body.title;` (longer)

```javascript
const rca = await RCA.create(req.body);
```
- `RCA` is the Mongoose model
- `.create()` is a Mongoose method that:
  1. Validates the data against the schema
  2. Creates a new document
  3. Saves it to MongoDB
  4. Returns the saved document
- `await` pauses execution until the database operation completes

```javascript
res.status(201).json({ success: true, data: rca });
```
- `status(201)` - HTTP status code for "Created"
- `.json()` - Sends JSON response
- We wrap in `{ success, data }` for consistent response format

```javascript
} catch (error) {
  res.status(500).json({ success: false, message: error.message });
}
```
- If anything fails, catch block runs
- `status(500)` - Internal Server Error
- We send the error message for debugging

### models/RCA.js - Data Structure

**Why it exists:** Defines what an RCA document looks like in MongoDB. Provides validation and structure.

```javascript
const mongoose = require('mongoose');
```
- Mongoose is an ODM (Object Document Mapper)
- It provides a structured way to work with MongoDB
- Without Mongoose, you would use the raw MongoDB driver (less convenient)

```javascript
const rcaSchema = new mongoose.Schema({
```
- Schema defines the structure of documents
- Like a blueprint for your data

```javascript
title: { 
  type: String, 
  required: [true, 'Title is required'],
  maxlength: [200, 'Title cannot exceed 200 characters']
}
```
- `type: String` - This field must be a string
- `required: true` - Cannot save without this field
- `required: [true, 'message']` - Custom error message
- `maxlength` - Validation constraint

```javascript
category: { 
  type: String, 
  enum: ['Server', 'Database', 'Network', 'App', 'Security', 'Other']
}
```
- `enum` - Value must be one of these options
- If you try to save category: 'Unknown', Mongoose throws an error

```javascript
tags: [String]
```
- Array of strings
- Square brackets indicate an array type

```javascript
}, { timestamps: true });
```
- Second argument to Schema is options
- `timestamps: true` automatically adds:
  - `createdAt` - When document was created
  - `updatedAt` - When document was last modified

```javascript
rcaSchema.index({ title: 'text', symptoms: 'text', rootCause: 'text', solution: 'text' });
```
- Creates a text index on multiple fields
- Enables full-text search with `$text` operator
- MongoDB will search across all these fields efficiently

```javascript
module.exports = mongoose.model('RCA', rcaSchema);
```
- Creates and exports the model
- First argument 'RCA' becomes collection name (lowercase, pluralized: 'rcas')
- The model is what you use to interact with the database

### controllers/solverController.js - AI Logic

**Why it exists:** Handles the Problem Solver feature - searching for solutions and calling AI.

**The key function - chatDiagnose:**

```javascript
exports.chatDiagnose = async (req, res) => {
  const { messages } = req.body;
```
- Receives array of chat messages from frontend
- Each message has `role` ('user' or 'assistant') and `content`

```javascript
const userMessages = messages.filter(m => m.role === 'user');
const lastUserMessage = userMessages[userMessages.length - 1]?.content || '';
```
- Filters to get only user messages
- Gets the most recent one for context
- `?.` is optional chaining - prevents error if array is empty

```javascript
let relevantRCAs = [];
try {
  relevantRCAs = await RCA.find(
    { $text: { $search: lastUserMessage } },
    { score: { $meta: 'textScore' } }
  )
  .sort({ score: { $meta: 'textScore' } })
  .limit(3);
}
```
- Uses MongoDB text search to find relevant RCAs
- `$text: { $search: ... }` - Full-text search operator
- `$meta: 'textScore'` - Gets relevance score
- Sorts by relevance, limits to top 3

```javascript
if (!anthropic) {
  return res.status(200).json({
    success: true,
    data: {
      response: "Fallback message...",
      source: 'fallback'
    }
  });
}
```
- Graceful degradation - works without AI
- If no API key configured, returns helpful default response

```javascript
const systemPrompt = `You are an expert IT support assistant...
${rcaContext}`;
```
- System prompt tells AI how to behave
- We inject the relevant RCAs as context
- This is called "prompt engineering"

```javascript
const response = await anthropic.messages.create({
  model: 'claude-sonnet-4-20250514',
  max_tokens: 1024,
  system: systemPrompt,
  messages: apiMessages
});
```
- Calls the Anthropic API
- `model` - Which AI model to use
- `max_tokens` - Maximum response length
- `system` - The system prompt
- `messages` - Conversation history

## Frontend Files

### src/main.jsx - React Entry Point

**Why it exists:** Bootstraps the React application and mounts it to the DOM.

```javascript
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'
import './index.css'
```
- Imports React and ReactDOM for rendering
- BrowserRouter enables client-side routing
- App is our main component
- index.css contains Tailwind styles

```javascript
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>,
)
```
- `createRoot` - React 18's way to create a root
- `document.getElementById('root')` - The DOM element in index.html
- `StrictMode` - Helps find problems during development
- `BrowserRouter` - Wraps app to enable routing

### src/App.jsx - Route Configuration

**Why it exists:** Defines which component shows for which URL.

```javascript
import { Routes, Route } from 'react-router-dom';
```
- `Routes` - Container for Route definitions
- `Route` - Maps a path to a component

```javascript
<Routes>
  <Route path="/" element={<Dashboard />} />
  <Route path="/create" element={<CreateRCA />} />
  <Route path="/rcas" element={<RCAList />} />
  <Route path="/rca/:id" element={<RCADetails />} />
  <Route path="/rca/:id/edit" element={<EditRCA />} />
  <Route path="/solve" element={<ProblemSolver />} />
</Routes>
```
- Each Route has a `path` and `element`
- `:id` is a URL parameter - matches any value
- When URL changes, React Router renders the matching component

### src/services/api.js - API Communication Layer

**Why it exists:** Centralizes all API calls. Components do not need to know API details.

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://localhost:5000/api'
});
```
- Axios is an HTTP client library
- `create()` makes a configured instance
- All requests will use this base URL

```javascript
export const rcaService = {
  getAll: async (params = {}) => {
    const response = await api.get('/rca', { params });
    return response.data;
  },
```
- Service object groups related functions
- `getAll` fetches all RCAs
- `params` object becomes query string: `/rca?category=Server&severity=High`
- Returns `response.data` (the actual JSON, not the whole response)

```javascript
  create: async (data) => {
    const response = await api.post('/rca', data);
    return response.data;
  },
```
- POST request with data in body
- Axios automatically converts to JSON

**Why use a service layer?**

Instead of this in every component:
```javascript
const response = await axios.get('http://localhost:5000/api/rca');
```

We write:
```javascript
const data = await rcaService.getAll();
```

Benefits:
1. If API URL changes, update one file
2. Components are cleaner
3. Easier to add authentication headers later
4. Can add error handling in one place

### src/pages/Dashboard.jsx - Main Page Component

**Why it exists:** Shows overview statistics and recent RCAs.

```javascript
const [stats, setStats] = useState(null);
const [recentRCAs, setRecentRCAs] = useState([]);
const [loading, setLoading] = useState(true);
```
- Three pieces of state
- `stats` - Statistics data (starts null, loads later)
- `recentRCAs` - Array of recent RCAs
- `loading` - Boolean for showing loading state

```javascript
useEffect(() => {
  const fetchData = async () => {
    try {
      setLoading(true);
      const [statsRes, rcasRes] = await Promise.all([
        rcaService.getStats(),
        rcaService.getAll({ limit: 5 })
      ]);
      setStats(statsRes.data);
      setRecentRCAs(rcasRes.data);
    } catch (err) {
      toast.error('Failed to load dashboard');
    } finally {
      setLoading(false);
    }
  };
  
  fetchData();
}, []);
```
- `useEffect` runs after component mounts
- Empty dependency array `[]` means "run once on mount"
- `Promise.all` runs multiple requests in parallel (faster)
- `finally` always runs, even if there is an error

```javascript
if (loading) {
  return <div>Loading...</div>;
}
```
- Conditional rendering based on state
- Shows loading indicator while data is fetching

### src/pages/CreateRCA.jsx - Form Component

**Why it exists:** Provides form for creating new RCAs with validation and AI assistance.

```javascript
const [formData, setFormData] = useState({
  title: '',
  category: 'Server',
  symptoms: '',
  rootCause: '',
  solution: '',
  prevention: '',
  severity: 'Medium',
  tags: ''
});
```
- Form state as single object
- All fields initialized with defaults

```javascript
const handleChange = (e) => {
  const { name, value } = e.target;
  setFormData(prev => ({
    ...prev,
    [name]: value
  }));
};
```
- Generic change handler for all inputs
- `e.target.name` - Which field changed
- `e.target.value` - New value
- Spread operator copies previous state
- `[name]` - Computed property name

```javascript
const handleSubmit = async (e) => {
  e.preventDefault();
  
  try {
    setSubmitting(true);
    await rcaService.create({
      ...formData,
      tags: formData.tags.split(',').map(t => t.trim()).filter(Boolean)
    });
    toast.success('RCA created successfully!');
    navigate('/rcas');
  } catch (err) {
    toast.error('Failed to create RCA');
  } finally {
    setSubmitting(false);
  }
};
```
- `e.preventDefault()` - Stops form from refreshing page
- Processes tags: "server, database" → ["server", "database"]
- `navigate('/rcas')` - Redirects to list page on success

### src/pages/ProblemSolver.jsx - Chat Interface

**Why it exists:** Provides AI-powered chat for troubleshooting.

```javascript
const [messages, setMessages] = useState([]);
const [chatInput, setChatInput] = useState('');
const chatEndRef = useRef(null);
```
- `messages` - Array of chat messages
- `chatInput` - Current input field value
- `useRef` - Reference to scroll to bottom of chat

```javascript
useEffect(() => {
  if (chatEndRef.current) {
    chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
  }
}, [messages]);
```
- Runs whenever `messages` changes
- Scrolls chat to bottom so latest message is visible

```javascript
const handleSendChat = async (e) => {
  e?.preventDefault();
  const messageText = chatInput.trim();
  if (!messageText) return;

  const newMessage = { role: 'user', content: messageText };
  const updatedMessages = [...messages, newMessage];
  setMessages(updatedMessages);
  setChatInput('');
```
- Adds user message to state immediately (optimistic UI)
- Clears input field
- Does not wait for API response to show user's message

```javascript
  try {
    setLoading(true);
    const response = await solverService.chat(messagesToSend);
    
    setMessages([
      ...updatedMessages,
      { 
        role: 'assistant', 
        content: response.data.response, 
        relevantRCAs: response.data.relevantRCAs 
      }
    ]);
  } catch (err) {
    // Error handling
  }
```
- Sends messages to backend
- Adds AI response to messages array
- Includes any relevant RCAs the backend found

---

# 3. Function-Level Explanation

## Key Backend Functions

### createRCA (Controller)

**Purpose:** Creates a new RCA document in the database.

**When called:** When user submits the Create RCA form.

**Arguments:**
- `req.body` contains: title, category, symptoms, rootCause, solution, prevention, severity, tags

**Returns:** JSON with the created RCA document.

**What happens if it fails:**
- Mongoose validation error → 500 with validation message
- Database connection error → 500 with connection error
- Missing required field → 500 with "X is required"

**Code flow:**
```
1. Extract data from req.body
2. Call RCA.create() with the data
3. Mongoose validates against schema
4. If valid, saves to MongoDB
5. MongoDB returns the saved document with _id
6. Send 201 response with document
```

### searchRCAs (Controller)

**Purpose:** Searches RCAs using full-text search.

**When called:** When user types in search box on Knowledge Base page.

**Arguments:**
- `req.query.q` - Search query string
- `req.query.category` - Optional category filter

**Returns:** Array of matching RCAs sorted by relevance.

**The MongoDB query explained:**

```javascript
const results = await RCA.find(
  { $text: { $search: query } },  // Full-text search
  { score: { $meta: 'textScore' } }  // Include relevance score
)
.sort({ score: { $meta: 'textScore' } })  // Sort by relevance
.limit(20);  // Max 20 results
```

### chatDiagnose (Solver Controller)

**Purpose:** Handles chat conversation with AI for troubleshooting.

**When called:** When user sends a message in chat mode.

**Arguments:**
- `req.body.messages` - Array of conversation messages

**Returns:** AI response and any relevant RCAs found.

**Flow:**
```
1. Extract last user message
2. Search MongoDB for relevant past RCAs
3. If AI not configured, return fallback response
4. Build system prompt with RCA context
5. Format messages for API (ensure user message first)
6. Call Claude API
7. Return AI response + relevant RCAs
```

## Key Frontend Functions

### useEffect for data fetching

**Purpose:** Load data when component mounts.

**Pattern:**

```javascript
useEffect(() => {
  const fetchData = async () => {
    try {
      setLoading(true);
      const response = await apiCall();
      setData(response.data);
    } catch (error) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  };
  
  fetchData();
}, []);  // Empty array = run once on mount
```

**Why define async function inside?**
- useEffect callback cannot be async directly
- So we define an async function inside and call it

### handleChange for forms

**Purpose:** Update form state when any input changes.

```javascript
const handleChange = (e) => {
  const { name, value } = e.target;
  setFormData(prev => ({
    ...prev,
    [name]: value
  }));
};
```

**How it works:**
1. Event fires when input changes
2. `e.target` is the input element
3. `name` is the input's name attribute
4. `value` is the new value
5. Spread previous state, update only the changed field

**Why `prev => ({...prev, [name]: value})`?**
- Functional update ensures we have latest state
- Spread operator preserves other fields
- Computed property `[name]` allows dynamic key

### handleSubmit for forms

**Purpose:** Process form submission.

```javascript
const handleSubmit = async (e) => {
  e.preventDefault();  // Stop page refresh
  
  // Validate
  if (!formData.title) {
    toast.error('Title is required');
    return;
  }
  
  try {
    setSubmitting(true);
    await rcaService.create(formData);
    toast.success('Created!');
    navigate('/list');
  } catch (err) {
    toast.error(err.response?.data?.message || 'Error');
  } finally {
    setSubmitting(false);
  }
};
```

---

# 4. Frontend to Backend to Database Flow

## Complete Example: Creating an RCA

Let me trace exactly what happens when you click "Save RCA":

### Step 1: User Clicks Button

```jsx
<button onClick={handleSubmit}>Save RCA</button>
```

Event listener triggers `handleSubmit` function.

### Step 2: handleSubmit Runs

```javascript
const handleSubmit = async (e) => {
  e.preventDefault();
  setSubmitting(true);
  
  const response = await rcaService.create(formData);
```

- Prevents default form behavior
- Sets loading state
- Calls the API service

### Step 3: API Service Makes Request

```javascript
// In api.js
create: async (data) => {
  const response = await api.post('/rca', data);
  return response.data;
}
```

Axios sends HTTP POST request:

```
POST http://localhost:5000/api/rca
Content-Type: application/json

{
  "title": "Database Connection Timeout",
  "category": "Database",
  "symptoms": "Users seeing timeout errors...",
  ...
}
```

### Step 4: Express Receives Request

```javascript
// In server.js
app.use('/api/rca', rcaRoutes);
```

Express sees `/api/rca` and routes to rcaRoutes.

### Step 5: Router Matches Route

```javascript
// In rcaRoutes.js
router.post('/', createRCA);
```

POST to `/api/rca` (which is `/` relative to the mount point) calls createRCA.

### Step 6: Controller Processes Request

```javascript
// In rcaController.js
exports.createRCA = async (req, res) => {
  const rca = await RCA.create(req.body);
  res.status(201).json({ success: true, data: rca });
};
```

- `req.body` contains the JSON we sent
- Calls Mongoose to create document

### Step 7: Mongoose Validates and Saves

```javascript
RCA.create(req.body)
```

Mongoose:
1. Checks required fields are present
2. Validates enum values
3. Applies defaults
4. Generates _id
5. Converts to BSON (MongoDB's format)
6. Sends INSERT operation to MongoDB

### Step 8: MongoDB Stores Document

MongoDB:
1. Receives the insert command
2. Writes to the 'rcas' collection
3. Updates indexes
4. Returns the inserted document

### Step 9: Response Travels Back

```javascript
res.status(201).json({ success: true, data: rca });
```

Express sends HTTP response:

```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Database Connection Timeout",
    "category": "Database",
    "createdAt": "2024-01-15T10:30:00.000Z",
    ...
  }
}
```

### Step 10: Axios Receives Response

```javascript
const response = await api.post('/rca', data);
return response.data;
```

Axios:
1. Receives HTTP response
2. Parses JSON body
3. Resolves the Promise with response object
4. `response.data` is our JSON

### Step 11: Component Handles Success

```javascript
await rcaService.create(formData);
toast.success('RCA created successfully!');
navigate('/rcas');
```

- Toast shows success message
- navigate() changes URL to /rcas
- React Router renders RCAList component

### Step 12: List Refreshes

The RCAList component mounts and fetches data:

```javascript
useEffect(() => {
  const fetchRCAs = async () => {
    const response = await rcaService.getAll();
    setRCAs(response.data);
  };
  fetchRCAs();
}, []);
```

New RCA appears in the list!

### Visual Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                           FRONTEND                                   │
├─────────────────────────────────────────────────────────────────────┤
│  Button Click                                                        │
│      ↓                                                               │
│  handleSubmit()                                                      │
│      ↓                                                               │
│  rcaService.create(formData)                                         │
│      ↓                                                               │
│  axios.post('/rca', data)                                            │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
                          HTTP POST Request
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                           BACKEND                                    │
├─────────────────────────────────────────────────────────────────────┤
│  Express receives request                                            │
│      ↓                                                               │
│  Matches route: POST /api/rca                                        │
│      ↓                                                               │
│  rcaController.createRCA(req, res)                                   │
│      ↓                                                               │
│  RCA.create(req.body)                                                │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
                          Mongoose Operation
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                           DATABASE                                   │
├─────────────────────────────────────────────────────────────────────┤
│  MongoDB validates document                                          │
│      ↓                                                               │
│  Inserts into 'rcas' collection                                      │
│      ↓                                                               │
│  Returns saved document                                              │
└─────────────────────────────────────────────────────────────────────┘
                                    ↓
                          Response travels back
                                    ↓
┌─────────────────────────────────────────────────────────────────────┐
│                           FRONTEND                                   │
├─────────────────────────────────────────────────────────────────────┤
│  axios receives response                                             │
│      ↓                                                               │
│  Promise resolves                                                    │
│      ↓                                                               │
│  toast.success() shows message                                       │
│      ↓                                                               │
│  navigate('/rcas') changes route                                     │
│      ↓                                                               │
│  RCAList component mounts and fetches updated list                   │
└─────────────────────────────────────────────────────────────────────┘
```

---

# 5. API Endpoints Explanation

## RCA Endpoints

### POST /api/rca

**Purpose:** Create a new RCA

**Request:**
```json
{
  "title": "Database Connection Timeout",
  "category": "Database",
  "symptoms": "Users seeing timeout errors",
  "rootCause": "Connection pool exhausted",
  "solution": "Increased pool size",
  "prevention": "Added monitoring",
  "severity": "High",
  "tags": ["database", "timeout"]
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Database Connection Timeout",
    "category": "Database",
    "status": "Open",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z",
    ...
  }
}
```

### GET /api/rca

**Purpose:** Get all RCAs with optional filtering and pagination

**Query Parameters:**
- `category` - Filter by category (Server, Database, etc.)
- `severity` - Filter by severity (Low, Medium, High, Critical)
- `status` - Filter by status (Open, Resolved, etc.)
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 10)
- `sortBy` - Field to sort by (default: createdAt)
- `order` - Sort order: asc or desc (default: desc)

**Example:** `/api/rca?category=Database&severity=High&page=1&limit=10`

**Response (200 OK):**
```json
{
  "success": true,
  "count": 25,
  "page": 1,
  "pages": 3,
  "data": [
    { "_id": "...", "title": "...", ... },
    { "_id": "...", "title": "...", ... }
  ]
}
```

### GET /api/rca/:id

**Purpose:** Get a single RCA by ID

**Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Database Connection Timeout",
    ...
  }
}
```

**Response (404 Not Found):**
```json
{
  "success": false,
  "message": "RCA not found"
}
```

### PUT /api/rca/:id

**Purpose:** Update an existing RCA

**Request:** Same as POST (only include fields to update)

**Response (200 OK):** Updated RCA document

### DELETE /api/rca/:id

**Purpose:** Delete an RCA

**Response (200 OK):**
```json
{
  "success": true,
  "message": "RCA deleted successfully"
}
```

### GET /api/rca/search

**Purpose:** Full-text search across RCAs

**Query Parameters:**
- `q` - Search query (required)
- `category` - Optional category filter

**Example:** `/api/rca/search?q=database+timeout&category=Server`

**Response:** Array of matching RCAs with relevance scores

### GET /api/rca/stats

**Purpose:** Get aggregated statistics for dashboard

**Response:**
```json
{
  "success": true,
  "data": {
    "total": 150,
    "byCategory": [
      { "_id": "Database", "count": 45 },
      { "_id": "Server", "count": 38 },
      ...
    ],
    "bySeverity": [
      { "_id": "High", "count": 32 },
      { "_id": "Medium", "count": 58 },
      ...
    ],
    "byStatus": [
      { "_id": "Resolved", "count": 95 },
      { "_id": "Open", "count": 35 },
      ...
    ]
  }
}
```

## Solver Endpoints

### POST /api/solver/search

**Purpose:** Search for solutions based on problem description

**Request:**
```json
{
  "problem": "Database is running slow",
  "category": "Database",
  "additionalDetails": "Started after deployment"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "matchedRCAs": [...],
    "totalMatches": 3,
    "aiAnalysis": "Based on your description...",
    "confidence": "high"
  }
}
```

### POST /api/solver/chat

**Purpose:** Chat-based diagnosis with AI

**Request:**
```json
{
  "messages": [
    { "role": "user", "content": "My API is returning 503 errors" },
    { "role": "assistant", "content": "Let me help..." },
    { "role": "user", "content": "It started after deployment" }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "response": "Based on the timing and symptoms...",
    "relevantRCAs": [...],
    "source": "ai"
  }
}
```

### POST /api/solver/feedback

**Purpose:** Submit feedback and optionally create new RCA

**Request:**
```json
{
  "helpful": false,
  "problemDescription": "Redis cache failing",
  "actualSolution": "Fixed Sentinel quorum",
  "createNewRCA": true
}
```

**Response:** Confirmation and optionally new RCA document

---

# 6. React Concepts Used

## Hooks

### useState - Managing Component State

```javascript
const [value, setValue] = useState(initialValue);
```

**What it does:**
- Creates a piece of state that survives re-renders
- Returns array: [currentValue, setterFunction]
- When setter is called, component re-renders

**Examples in this project:**

```javascript
// Simple value
const [loading, setLoading] = useState(false);

// Array
const [rcas, setRCAs] = useState([]);

// Object
const [formData, setFormData] = useState({
  title: '',
  category: 'Server'
});
```

**Updating state:**

```javascript
// Simple value
setLoading(true);

// Array - add item
setRCAs([...rcas, newRCA]);

// Array - remove item
setRCAs(rcas.filter(r => r._id !== id));

// Object - update field
setFormData({ ...formData, title: 'New Title' });

// Object - functional update (safer)
setFormData(prev => ({ ...prev, title: 'New Title' }));
```

### useEffect - Side Effects

```javascript
useEffect(() => {
  // Effect code
  return () => {
    // Cleanup code (optional)
  };
}, [dependencies]);
```

**Common patterns:**

```javascript
// Run once on mount (like componentDidMount)
useEffect(() => {
  fetchData();
}, []);

// Run when dependency changes
useEffect(() => {
  fetchRCA(id);
}, [id]);

// Run on every render (no dependency array)
useEffect(() => {
  console.log('Component rendered');
});

// Cleanup (like componentWillUnmount)
useEffect(() => {
  const timer = setInterval(() => {}, 1000);
  return () => clearInterval(timer);
}, []);
```

### useRef - Mutable Reference

```javascript
const ref = useRef(initialValue);
```

**What it does:**
- Creates a mutable object that persists across renders
- Changing `.current` does NOT cause re-render
- Often used for DOM references

**In this project:**

```javascript
const chatEndRef = useRef(null);

// In JSX
<div ref={chatEndRef} />

// Scroll to element
chatEndRef.current.scrollIntoView({ behavior: 'smooth' });
```

### useNavigate - Programmatic Navigation

```javascript
const navigate = useNavigate();

// Navigate to path
navigate('/rcas');

// Navigate with state
navigate('/rca/123', { state: { from: 'dashboard' } });

// Go back
navigate(-1);
```

### useParams - URL Parameters

```javascript
// Route: /rca/:id
const { id } = useParams();
// If URL is /rca/abc123, id = "abc123"
```

## Component Structure

### Functional Components

```javascript
const MyComponent = ({ prop1, prop2 }) => {
  // Hooks
  const [state, setState] = useState();
  
  // Event handlers
  const handleClick = () => {};
  
  // Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
};

export default MyComponent;
```

### Props vs State

**Props:**
- Passed from parent component
- Read-only (cannot modify)
- Changes cause re-render

**State:**
- Owned by the component
- Can be modified with setter
- Changes cause re-render

```javascript
// Parent
<ChildComponent title="Hello" onSave={handleSave} />

// Child
const ChildComponent = ({ title, onSave }) => {
  const [localValue, setLocalValue] = useState('');
  
  return (
    <div>
      <h1>{title}</h1>  {/* prop */}
      <input 
        value={localValue}  {/* state */}
        onChange={(e) => setLocalValue(e.target.value)}
      />
      <button onClick={() => onSave(localValue)}>Save</button>
    </div>
  );
};
```

## Conditional Rendering

```javascript
// If/else with ternary
{isLoading ? <Spinner /> : <Content />}

// Show only if true
{isError && <ErrorMessage />}

// Multiple conditions
{status === 'loading' && <Spinner />}
{status === 'error' && <Error />}
{status === 'success' && <Content />}

// Early return
if (loading) return <Spinner />;
if (error) return <Error />;
return <Content />;
```

## List Rendering

```javascript
{rcas.map((rca) => (
  <RCACard 
    key={rca._id}  // Required unique key
    rca={rca}
    onDelete={handleDelete}
  />
))}
```

**Why `key` is required:**
- React uses keys to track which items changed
- Without keys, React may re-render incorrectly
- Use unique, stable identifiers (like _id)

---

# 7. Express and Backend Concepts

## Express Application Lifecycle

```
1. Create Express app
       ↓
2. Configure middleware
       ↓
3. Define routes
       ↓
4. Start listening
       ↓
5. Handle incoming requests
```

## Middleware

Middleware are functions that run between receiving a request and sending a response.

```javascript
app.use((req, res, next) => {
  // Do something with req
  console.log(`${req.method} ${req.path}`);
  next();  // Call next middleware
});
```

**Built-in middleware:**

```javascript
// Parse JSON bodies
app.use(express.json());

// Parse URL-encoded bodies
app.use(express.urlencoded({ extended: true }));

// Serve static files
app.use(express.static('public'));
```

**Third-party middleware:**

```javascript
// Enable CORS
app.use(cors());

// Security headers
app.use(helmet());

// Request logging
app.use(morgan('dev'));
```

**Order matters!**

```javascript
// Wrong - route before JSON parser
app.post('/api/data', handler);  // req.body is undefined!
app.use(express.json());

// Correct
app.use(express.json());
app.post('/api/data', handler);  // req.body works
```

## Error Handling

**Try-catch in controllers:**

```javascript
exports.getRCA = async (req, res) => {
  try {
    const rca = await RCA.findById(req.params.id);
    if (!rca) {
      return res.status(404).json({ message: 'Not found' });
    }
    res.json({ data: rca });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
};
```

**Global error handler:**

```javascript
// Must have 4 parameters!
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ message: 'Something went wrong' });
});
```

## Environment Variables

```javascript
// .env file
PORT=5000
MONGODB_URI=mongodb://localhost:27017/rca
API_KEY=secret123

// Access in code
const port = process.env.PORT;
const mongoUri = process.env.MONGODB_URI;
```

**Why use environment variables?**
1. Keep secrets out of code
2. Different values for dev/prod
3. Easy to change without code changes

## MVC Pattern

**Model:** Data structure and database logic
```
models/RCA.js → Mongoose schema and methods
```

**View:** What the user sees (in our case, React handles this)
```
Frontend React components
```

**Controller:** Business logic, connects model and view
```
controllers/rcaController.js → Handles requests, uses models
```

**Flow:**

```
Request → Route → Controller → Model → Database
                      ↓
Response ← Controller ← Model ← Database
```

## REST API Principles

**REST** = Representational State Transfer

**Key principles:**

1. **Use HTTP methods correctly:**
   - GET - Read (no side effects)
   - POST - Create
   - PUT - Update (replace entire resource)
   - PATCH - Partial update
   - DELETE - Remove

2. **Use nouns, not verbs:**
   - Good: GET /api/rcas
   - Bad: GET /api/getRCAs

3. **Use plural nouns:**
   - Good: /api/rcas
   - Okay: /api/rca (we use this)

4. **Use HTTP status codes:**
   - 200 OK
   - 201 Created
   - 400 Bad Request
   - 404 Not Found
   - 500 Internal Server Error

5. **Stateless:**
   - Each request contains all needed information
   - Server does not store client state

---

# 8. Database Design Understanding

## The RCA Schema

```javascript
const rcaSchema = new mongoose.Schema({
  title: {
    type: String,
    required: [true, 'Title is required'],
    maxlength: [200, 'Title too long']
  },
  category: {
    type: String,
    enum: ['Server', 'Database', 'Network', 'App', 'Security', 'Other'],
    default: 'Other'
  },
  symptoms: {
    type: String,
    required: true
  },
  rootCause: {
    type: String,
    required: true
  },
  solution: {
    type: String,
    required: true
  },
  prevention: String,
  severity: {
    type: String,
    enum: ['Low', 'Medium', 'High', 'Critical'],
    default: 'Medium'
  },
  status: {
    type: String,
    enum: ['Open', 'In Progress', 'Resolved', 'Closed'],
    default: 'Open'
  },
  tags: [String],
  createdBy: String
}, { timestamps: true });
```

## Why Each Field?

| Field | Type | Why It Exists |
|-------|------|---------------|
| title | String | Quick identification of issue |
| category | Enum | Filter and organize by system type |
| symptoms | String | What was observed (for matching) |
| rootCause | String | Actual cause (learning) |
| solution | String | How to fix it (reuse) |
| prevention | String | Stop recurrence (improvement) |
| severity | Enum | Prioritize and filter |
| status | Enum | Track resolution state |
| tags | Array | Flexible categorization |
| timestamps | Auto | Track creation/modification |

## Why Mongoose?

**Without Mongoose (raw MongoDB driver):**

```javascript
const { MongoClient } = require('mongodb');
const client = new MongoClient(uri);
await client.connect();
const db = client.db('rca-system');
const collection = db.collection('rcas');

// No validation!
await collection.insertOne({ 
  title: 123,  // Wrong type, but accepted
  category: 'Invalid'  // Invalid enum, but accepted
});
```

**With Mongoose:**

```javascript
const RCA = require('./models/RCA');

// Validates automatically
await RCA.create({
  title: 123,  // Error: Cast to String failed
  category: 'Invalid'  // Error: not a valid enum value
});
```

**Mongoose benefits:**
1. Schema validation
2. Type casting
3. Middleware hooks
4. Query building
5. Population (joins)

## Text Indexing

```javascript
rcaSchema.index({ 
  title: 'text', 
  symptoms: 'text', 
  rootCause: 'text', 
  solution: 'text' 
});
```

**What this does:**
- MongoDB creates a text index across these fields
- Enables full-text search with `$text` operator
- Much faster than regex search

**Using the text index:**

```javascript
// Search across all indexed fields
const results = await RCA.find(
  { $text: { $search: 'database timeout connection' } },
  { score: { $meta: 'textScore' } }
).sort({ score: { $meta: 'textScore' } });
```

## Aggregation for Statistics

```javascript
const stats = await RCA.aggregate([
  {
    $facet: {
      total: [{ $count: 'count' }],
      byCategory: [
        { $group: { _id: '$category', count: { $sum: 1 } } }
      ],
      bySeverity: [
        { $group: { _id: '$severity', count: { $sum: 1 } } }
      ]
    }
  }
]);
```

**What is aggregation?**
- Pipeline of data transformations
- Like SQL GROUP BY, but more powerful

**$facet:**
- Runs multiple pipelines in parallel
- Returns all results in one query (efficient!)

**$group:**
- Groups documents by a field
- `$sum: 1` counts documents in each group

---

# 9. AI Integration Logic

## Why AI is Called from Backend

**Security concern:**

If we called AI from frontend:
```javascript
// Frontend code (visible to everyone!)
const response = await fetch('https://api.anthropic.com/v1/messages', {
  headers: {
    'Authorization': 'Bearer sk-ant-...'  // API key exposed!
  }
});
```

Anyone could:
1. Open browser DevTools
2. See your API key
3. Use it for their own purposes
4. You pay the bill!

**Correct approach:**

```javascript
// Frontend - no secrets
const response = await fetch('/api/solver/chat', {
  body: JSON.stringify({ messages })
});

// Backend - secrets are safe
const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY  // Not exposed
});
```

## How Prompts are Built

**System prompt** tells AI how to behave:

```javascript
const systemPrompt = `You are an expert IT support assistant.

Your approach:
1. Ask clarifying questions
2. Look for patterns in past incidents
3. Provide specific guidance
4. Suggest creating an RCA if new issue

${rcaContext}`;  // Inject relevant RCAs
```

**Context injection:**

```javascript
const rcaContext = relevantRCAs.length > 0 
  ? `\n\nRelevant past incidents:\n${relevantRCAs.map(r => 
      `- ${r.title}: Root cause was "${r.rootCause}"`
    ).join('\n')}`
  : '';
```

This gives AI knowledge of your specific incidents.

## How AI Uses Stored RCAs

**Step 1:** User asks a question

```
"My database is running slow"
```

**Step 2:** Search MongoDB for relevant RCAs

```javascript
const relevantRCAs = await RCA.find(
  { $text: { $search: "database slow" } }
).limit(3);
```

**Step 3:** Include in AI context

```
System prompt:
"You are an IT support assistant...

Relevant past incidents:
- Database Connection Timeout: Root cause was "Connection pool exhausted"
- Slow Query Performance: Root cause was "Missing index on users table"
"
```

**Step 4:** AI responds with knowledge of past incidents

```
"Based on similar issues in your history, slow database performance 
often comes from connection pool exhaustion or missing indexes. 
Can you check your connection count and query execution plans?"
```

## Security Concerns

1. **API Key Protection**
   - Store in environment variable
   - Never commit to git
   - Never send to frontend

2. **Rate Limiting** (for production)
   - Limit requests per user
   - Prevent abuse

3. **Input Validation**
   - Sanitize user input
   - Limit message length

4. **Error Handling**
   - Do not expose internal errors to users
   - Log errors for debugging

---

# 10. Interview Questions and Answers

## General Project Questions

**Q: What does your project do?**

A: "It's a Root Cause Analysis management system that helps technical teams document and learn from incidents. Instead of solving the same problems repeatedly, teams can store structured RCA reports and search them later. The AI-powered problem solver suggests solutions based on past incidents."

**Q: Why did you build this?**

A: "I noticed that technical teams often solve the same problems repeatedly because knowledge is not captured or searchable. This system creates a feedback loop - document incidents, learn from them, and use that knowledge to solve future problems faster."

**Q: What tech stack did you use and why?**

A: "I used the MERN stack - MongoDB, Express, React, and Node.js. MongoDB works well for the flexible document structure of RCAs. Express is lightweight for the REST API. React provides a responsive UI with hooks for state management. Node.js allows JavaScript throughout, which simplifies development."

## Technical Questions

**Q: How does data flow from frontend to database?**

A: "When a user submits an RCA form, React calls an API service function which uses Axios to send a POST request. Express receives it, routes to the appropriate controller, which uses Mongoose to validate and save to MongoDB. The response travels back through the same chain, and React updates the UI."

**Q: How does the search feature work?**

A: "I created a text index in MongoDB on the title, symptoms, rootCause, and solution fields. When users search, the backend uses MongoDB's $text operator which searches across all indexed fields and returns results sorted by relevance score."

**Q: Why do you call the AI API from backend, not frontend?**

A: "Security. API keys must never be exposed to the frontend because anyone could see them in browser DevTools. By keeping the AI call on the backend, the API key stays in environment variables and is never sent to the browser."

**Q: How do you handle errors?**

A: "Every controller function wraps its logic in try-catch. Errors return appropriate HTTP status codes - 400 for bad input, 404 for not found, 500 for server errors. The frontend shows user-friendly toast notifications. In development, we include error details; in production, we show generic messages."

**Q: How does the AI use past RCAs?**

A: "When a user asks a question in the problem solver, the backend first searches MongoDB for relevant past RCAs using text search. Those RCAs are included in the system prompt sent to the AI. This gives the AI context about our specific incident history, so it can suggest solutions based on what worked before."

## Design Decision Questions

**Q: Why did you use Mongoose instead of the raw MongoDB driver?**

A: "Mongoose provides schema validation, which is important for data integrity. It also offers a cleaner API for queries, automatic type casting, and middleware hooks. Without it, invalid data could enter the database."

**Q: Why separate routes, controllers, and models?**

A: "This follows the MVC pattern and separation of concerns. Routes only handle URL mapping, controllers contain business logic, models define data structure. This makes the code easier to test, maintain, and extend."

**Q: Why use a service layer in the frontend?**

A: "Centralizing API calls in a service layer means components do not need to know API details. If the API changes, I update one file. It also makes it easier to add features like authentication headers or error handling later."

## What-If Questions

**Q: How would you add authentication?**

A: "I would add JWT-based authentication. Users would register and login through new endpoints. Login returns a token that the frontend stores. The frontend sends this token in request headers. Backend middleware validates the token before allowing access to protected routes."

**Q: How would you scale this for high traffic?**

A: "Several approaches: Add Redis caching for frequently accessed data like dashboard stats. Use MongoDB read replicas for read scaling. Deploy multiple backend instances behind a load balancer. Consider pagination for large result sets."

**Q: How would you add real-time updates?**

A: "I would integrate Socket.io. When an RCA is created or updated, the server emits an event. Connected clients receive the update and refresh their data without needing to manually refresh the page."

## Debugging Questions

**Q: How would you debug a slow API endpoint?**

A: "First, add logging to measure where time is spent. Check if it is the database query - use MongoDB's explain() to analyze. Look for missing indexes. Check if I am fetching more data than needed. Consider adding caching for repeated queries."

**Q: What if the AI integration fails?**

A: "The system handles this gracefully. If the AI API is not configured or returns an error, the backend falls back to database search only. Users still get relevant past RCAs, just without AI analysis. This ensures the core functionality always works."

---

## Final Advice for Interviews

1. **Know your code** - Be able to explain any part of the project.

2. **Explain the why** - Do not just say what you did, explain why you made that choice.

3. **Acknowledge limitations** - It is okay to say "In a production system, I would also add..."

4. **Draw diagrams** - If explaining a flow, offer to draw it.

5. **Be honest** - If you do not know something, say "I am not sure, but I would research..."

6. **Connect to real-world** - "This pattern is similar to how [well-known system] works..."

---

This guide should prepare you to understand and explain every aspect of your RCA Management System. Review it, practice explaining the concepts aloud, and you will be ready for any technical discussion about this project.
