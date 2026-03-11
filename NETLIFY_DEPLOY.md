# Netlify Deployment Guide

## Files Created

1. **`netlify.toml`** - Netlify configuration file with build settings
2. **`public/_redirects`** - SPA routing support
3. **`.env.production`** - Production environment variables template

## Deployment Steps

### 1. Deploy to Netlify

```bash
# Install Netlify CLI globally
npm install -g netlify-cli

# Login to Netlify
netlify login

# Initialize your site
cd students/frontEnd
netlify init

# Or deploy directly
netlify deploy --prod
```

### 2. Set Environment Variables

In the Netlify dashboard, go to **Site Settings → Environment Variables** and add:

| Key | Value |
|-----|-------|
| `VITE_API_URL` | Your deployed backend URL (e.g., `https://your-backend.onrender.com/api/students`) |

### 3. Deploy Backend Separately

Since this frontend requires a MongoDB backend, you need to deploy the backend separately. Recommended platforms:

- **Render** (free tier available)
- **Railway** (free tier available)
- **Heroku** (no longer has free tier)

#### Render Deployment:
1. Connect your backend repository to Render
2. Set environment variables:
   - `MONGO_URI`: Your MongoDB connection string
   - `PORT`: 3001
   - `CLIENT_ORIGIN`: Your Netlify frontend URL (e.g., `https://your-site.netlify.app`)

### 4. Update Frontend API URL

After deploying the backend, update the `VITE_API_URL` environment variable in Netlify to point to your backend's URL.

## Project Structure

```
students/frontEnd/
├── netlify.toml              # Build configuration
├── public/
│   └── _redirects            # SPA routing
├── netlify/
│   └── functions/            # Serverless functions (optional)
└── .env.production           # Production environment template
```
