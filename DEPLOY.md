# Vercel Deployment Guide

This application is ready for deployment on Vercel. Follow these steps:

## Deployment Steps

1. **Connect to Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Import this project from your Git repository

2. **Environment Variables:**
   - Add any required environment variables in the Vercel dashboard
   - For Google Services integration, add:
     - `GOOGLE_SHEETS_ID`
     - `GOOGLE_API_KEY`
     - `GOOGLE_APPS_SCRIPT_URL`

3. **Build Configuration:**
   - Vercel will automatically detect the configuration from `vercel.json`
   - Build command: `vite build`
   - Output directory: `client/dist`

## Project Structure for Vercel

- `/api/` - Serverless functions for API endpoints
- `/client/` - React frontend application
- `/shared/` - Shared types and schemas
- `vercel.json` - Vercel deployment configuration

## API Endpoints

After deployment, the following endpoints will be available:

- `POST /api/ananda/submit` - Submit form data
- `GET /api/ananda/status/[referenceId]` - Check submission status
- `POST /api/webhook/google-apps-script` - Webhook for Google Apps Script

## Features

- Mobile-optimized form interface
- Real-time form validation
- Progress tracking
- Local draft saving
- Automated PDF generation workflow (via Google Apps Script)
- Email notifications

## Tech Stack

- **Frontend:** React 18, TypeScript, Tailwind CSS, shadcn/ui
- **Backend:** Vercel Serverless Functions
- **Form Handling:** React Hook Form with Zod validation
- **State Management:** TanStack Query
- **Deployment:** Vercel

The application is fully prepared for production deployment on Vercel.