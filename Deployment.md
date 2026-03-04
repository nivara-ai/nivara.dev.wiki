# Deployment

## Production

- Platform: Vercel
- URL: [https://nivara.dev](https://nivara.dev)
- Source branch: `main`

## CI

GitHub Actions workflow:

- `.github/workflows/ci.yml`
- Runs on push/pull_request to `main`
- Performs type check and production build

## Release Process

1. Merge to `main`
2. CI must pass
3. Create GitHub Release with changelog summary
4. Verify production deployment on Vercel
