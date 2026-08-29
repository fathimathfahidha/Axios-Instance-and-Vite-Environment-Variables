# Axios Instance & Vite Environment Variables Setup

## ✅ What's Configured

### 1. **Environment Variables** (`.env.development`)
```env
VITE_API_URL=http://localhost:3001
```
- Only variables prefixed with `VITE_` are exposed to browser code
- Accessed via `import.meta.env.VITE_API_URL`
- **Must restart the dev server after changes** for Vite to pick them up

### 2. **Axios Client Instance** (`client/src/services/apiClient.js`)
```javascript
const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,  // http://localhost:3001
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
  },
});
```
- Single centralized instance for all API calls
- Automatically adds `/api` prefix to all requests
- Example: `apiClient.get("/threads")` → `http://localhost:3001/api/threads`

### 3. **Service Layer** (`client/src/services/threads.service.js`)
```javascript
export const getThreads = async () => {
  const response = await apiClient.get("/api/threads");
  return response.data;  // Axios auto-extracts .data
};

export const createThread = async (data) => {
  const response = await apiClient.post("/api/threads", data);
  return response.data;
};
```
- Encapsulates all API logic
- Used by React components via `import { getThreads, createThread }`
- Easier to test and maintain

### 4. **React Component** (`client/src/App.jsx`)
```javascript
const data = await getThreads();  // Calls service → apiClient → API
```
- Separates business logic (API calls) from UI logic

## 🚀 How It Works

1. **Development flow:**
   - Dev server reads `.env.development` → sets `VITE_API_URL`
   - React app loads → imports `apiClient`
   - `apiClient` uses `import.meta.env.VITE_API_URL` as baseURL
   - Service functions use `apiClient` to make requests

2. **Production flow:**
   - Build process reads `.env.production` → sets `VITE_API_URL=/api`
   - Built app serves from same domain as backend
   - `apiClient` makes requests to `/api/threads` → backend handles

## 🔍 Testing

Check browser console:
```javascript
console.log("VITE_API_URL:", import.meta.env.VITE_API_URL);
// Output: VITE_API_URL: http://localhost:3001
```

Expected behavior:
- ✅ Page loads and displays 3 default threads
- ✅ Form allows creating new threads
- ✅ New threads appear at top of list
- ❌ If threads don't load → Check if server is running on port 3001

## 📝 Key Concepts

| Concept | Purpose |
|---------|---------|
| **Environment Variables** | Config that changes per environment (dev/prod) |
| **VITE_ Prefix** | Only these are exposed to browser code |
| **Axios Instance** | Single reusable HTTP client with shared config |
| **Service Layer** | Centralized place for all API calls |
| **baseURL** | Base URL prepended to all requests |

## 🛠️ Commands

```bash
# Start dev server (client)
cd client && npm run dev

# Start API server (server)
cd server && npm start

# Build for production
cd client && npm run build
```
