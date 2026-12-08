# Socle — Java SaaS starter kit

Spring Boot 4, React 19 and Flutter, with self-hosted Keycloak and passwordless sign-in. Accounts, security, personal data controls and tests are already done, so you start with your own business logic.

**This repository only shows screenshots. The source code is sold on Gumroad: [amariquest42.gumroad.com/l/socle-kit](https://amariquest42.gumroad.com/l/socle-kit) (99 USD, one license per company).**

## What is inside the kit

- **Sign-in**: magic link by email that also works when opened on another device, optional password and two-factor authentication, session revocation.
- **Web**: React 19 and TypeScript, server-side session, no token in the browser, CSRF protection.
- **Mobile**: Flutter app for Android and iOS, PKCE sign-in, tokens in secure storage.
- **Backend**: modular Spring Boot 4, checked by Spring Modulith.
- **Privacy**: personal data export, account deletion, audit log.
- **Quality**: integration tests with real PostgreSQL and Keycloak, CI for GitLab and GitHub.
- **Documentation** in English and French.

## Screenshots

Taken with a fictitious demo account and invented data.

### Web

| Welcome | Sign in with a link |
|---|---|
| ![Welcome page](screenshots/web-01-welcome.png) | ![Magic link sign-in](screenshots/web-02-magic-link.png) |

| Dashboard | Expenses |
|---|---|
| ![Dashboard](screenshots/web-03-dashboard.png) | ![Expenses](screenshots/web-04-expenses.png) |

| Profile | Privacy: export and deletion |
|---|---|
| ![Profile](screenshots/web-05-profile.png) | ![Privacy](screenshots/web-06-privacy.png) |

### Mobile (Android)

| Sign in | Check your email | Account | Dark theme |
|---|---|---|---|
| ![Sign in](screenshots/mobile-01-sign-in.png) | ![Check email](screenshots/mobile-02-check-email.png) | ![Account](screenshots/mobile-03-account.png) | ![Dark theme](screenshots/mobile-04-account-dark.png) |

## Questions

youssef.amari0007x@gmail.com

All rights reserved. The screenshots may not be reused without permission.
