# FF Squad Bot - Deploy to Render

## Files Created for Deployment:
- `render.yaml` - Render configuration (Background Worker)
- `Dockerfile` - Docker container configuration
- `Procfile` - Process file for deployment

## Deploy to Render:

### Option 1: Using render.yaml (Recommended)
1. Push code to GitHub
2. Go to https://dashboard.render.com
3. Create new "Background Service"
4. Connect your GitHub repository
5. Render will automatically detect `render.yaml`

### Option 2: Using Docker
1. Push code to GitHub
2. Create "Web Service" on Render
3. Select "Docker" as the runtime
4. Set build command: `docker build -t ff-bot .`
5. Start command: Not needed (CMD in Dockerfile)

## Configuration:
- Port: 5901 (configured in main.py)
- Region: Frankfurt (eu-west)
- Plan: Free tier

## API Endpoints:
- `http://your-render-url:5901/` - Home
- `http://your-render-url:5901/status` - Status
- `http://your-render-url:5901/5?uid=1234567890` - Squad invite

## Note:
The bot needs to connect to Garena game servers. Make sure the hosting provider allows outbound TCP connections.

