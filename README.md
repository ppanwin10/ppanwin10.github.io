# ppanwin10.github.io

Static pages for the OpenOx apps:

- `/openox/pair` — opens a phone pairing code in the OpenOx iPhone app, or explains how to get the app and reach the computer. The pairing invitation stays in the link's `#` fragment, which browsers never send to this site. The page loads nothing from other sites and collects nothing.
- `/.well-known/apple-app-site-association` — lets the OpenOx iPhone app open `/openox/pair` links directly (Universal Links).
