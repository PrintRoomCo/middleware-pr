# Uniforms Product Editor

## Overview
Express.js + EJS web application for managing products in a Supabase-backed uniforms store. Password-protected admin tool for CRUD operations on products, swatches, sizes, images, and pricing.

## Architecture
- **Runtime**: Node.js 20+ with Express
- **Views**: EJS templates with express-ejs-layouts
- **Database**: Supabase (service_role key, bypasses RLS)
- **Auth**: Shared password gate via cookie-session
- **Port**: 5000 (Replit webview requirement)

## Project Structure
```
server.js          — Express entry point, auth routes, middleware
lib/supabase.js    — Supabase client initialization
middleware/auth.js — Password-gate middleware
routes/            — CRUD route handlers (products, swatches, sizes, images, pricing)
views/             — EJS templates
```

## Required Secrets
All must be set in Replit Secrets:
- `SUPABASE_URL` — Supabase project URL
- `SUPABASE_SERVICE_KEY` — Supabase service_role key
- `APP_PASSWORD` — Login password for the editor
- `SESSION_SECRET` — Random string for signing session cookies

The app will refuse to start if any are missing.

## Running
The app starts via the "Start application" workflow (`node server.js`) on port 5000.
