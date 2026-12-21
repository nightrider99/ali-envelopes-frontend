# Ali Envelopes — Frontend

Customer-facing product catalogue for Ali Envelopes, a wholesale envelope business in Dhaka, Bangladesh.

## Features

- Browse envelope catalogue and specifications
- Search and filter products
- View product details and photo-gallery areas
- Request a quotation through WhatsApp
- Responsive, static frontend suitable for GitHub Pages

## Business contact

- **Business:** Ali Envelopes
- **Address:** 17/3-A Sayed Hasan Ali Line, Babu Bazar, Dhaka-1000, Bangladesh
- **Phone / WhatsApp:** 01731422601

## Run locally

Open `index.html` in a modern browser. No build step is required.

## Deploy with GitHub Pages

1. Create a GitHub repository named `ali-envelopes-frontend`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.

## Important: current backend status

This repository contains the public frontend only. It is not yet connected to a secure admin dashboard, database, or cloud photo storage. Do not add private API keys or service-role credentials to this frontend. Product-photo uploads and persistent catalogue editing require a separately configured backend (for example, Supabase with authentication, database, storage, and row-level security).
