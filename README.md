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

WebDAV runs on a Cloudflare Worker because Supabase Edge Functions do not accept the PROPFIND method required by WebDAV clients.

Endpoint:

`https://cloudcore-webdav.adam-kraus.workers.dev/`

Sign in with the same CLOUDCORE email and password used on the website. The Worker authenticates through Supabase Auth and accesses the user's rows and private Storage objects with that user's access token. Supported methods: PROPFIND, GET, HEAD, PUT, MKCOL, DELETE and MOVE.

The Supabase Dashboard can also manage stored objects directly under Storage → cloudcore-files. The GitHub Pages app remains the normal CLOUDCORE file interface.
