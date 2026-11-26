# cloudcore

## Current implementation

- Email/password registration and login with Supabase Auth
- Private file storage (50 MB per file)
- Upload, download, folders, rename and delete
- Per-user row-level security and private Storage bucket

## Deployment

The repository has a GitHub Actions workflow for GitHub Pages. Enable Pages once in repository Settings and select **GitHub Actions** as the source.

## Supabase

Uses the existing KDS-AI-v1 project. CLOUDCORE data is isolated in:
- `public.cloudcore_entries`
- `cloudcore-files` private Storage bucket

The browser contains only the Supabase publishable key. Never add a service-role key to this repository.

## Apple Files / WebDAV

A Supabase Edge Function provides a Basic-authenticated WebDAV endpoint:

`https://eopvkwhcgznvubesaszv.supabase.co/functions/v1/cloudcore-webdav/`

Sign in with the same CLOUDCORE email and password used on the website. Supported methods include PROPFIND, GET, HEAD, PUT, MKCOL, DELETE and MOVE. The endpoint authenticates each request through Supabase Auth and uses the signed-in user's RLS-scoped client.
