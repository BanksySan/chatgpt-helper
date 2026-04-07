# ChatGPT Bulk Delete

A local web app for bulk selecting and deleting ChatGPT conversations. Browse your exported conversations in a searchable table, select the ones you want gone, and get a ready-to-run delete script.

## Why

ChatGPT doesn't offer bulk delete. If you have hundreds of conversations to clean up, this tool lets you search, filter, and select them visually, then delete them all at once.

## How It Works

1. You export your data from ChatGPT (which includes a `conversations.json` file)
2. You load that file into this app to browse, search, and select conversations
3. The app generates a small JavaScript snippet
4. You paste that snippet into the browser console on chatgpt.com to execute the deletions

The delete script runs directly in your chatgpt.com browser tab, so it uses your existing session — no tokens to copy, no Cloudflare issues, no CORS problems.

## Prerequisites

- Node.js 18+
- npm

## Setup

```bash
npm install
npm run build
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

## Usage

### Step 1: Export your ChatGPT data

Go to [chatgpt.com](https://chatgpt.com) → Settings → Data Controls → Export data. You'll receive an email with a download link. The zip contains a `conversations.json` file.

### Step 2: Load and select

Open the app, load your `conversations.json`, then use search and date filters to find conversations you want to delete. Use "Select All Filtered" to grab everything matching your filters.

### Step 3: Delete

Click "Delete Selected" to generate a script. Copy it, go to your chatgpt.com tab, open DevTools (F12) → Console, paste, and press Enter. Progress is logged in the console.

## Features

- Search conversations by title
- Filter by date range
- Select individual, per-page, or all filtered conversations
- Generated delete script with progress logging and rate limiting (400ms delay)
- Runs entirely on localhost

## Disclaimer

This tool uses unofficial ChatGPT backend endpoints that could change at any time. Deleted conversations cannot be recovered. Use at your own risk.
