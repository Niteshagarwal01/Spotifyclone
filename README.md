
# Spotify Clone 🎵
![Gemini_Generated_Image_do2kvydo2kvydo2k](https://github.com/user-attachments/assets/0d50a275-6023-4525-af9d-f8531115e2b8)


## Overview

Spotify Clone is a full-stack, real-time music streaming web application inspired by Spotify. It features music playback, album and song management, real-time chat, user activity, and admin analytics.

## Features

- 🎸 Play, pause, next, previous songs
- 🔈 Volume control with slider
- 🎧 Admin dashboard for managing albums and songs
- 💬 Real-time chat between users
- 👨🏼‍💼 Online/offline user status
- 👀 See what other users are listening to in real-time
- 📊 Analytics dashboard for admins
- � Modern UI with React, TailwindCSS, Zustand, and Radix UI

## Tech Stack

**Frontend:**
- React + TypeScript + Vite
- Zustand (state management)
- Clerk (authentication)
- TailwindCSS
- Radix UI
- Socket.io-client

**Backend:**
- Node.js + Express
- MongoDB + Mongoose
- Clerk (authentication)
- Socket.io
- Cloudinary (media storage)

## Folder Structure

```
Spotifyclone/
├── backend/
│   ├── src/
│   │   ├── controller/      # Express controllers (admin, album, song, user, stat)
│   │   ├── lib/             # DB, cloudinary, socket setup
│   │   ├── middleware/      # Auth middlewares
│   │   ├── models/          # Mongoose models (Album, Song, User, Message)
│   │   ├── routes/          # API routes
│   │   └── index.js         # App entrypoint
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # UI components
│   │   ├── layout/          # Main layout and audio player
│   │   ├── lib/             # Axios, utils
│   │   ├── pages/           # App pages (home, admin, album, chat, search, 404)
│   │   ├── providers/       # Auth provider
│   │   ├── stores/          # Zustand stores (auth, chat, music, player)
│   │   └── types/           # TypeScript types
│   ├── public/              # Static assets (albums, songs, images)
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB database

### Backend Setup
1. Go to the `backend` folder:
	```bash
	cd backend
	npm install
	```
2. Create a `.env` file:
	```env
	PORT=5000
	MONGODB_URI=your_mongodb_uri
	ADMIN_EMAIL=your_admin_email
	NODE_ENV=development
	CLOUDINARY_API_KEY=your_cloudinary_api_key
	CLOUDINARY_API_SECRET=your_cloudinary_api_secret
	CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
	CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
	CLERK_SECRET_KEY=your_clerk_secret_key
	```
3. Start the backend server:
	```bash
	npm run dev
	```

### Frontend Setup
1. Go to the `frontend` folder:
	```bash
	cd frontend
	npm install
	```
2. Create a `.env` file:
	```env
	VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
	```
3. Start the frontend dev server:
	```bash
	npm run dev
	```

### Seeding Data (Optional)
To seed albums and songs, run:
```bash
cd backend
npm run seed:albums
npm run seed:songs
```

## Usage

- Visit `http://localhost:3000` for the frontend.
- Register/login with Clerk authentication.
- Explore music, chat with users, and view activity.
- Admins can access `/admin` for dashboard and analytics.

## Environment Variables

### Backend `.env`
```
PORT=5000
MONGODB_URI=your_mongodb_uri
ADMIN_EMAIL=your_admin_email
NODE_ENV=development
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
```

### Frontend `.env`
```
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

## License

MIT
