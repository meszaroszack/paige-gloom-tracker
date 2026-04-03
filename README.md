Gloom Card Collection Tracker

A fast, single-page, responsive tracker to monitor your progress in collecting all 26 known variants of the Pokémon "Gloom."

Features

Responsive Grid: Automatically sizes from 2 columns on mobile to 6 columns on massive screens.

Visual Feedback: Click to toggle "Collected" states with fluid transitions from grayscale (uncollected) to vibrant (collected).

Persistent Data: Leverages localStorage so you never lose your progress if you refresh or leave the tab.

Lightweight: Entire UI, styling, and logic fit into a single optimized HTML file without needing build steps.

Running Locally

Because this application does not require a build step, you can simply open the index.html file in any modern web browser to use it immediately.

Alternatively, to run it with a local web server (useful for avoiding strict CORS policies in some browser environments):

npx serve


Deploying to Railway

This project is perfectly formatted to deploy natively on Railway without requiring a Dockerfile.

Upload to GitHub: Push these files (index.html, package.json, README.md) to a new GitHub repository.

Connect to Railway: - Log into Railway.app.

Click "New Project" -> "Deploy from GitHub repo".

Select your new repository.

Automatic Deployment:

Railway will automatically detect the package.json file.

It will run npm install and then utilize the npm start script (serve -l ${PORT:-8080}).

Railway provides the PORT environment variable automatically, making serve bind properly so your project becomes instantly accessible over the web.

Generate Domain: Head to the "Settings" tab of your service on Railway and click "Generate Domain" to get your public URL.

Enjoy tracking your Glooms!