# INNOVA — AI-Powered Marketing & Video Creation Platform

**From product idea to publish-ready content, in one workspace.**

`React` · `Node.js` · `Express` · `Python` · `MongoDB` · `Firebase` · `Supabase` · `FFmpeg` · `Stripe`

INNOVA is an end-to-end marketing platform that brings AI-assisted content generation, avatar video production, product imagery, social publishing, market research, and real-time team communication together in one workspace.

## Engineering highlights

- **Built a script-to-video pipeline** that transforms product details into marketing scripts with OpenAI and submits avatar and voice selections to HeyGen for narrated video generation.
- **Engineered an in-app video studio** with server-side FFmpeg processing for trimming, clip assembly, text overlays, filters, and export.
- **Developed a market research tool** that uses Google Trends data to compare search interest, identify recent changes, and surface related queries through rule-based analysis.
- **Integrated Instagram publishing and scheduling**, including caption and hashtag suggestions, and built real-time team chat with Socket.IO.
- **Implemented a template library and payment flow** with Stripe payment intents, alongside product imagery and background-generation tools.

![INNOVA product showcase](docs/images/innova-showcase.png)

> A visual tour of INNOVA’s video editor, avatar generator, and Instagram publishing workflow.

[Watch the demo](public/videos/home-video.mp4) · [Features](#features) · [Architecture](#architecture) · [Getting started](#getting-started)

## The idea

A small team often needs multiple tools to research a topic, write a script, create a video, and prepare a social post. INNOVA explores bringing those steps into one workspace. A creator can start with a product, produce a narrated avatar video, refine footage, and prepare an Instagram post.

## Features

| Workflow | What the project implements |
| --- | --- |
| **Script and avatar video** | Write a script or generate one from product details using OpenAI, select a HeyGen avatar and voice, and poll for the finished video. |
| **Video editor** | Upload footage, trim and combine clips, add text overlays and filters, and export through a server-side FFmpeg pipeline. |
| **Reel templates** | Browse advertisement and ecommerce templates, edit scenes, and explore a quick-reel workflow. Premium templates use a Stripe payment flow. |
| **Product studio** | Explore product staging, image enhancement, background generation, logo, and poster tools. |
| **Market analyzer** | Use Google Trends data through `pytrends` to compare search interest and related queries. Query classification and written summaries are rule-based. |
| **Instagram** | Prepare a caption, generate hashtag suggestions, publish an image, or schedule a post. |
| **Collaboration** | Exchange messages through a Socket.IO-powered chat interface. |

## How the avatar workflow works

1. The React form accepts a script or product details.
2. The Express API requests a marketing script from OpenAI when the user chooses product-based generation.
3. The user selects a HeyGen avatar and voice. The server submits a video generation request.
4. The frontend polls for the video's status and displays the result when it is ready.

The [avatar generator](src/Dashboard/componentsD/AvatarVideoGenerator.js) and [avatar routes](server/routes/avatarVideoroutes.js) show the client and API sides of this flow.

## Architecture

```text
React application
  ├── Express / Node.js API
  │     ├── OpenAI + HeyGen        script and avatar video
  │     ├── FFmpeg                 video processing
  │     ├── Instagram Graph API    publishing and scheduling
  │     ├── Socket.IO              real-time chat
  │     └── MongoDB + Stripe       users, messages and purchases
  ├── Flask + pytrends             market research
  └── Firebase + Supabase SDKs     authentication and media integrations
```

The project also includes a separate Python avatar service and integrations for image generation. See [React routes](src/App.js), the [Express server](server/server.js), and [Flask market analyzer](backend/app.py) for entry points.

## Tech stack

**Frontend:** React, React Router, Tailwind CSS, Socket.IO client  
**Backend:** Node.js, Express, Python, Flask, Socket.IO  
**Data and services:** MongoDB, Firebase, Supabase, OpenAI, HeyGen, Google Trends, Instagram Graph API, Stripe  
**Media:** FFmpeg, Sharp, background removal and image-generation integrations

## Getting started

The repository contains a React frontend, an Express server, and Python services. A local setup requires Node.js and npm, Python, MongoDB, FFmpeg, and credentials for the integrations you want to try.

Install the JavaScript dependencies in the project root and server directory:

```bash
npm ci
cd server
npm ci
```

Install the Python dependencies in a virtual environment using [backend/requirements.txt](backend/requirements.txt). The Express server reads settings including `ATLAS_URI` or `MONGODB_URI`, `JWT_SECRET`, and the relevant provider keys, such as `OPENAI_API_KEY`, `HEYGEN_API_KEY`, `STRIPE_SECRET_KEY`, and Instagram credentials. Firebase client settings use `REACT_APP_FIREBASE_*` variables.

The frontend starts with `npm start` at the project root and Express starts with `npm start` in `server`. The market analyzer is implemented in `backend/app.py`.

### Current setup limitations

A fresh checkout needs some configuration work before the full system can run:

- On case-sensitive systems, the Express import `avatarVideoRoutes` differs from the tracked filename `avatarVideoroutes.js`.
- The root `backend` script references `product:app`, but the market analyzer is in `backend/app.py`.
- The Flask market analyzer and Express both default to port 5000, while several frontend requests use hardcoded localhost URLs.
- External services require their own accounts and credentials. The repository does not yet provide a complete environment example.

These are useful starting points for making the project easier to run and deploy. The [demo](public/videos/home-video.mp4) and screenshots provide a quick product tour.

## Repository guide

- [`src/`](src) — React screens and user workflows
- [`server/routes/`](server/routes) — Express API routes
- [`server/services/`](server/services) — Instagram scheduling and hashtag generation
- [`backend/app.py`](backend/app.py) — Google Trends market analyzer
- [`backend/avatar_server.py`](backend/avatar_server.py) — additional Python service

## Project status

INNOVA is a portfolio project exploring an end-to-end marketing workflow. Before a public deployment, the admin and media routes, payment confirmation, and chat authorization need security hardening. See the code for the current behavior of individual integrations.
