# 🎬 StreamFinder

**Every movie & TV show across every streaming platform — in one place.**

Discover 800,000+ titles with real posters, YouTube trailers, critic ratings, trending data, and streaming availability across Netflix, Hulu, Max, Disney+, Apple TV+, Peacock, Paramount+, and more.

## Features

- **🔥 Trending Now** — Real-time trending movies and TV shows updated weekly
- **⭐ Critic Picks** — Top-rated films by audience vote (TMDB's community ratings)
- **📈 Most Popular** — Sorted by popularity across all platforms
- **🎬 In Theaters** — Currently playing in cinemas
- **📅 Coming Soon** — Upcoming releases
- **📺 TV Trending / Top TV** — Television series tabs
- **🎭 16 Genre Filters** — Action, Sci-Fi, Horror, Romance, Documentary, and more
- **🕯️ 10 Mood Filters** — Date Night, Solo Binge, Need a Cry, Chill, etc.
- **🔍 Full Search** — Search any title, actor, or keyword across TMDB's entire catalog
- **▶️ YouTube Trailers** — Auto-playing trailer embeds in the detail modal
- **📺 Streaming Availability** — See which platforms carry each title (US)
- **👁 View History** — Tracks your recently viewed titles locally
- **♾️ Infinite Loading** — Load More button fetches next pages (up to 600 titles per query)

## Quick Start (Local)

1. Download `index.html`
2. Open it in any browser (Chrome, Safari, Firefox)
3. Get a free TMDB API key at [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
4. Paste the key and click **Connect & Launch**

That's it — no build step, no dependencies, no server.

## Deploy to Netlify (Free)

### Option A: Drag & Drop (Fastest)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the entire `streamfinder` folder onto the page
3. Done — you'll get a live URL like `https://streamfinder-abc123.netlify.app`

### Option B: Via GitHub (Auto-deploys on push)

#### Step 1: Put the code on GitHub

```bash
# If you don't have git installed, download from https://git-scm.com

# Navigate to the project folder
cd streamfinder

# Initialize git
git init
git add .
git commit -m "Initial commit - StreamFinder"

# Create a repo on github.com (click + → New Repository → name it "streamfinder")
# Then connect and push:
git remote add origin https://github.com/YOUR_USERNAME/streamfinder.git
git branch -M main
git push -u origin main
```

#### Step 2: Connect to Netlify

1. Go to [app.netlify.com](https://app.netlify.com) and sign up (free) with your GitHub account
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** → authorize → select your `streamfinder` repo
4. Build settings:
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.`
5. Click **Deploy site**

Now every time you push to GitHub, Netlify auto-deploys.

#### Step 3: Custom Domain (Optional)
1. In Netlify dashboard → **Domain settings**
2. Click **Add custom domain**
3. Follow DNS instructions for your domain

## How the Recommendations Work

StreamFinder uses TMDB's real-time data APIs:

| Tab | What It Shows | Source |
|-----|--------------|--------|
| 🔥 Trending Now | Most talked-about titles this week | TMDB trending (views, votes, shares) |
| ⭐ Critic Picks | Highest-rated by community vote | `vote_average.desc` with min vote threshold |
| 📈 Most Popular | Highest TMDB popularity score | Calculated from views, votes, watchlists |
| 🎬 In Theaters | Currently in cinemas | TMDB now_playing endpoint |
| 📅 Coming Soon | Upcoming releases | TMDB upcoming endpoint |

**Genre & Mood filters** use TMDB's discover API with `sort_by=popularity.desc` and `vote_count.gte=20` to ensure quality results.

**Streaming availability** comes from TMDB's watch/providers endpoint (powered by JustWatch data) — shows which platforms carry each title in the US.

## User Data & History

- **View history** is saved to `localStorage` in your browser
- Up to 30 recently viewed titles are tracked
- History shows as a scrollable row at the top of the page
- Click "Clear" to wipe it
- No data is sent to any server — everything stays in your browser

## Tech Stack

- **Zero dependencies** — pure HTML, CSS, vanilla JavaScript
- **Single file** — `index.html` is the entire app
- **TMDB API** — movie/TV data, posters, trailers, streaming info
- **YouTube embeds** — trailer playback
- **localStorage** — API key persistence + view history
- **Netlify** — free hosting with auto-deploy

## API Key

You need a free TMDB API key. Get one in 30 seconds:

1. Go to [themoviedb.org](https://www.themoviedb.org/) and create an account
2. Go to **Settings** → **API** → **Request an API Key**
3. Choose "Developer" → fill in basic info
4. Copy your API key (v3 auth)

The key is stored in your browser's localStorage. It's never sent anywhere except to TMDB's API.

## License

MIT — do whatever you want with it.
