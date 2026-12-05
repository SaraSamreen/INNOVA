# Innova

**An AI marketing workspace for turning product ideas into short-form campaigns.**

Start with a product or topic, draft a script, generate an avatar video with narration, and refine it in an editing studio. Innova also brings market research, team chat, and Instagram publishing into the same workspace.

[Watch the product demo](public/videos/home-video.mp4) · [Engineering highlights](#engineering-highlights) · [Run locally](#run-locally)

## What you can do

| Stage | What Innova provides |
| --- | --- |
| Research | Explore market trends and competitor insights before deciding what to create. |
| Create | Generate marketing scripts, narrated avatar videos, posters, and logos. |
| Edit | Start with a reel template or work with uploaded clips. Trim footage, insert clips, and add text before export. |
| Publish | Generate hashtag suggestions and publish or schedule Instagram posts. |
| Collaborate | Use real-time chat to discuss campaign work with teammates. |

## Engineering highlights

- **Script to avatar video.** The React avatar generator connects to an AI service through the Express API. Script generation and avatar rendering are separate steps in the workflow. [Avatar generator](src/Dashboard/componentsD/AvatarVideoGenerator.js) · [API entry point](server/server.js)
- **Browser editor with server-side rendering.** The editor collects media and edit decisions. The Express video route uses FFmpeg to trim source footage and assemble clips for export. [Editor](src/video-editor/video.js) · [Video processing](server/routes/video.js)
- **Research and publishing.** The market analyzer supports researching trends, while the Instagram routes handle hashtag suggestions, publishing, and scheduling. [Market analyzer](src/DesignProduct/MarketSearchAnalyzer.js) · [Instagram routes](server/routes/instagram.js)
- **Real-time chat and paid templates.** Chat uses Socket.IO, and the payment routes use Stripe payment intents and track template purchases. [Chat](src/Chat/Chat.js) · [Payments](server/routes/payment.js)

## How it fits together

| Layer | Technology and role |
| --- | --- |
| Web app | React and React Router provide the dashboard, creation tools, editors, and publishing screens. |
| Application server | Node.js and Express serve API routes. Socket.IO handles real-time chat, and FFmpeg handles video processing. |
| Data and integrations | The server connects to MongoDB. Firebase and Supabase SDKs are included in the app, and Stripe handles payments. |

Start with the [application routes](src/App.js) to see how the workspace is organized, or the [server entry point](server/server.js) to trace a request into the backend.

## Run locally

The frontend and Express server have separate dependency installs. From the repository root, run these in separate terminals.

```bash
npm ci
npm start
```

```bash
cd server
npm ci
npm start
```

The frontend defaults to `http://localhost:3000` and Express to port `5000`. Configure the server with a MongoDB connection string (`ATLAS_URI` or `MONGODB_URI`), `JWT_SECRET`, and credentials for the integrations you intend to use. Install FFmpeg for video processing. AI generation, payments, and Instagram publishing require their respective service accounts and configuration. The linked demo is the quickest way to review the project without configuring those services.

