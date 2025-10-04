# Persistent Terminal API - Web Frontend

Beautiful web interface for the Persistent Terminal API.

## Features

- 🎨 Modern dark/light theme
- 📺 Real terminal emulation with xterm.js
- 👥 Multi-user support with filtering
- 🔄 Real-time terminal output
- 📋 Terminal list management
- 🛑 Bulk operations (stop all terminals)

## Quick Start

1. Start the backend API (port 2556):
```bash
cd ..
npm run dev
```

2. Start the frontend server (port 2555):
```bash
cd frontend
npm start
```

3. Open browser:
```
http://localhost:2555
```

## Usage

1. **Create Terminal**: Click "New Terminal" button, enter user ID and working directory
2. **Select Terminal**: Click on any terminal in the left sidebar
3. **Use Terminal**: Type commands directly in the terminal window
4. **Filter by User**: Use the dropdown in the header to filter terminals by user
5. **Stop All**: Click "Stop All" to terminate all terminals (filtered by selected user)
6. **Theme Toggle**: Click the sun/moon icon to switch between light and dark themes

## Configuration

Edit `.env` to change the frontend port:

```env
FRONTEND_PORT=2555
```

The API URL is configured in `app.js`:
```javascript
const API_BASE_URL = 'http://localhost:2556/api';
```

## Technology Stack

- Pure HTML/CSS/JavaScript
- Tailwind CSS (via CDN)
- xterm.js - Terminal emulation
- xterm-addon-fit - Auto-resize terminals
- Material Symbols - Icons
