# Security

## Public Showcase Policy

This repository contains documentation only. It does not publish client implementation code, private couture media, customer enquiries, R2 keys, D1 database IDs, or admin credentials.

## Production Controls

- Admin routes are protected by signed HTTP-only cookies
- Admin password is stored as a secret
- Public POST endpoints use validation and rate limiting
- Customer reference uploads are stored outside source control
- D1 queries use prepared statements
- Security headers are applied through middleware

