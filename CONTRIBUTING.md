# Contributing to SWAYAM Ace

Thanks for helping improve SWAYAM Ace.

## Local setup

1. Copy `.env.example` to `.env.local` and add your own Supabase values.
2. Install dependencies: `npm ci`
3. Start development: `npm run dev`

## Tests

Run:

```bash
npm test
npm run build
```

## Pull requests

- Fork the repository and create a focused branch.
- Keep changes small and explain the problem, change, and test result.
- Add or update tests when behaviour changes.
- Update the README when setup, behaviour, or limitations change.
- Never commit `.env` files, API keys, passwords, private data, or generated outputs.

## Issues

Include steps to reproduce, expected behaviour, actual behaviour, and relevant logs with secrets removed.
