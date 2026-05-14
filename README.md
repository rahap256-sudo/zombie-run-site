# Zombie Run Site

Static public pages for Zombie Run store submission and user support.

## Pages

- `/` - service overview
- `/privacy` - privacy policy
- `/account-deletion` - account deletion guide
- `/terms` - service and safety notice

## Operator

- Name: 강은수
- Contact: <gigk2563@gmail.com>
- Distribution region: Korea

## Deploy With Vercel

1. Create a new GitHub repository, for example `zombie-run-site`.
2. Push this folder as the repository root.
3. Import the repository in Vercel.
4. Framework preset: `Other`.
5. Build command: leave empty.
6. Output directory: leave empty or use `.`.
7. After deploy, use the generated `/privacy` URL in Play Console and App Store Connect.

## Manual Items Before Store Submission

- Replace temporary Vercel URL with a custom domain if desired.
- Review the privacy policy text before public release.
- Confirm the account deletion flow in the production app.
- Confirm Google Maps, Supabase, Render, and Upstash are disclosed accurately.
