PAANI ALERT — WATER & RAIN MANAGEMENT
=====================================

HOW TO RUN
1. Extract the ZIP folder.
2. Open index.html in Chrome, or use VS Code + Live Server.
3. Internet connection is needed for map tiles, fonts and live weather.

VERCEL DEPLOY
1. Upload the contents of this folder to a GitHub repository (index.html must be in the root).
2. In Vercel, choose Add New -> Project and import that GitHub repository.
3. Framework Preset: Other. Build Command: leave blank. Output Directory: . (or leave default if Vercel detects static files).
4. Deploy.

FEATURES
- Responsive dashboard for desktop and mobile.
- Overview cards and recent community reports.
- Report submission form with validation.
- Search and filter reports.
- Report detail modal and local status update.
- Export reports to CSV.
- Karachi map with sample and user-submitted report markers.
- Live Karachi weather and forecast using Open-Meteo.
- Safety guide and demo notice.

IMPORTANT LIMITATIONS
- This is a polished front-end demonstration, not a connected municipal service.
- The six starting reports are sample/demo records, not verified real incidents.
- New reports and status changes are saved in the current browser only (localStorage). They are not shared with other visitors or sent to any authority.
- To make this a true multi-user production platform, connect a backend/database (e.g. Supabase or Firebase), add authentication and moderation, and secure the API.
- Weather data is fetched live from Open-Meteo when internet is available. Weather is informational, not an official flood warning.
- Map uses OpenStreetMap tiles and approximate sample coordinates.

FILES
index.html  Main application
style.css   Responsive design
app.js      Interactions, local data, map and weather
README.txt  Setup and deployment instructions
