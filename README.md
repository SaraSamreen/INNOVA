# INNOVA
### AI-Powered Marketing & Video Creation Platform

INNOVA brings content generation, avatar video production, product imagery, market research, and Instagram publishing into one workspace. Built with React, Node.js, and Python, it helps creators move from product ideas to marketing assets while keeping editing and team communication in the same application.

![INNOVA video editor, avatar generator, and Instagram publishing](docs/images/innova-showcase.jpg)

<sub>Showcase composed and enhanced from application screenshots.</sub>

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

## Product gallery

<details>
<summary><strong>Product studio, reel creation and templates</strong></summary>

![Product studio, reel creation, template library and avatar video](docs/images/innova-workflows.jpg)

</details>

<details>
<summary><strong>Market Analyzer and video editor</strong></summary>

![Market Analyzer and video editor](docs/images/market-editor.jpg)

The Market Analyzer uses Google Trends data with rule-based analysis.

</details>

<sub>Gallery visuals are enhanced compositions of application screenshots.</sub>

<details>
<summary><strong>Local development notes</strong></summary>

The frontend and Express server have separate dependency installs. Run `npm ci` at the repository root and in `server/`. Each starts with `npm start` in its own directory. Python dependencies are listed in [backend/requirements.txt](backend/requirements.txt).

MongoDB, FFmpeg, and credentials for the relevant external integrations are required. Local setup currently needs corrections to the avatar route import casing, the root Python startup script, and conflicting service ports and hardcoded URLs. These must be resolved before running the complete workflow.

The admin and media routes, payment confirmation, and chat authorization also need hardening before public deployment.

</details>
