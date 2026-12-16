# Solar System Explorer

**Michael Francomb | SEIS 622 Final Project**

## Overview

Solar System Explorer is an interactive educational web application that allows users to explore the eight planets of our solar system through an SVG-based orbital visualization, individual planet profiles, and interactive points of interest.

The application also integrates with the NASA Image and Video Library API to retrieve imagery for the Mars rover exploration topic.

## Technologies

- Angular
- TypeScript
- Express.js
- Node.js
- RxJS
- SVG
- Tailwind CSS and custom CSS
- NASA Image and Video Library API

## Prerequisites

- Node.js 22.12 or later within the Node.js 22 release line, or Node.js 24
- npm
- Internet access for dependency installation and external NASA imagery

## Installation and Startup

Open two terminals from the project root.

### Terminal 1 — Backend

```bash
cd server
npm ci
npm start
```

The Express server runs on http://localhost:3000.

### Terminal 2 — Frontend

```bash
cd client
npm ci
npm start
```

The Angular application runs on http://localhost:4200.

Open http://localhost:4200 in a web browser to explore the application.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/planets` | Retrieve summaries of all eight planets |
| GET | `/api/planets/:id` | Retrieve an individual planet profile |

The Angular development proxy forwards API requests to the Express server.

## External Data and Imagery

Planet descriptions and educational topics are based on authoritative scientific sources. Image credits and source links are included within the application.

The Mars rover exploration topic retrieves image metadata from NASA's Image and Video Library API at runtime. No API key is required. If the external service is unavailable, the locally stored educational content remains accessible.

The orbital visualization is illustrative and is not to scale. Interactive hotspots represent educational topics rather than precise geographic locations.