# Node.js Server for Render.com

A simple Node.js Express server configured for deployment on Render.com.

## Features

- Express.js web server
- Health check endpoint
- RESTful API endpoints
- Error handling
- Environment variable support

## Local Development

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

The server will run on `http://localhost:3000` by default.

## Deployment on Render.com

1. Push this code to a Git repository (GitHub, GitLab, or Bitbucket)

2. Go to [Render.com](https://render.com) and create a new account or sign in

3. Click "New +" and select "Web Service"

4. Connect your repository

5. Configure the service:
   - **Name**: Your service name
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Choose your plan (Free tier available)

6. Click "Create Web Service"

Render will automatically:
- Detect Node.js
- Install dependencies
- Start your server
- Provide a public URL

## Environment Variables

You can set environment variables in Render's dashboard:
- `PORT`: Automatically set by Render (defaults to 3000 locally)
- `NODE_ENV`: Set to "production" on Render

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check endpoint
- `GET /api/hello` - Sample API endpoint
- `POST /api/data` - Sample POST endpoint

## Notes

- Render automatically provides the `PORT` environment variable
- The server listens on the port provided by Render
- Make sure to commit `package.json` and `package-lock.json` to your repository

