# INNOVA
### AI-Powered Marketing & Video Creation Platform

INNOVA brings content generation, avatar video production, product imagery, market research, and Instagram publishing into one workspace. Built with React, Node.js, and Python, it helps creators move from product ideas to marketing assets while keeping editing and team communication in the same application.

**From product idea to marketing content — in one integrated workspace.**

[Product gallery](#product-gallery) · [Engineering highlights](#engineering-highlights) · [Architecture](#architecture) · [Local setup](#local-setup)

## The workflow

INNOVA connects the stages of a content-creation workflow: develop a product concept, generate a script, create an avatar-led video, refine the visuals, and prepare content for Instagram. Search-interest analysis and team communication support the creative process within the same application.

## Core capabilities

| Capability | What users can do |
| --- | --- |
| **AI video creation** | Generate a marketing script from product details, select an avatar and voice, and create a narrated video. |
| **Video editing** | Trim and combine clips, add text overlays, adjust visual filters, and export edited footage. |
| **Reel templates** | Customize advertisement and ecommerce scenes through a template library with free and premium options. |
| **Product studio** | Work with product staging, image enhancement, backgrounds, logos, and posters. |
| **Market research** | Compare Google Trends search interest, inspect recent changes, and discover related queries. |
| **Instagram publishing** | Prepare captions and hashtag suggestions, publish images, or schedule posts. |
| **Team chat** | Exchange messages in real time within the workspace. |

## Product gallery

### Creation and publishing
![INNOVA video editor, avatar generator, and Instagram publishing](docs/images/innova-showcase.jpg)

### Product studio and templates
![Product studio, reel creation, template library and avatar video](docs/images/innova-workflows.jpg)

### Market research
![Market Search Analyzer](docs/images/market-analyzer.jpg)

## Engineering highlights

- **Script-to-video pipeline.** Express routes connect OpenAI script generation with HeyGen avatar rendering. The React client handles avatar and voice selection and polls generation status until the output is available.
- **Server-side video processing.** The editing interface sends media and editing parameters to an FFmpeg pipeline for trimming, clip assembly, overlays, filters, and export.
- **Search-interest analysis.** A Flask service retrieves Google Trends data through `pytrends`, calculates average interest and recent growth, and produces reports using rule-based query classification.
- **Publishing and scheduling.** Instagram API routes support image publishing and scheduled posts, with a background scheduler and a separate hashtag-generation service.
- **Real-time communication and payments.** Socket.IO supports team chat, while Stripe payment intents and purchase records support access to premium templates.

## Technology

| Layer | Technologies |
| --- | --- |
| Frontend | React, React Router, Tailwind CSS |
| Backend | Node.js, Express, Python, Flask, Socket.IO |
| Data and cloud | MongoDB, Firebase, Supabase |
| AI and research | OpenAI, HeyGen, Google Trends, Gemini integrations |
| Media and publishing | FFmpeg, Sharp, Instagram Graph API |
| Payments | Stripe |

## Architecture

![INNOVA architecture showing the React workspace, Express API, market analyzer, cloud integrations, and connected services](docs/images/innova-architecture.png)

### Service responsibilities

| Component | Responsibility |
| --- | --- |
| **React workspace** | Content creation, editing controls, media previews, and generation-status updates. |
| **Express API** | AI provider orchestration, authentication routes, media processing, chat, payments, and publishing. |
| **Python research service** | Google Trends retrieval, query classification, and search-interest summaries. |
| **Data services** | MongoDB application records, Firebase authentication integration, and Supabase draft storage. |

### Engineering depth

The project combines asynchronous AI generation, server-side media processing, real-time messaging, and scheduled publishing across a React, Node.js, and Python stack. Its engineering focus is coordinating these systems into a coherent creative workflow.

## Local setup

The [setup guide](docs/SETUP.md) covers dependencies, service configuration, launch commands, and platform-specific adjustments. [Environment templates](docs/config/) provide a starting point for configuring development accounts and integrations.

## Evaluation approach

The [evaluation plan](docs/EVALUATION.md) defines repeatable checks for video-generation turnaround, export quality, search-data calculations, and user task completion. It provides a structured way to capture technical performance and usability evidence as the project develops.
