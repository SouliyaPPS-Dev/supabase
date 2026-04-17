# Self-Hosted Supabase on Railway

This repository contains the configuration for self-hosting Supabase using Docker Compose, optimized for Railway.

## Quick Start

1.  **Clone this repository** (if you haven't already).
2.  **Ensure `.env` is populated.** I have already generated random secrets and keys for you in the local `.env` file.
3.  **Push to your GitHub repository:**
    ```bash
    git add .
    git commit -m "chore: setup supabase for railway"
    git branch -M main
    git push -u origin main
    ```
4.  **Deploy on Railway:**
    - Go to [Railway](https://railway.app/) and create a new project.
    - Select **"Deploy from GitHub repo"** and choose your `supabase` repository.
    - Railway will detect the `docker-compose.yml` and create multiple services.

## Important Configurations

### 1. Environment Variables
Railway will need the environment variables from your `.env` file. You have two options:
- **Automatic:** Railway's CLI or UI can import the `.env` file.
- **Manual:** Ensure the following critical variables are set in the Railway Project settings (Shared variables):
    - `POSTGRES_PASSWORD`
    - `JWT_SECRET`
    - `ANON_KEY`
    - `SERVICE_ROLE_KEY`
    - `DASHBOARD_PASSWORD`

### 2. Domains & URLs
Once Railway deploys the services, you will need to map domains to `kong` and `studio`:
- **Supabase Studio (Dashboard):** Generate a domain for the `studio` service on port `3000`.
- **API Gateway (Kong):** Generate a domain for the `kong` service on port `8000`.

**Update your URLs:**
After you have the domains, update the following in your Railway environment variables:
- `SUPABASE_PUBLIC_URL`: Set this to your `kong` domain (e.g., `https://supabase-api.up.railway.app`).
- `API_EXTERNAL_URL`: Also set to your `kong` domain.
- `SITE_URL`: Set to your frontend application's URL.

### 3. Persistence
This configuration uses **Named Volumes** for:
- `supabase_db_data`: Postgres data.
- `supabase_storage_data`: Files stored in Supabase Storage.

Railway should handle these as persistent volumes if you configure them in the UI, or it will create them automatically based on the `docker-compose.yml`.

## Troubleshooting
- **Studio Password:** Access the dashboard at your studio domain with username `supabase` and the `DASHBOARD_PASSWORD` from your `.env`.
- **API Connectivity:** If your client cannot connect, ensure `SUPABASE_PUBLIC_URL` is set correctly to the `kong` service's public domain.
