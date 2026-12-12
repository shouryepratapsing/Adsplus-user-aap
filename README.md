# Ads+ User App

Static, mobile-responsive Ads+ authentication frontend inspired by the mechanical "Porcelain" login reference supplied in the conversation.

## Features

- Mechanical lock dial with input-responsive detents and subtle pointer parallax.
- Sign in and Sign up modes.
- Email/password sign in and email/password account creation through the existing Better Auth API.
- Signup-only required checkbox linking to the Ads+ Privacy Policy and Terms & Conditions.
- Google sign-in is shown in both modes and does not require the policy checkbox.
- Existing session check and sign-out action.

## Deployment

This is a static site. The GitHub Actions workflow in `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on pushes to `main`.

In the repository, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**. Then check the workflow run under **Actions**.

## API configuration

The frontend uses `https://api.adsplusprof.me` by default and calls:

- `/api/auth/get-session`
- `/api/auth/sign-in/email`
- `/api/auth/sign-up/email`
- `/api/auth/sign-in/social` (Google)
- `/api/auth/sign-out`

For a different API origin, define `window.ADSPLUS_CONFIG = { apiBaseUrl: "https://your-api.example" }` before loading `src/main.js`.

The API must allow the deployed frontend origin in its CORS and Better Auth trusted-origin configuration. Google OAuth must have the correct callback URI configured on the provider and API.

## Consent handling note

The signup form blocks email/password signup until the user checks both policy links. This version enforces that check in the frontend only; it does not create a server-side consent audit record. Do not treat the checkbox as durable legal-consent storage until the API stores the acceptance and timestamp.
