# redirect-root
# Redirect Root Domain → www.iom-itb.id

This is a minimal static site for deployment via Coolify (or any static host).
It redirects all requests from `iom-itb.id` to `https://www.iom-itb.id`.

## How it works
- Uses `<meta http-equiv="refresh">` in HTML head.
- Optional link in body for fallback.

## Deployment
1. Push this repo to GitHub (e.g., `redirect-root`).
2. In Coolify:
   - Create new project → Static Site.
   - Connect this repository.
   - Set the domain to `iom-itb.id`.
   - Deploy.
3. Done! Now all requests to `iom-itb.id` redirect to `www.iom-itb.id`.
