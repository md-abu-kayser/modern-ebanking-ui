# WorldBank - Modern E-Banking UI (Tailwind + DaisyUI + Vanilla JS)

<!-- MIT License -->

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

<!-- Demo Live Link -->

[![Demo](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://md-abu-kayser.github.io/modern-ebanking-ui/)

<!-- Project Issues -->

[![Issues](https://img.shields.io/github/issues/md-abu-kayser/modern-ebanking-ui)](https://github.com/md-abu-kayser/modern-ebanking-ui/issues)

<!-- HTML & CSS -->

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

<!-- Styling / PostCSS -->

[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/docs/)
[![PostCSS](https://img.shields.io/badge/PostCSS-efefef?logo=postcss&logoColor=black)](https://postcss.org/)
[![daisyUI](https://img.shields.io/badge/daisyUI-5A0EF8?logo=tailwindcss&logoColor=white)](https://daisyui.com/)

<!-- Fonts & Icons -->

[![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?logo=google&logoColor=white)](https://fonts.google.com/)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-528DD7?logo=fontawesome&logoColor=white)](https://fontawesome.com/)
[![Heroicons](https://img.shields.io/badge/Heroicons-0EA5E9?logo=heroicons&logoColor=white)](https://heroicons.com/)

<!-- Unsplash / Images -->

[![Unsplash](https://img.shields.io/badge/Images-Unsplash-black?logo=unsplash&logoColor=white)](https://unsplash.com/)
[![Unsplash API](https://img.shields.io/badge/API-Unsplash%20Developers-000000?logo=unsplash&logoColor=white)](https://unsplash.com/developers)

<!-- Languages & Web Standards -->

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![ECMAScript Spec](https://img.shields.io/badge/ECMAScript-262-7A0BC0?logo=ecmascript&logoColor=white)](https://www.ecma-international.org/publications-and-standards/standards/ecma-262/)

<!-- Infra & Runtime -->

[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

---

A polished, static front-end prototype for a modern digital bank. WorldBank demonstrates a clean UX, client-side user/session management, simulated social auth flows, transaction handling, and advanced theming using Tailwind/DaisyUI. This repository is ideal as a UI/UX showcase, rapid prototype, or starting point for a production-grade app.

## Highlights

- Realistic banking flows (signup, login, dashboard, transfers, deposits, withdrawals)
- Simulated social authentication and onboarding
- Client-side persistence and session management
- Responsive, accessible UI with Tailwind CSS and DaisyUI
- Utilities for formatting, validation, and simulated PDF export
- Modular, class-based JavaScript for easy extension

## Live files

- [index.html](index.html) - Landing / Login
- [signup.html](signup.html) - SignUp and onboarding
- [dashboard.html](dashboard.html) - User dashboard and transactions
- [package.json](package.json) - Project metadata (dev tooling if added)
- [.gitignore](.gitignore)

## Frontend assets:

- [css/custom.css](css/custom.css)
- [tailwind.config.js](tailwind.config.js)

## Core JavaScript modules:

- [`BankUtilities`](js/utilities.js) - [js/utilities.js](js/utilities.js)
- [`StorageManager`](js/utilities.js) - [js/utilities.js](js/utilities.js)
- [`UserSession`](js/utilities.js) - [js/utilities.js](js/utilities.js)
- [`AuthManager`](js/auth.js) - [js/auth.js](js/auth.js)
- [`SocialAuthManager`](js/social-auth.js) - [js/social-auth.js](js/social-auth.js)
- [`DashboardManager`](js/dashboard.js) - [js/dashboard.js](js/dashboard.js)
- [`TransactionsManager`](js/transactions.js) - [js/transactions.js](js/transactions.js)
- [`ThemeManager`](js/theme.js) - [js/theme.js](js/theme.js)

## Features

- Secure-looking authentication flows with enhanced validation ([`AuthManager`](js/auth.js))
- Social sign-in simulation and new-user onboarding ([`SocialAuthManager`](js/social-auth.js))
- Persistent client-side users and transactions via localStorage helpers ([`StorageManager`](js/utilities.js))
- Dynamic dashboard rendering, charts placeholders, recent transactions and summary cards ([`DashboardManager`](js/dashboard.js))
- Transaction exports (JSON/PDF simulation) and downloadable receipts ([`BankUtilities.downloadAsPDF`](js/utilities.js))
- Theming with immediate preview and persistence ([`ThemeManager`](js/theme.js))
- Utility helpers: input parsing, currency/date formatting, password rules, debounce ([`BankUtilities`](js/utilities.js))

## Architecture and Key Components

- Frontend-only prototype (static HTML + Vanilla JS). No server required.
- Class-based modules encapsulate behavior:
  - [`AuthManager`](js/auth.js) - login / signup / session bootstrapping
  - [`DashboardManager`](js/dashboard.js) - dashboard lifecycle, navigation, transfers, profile update
  - [`TransactionsManager`](js/transactions.js) - filters, CSV/JSON export, transaction details
  - [`SocialAuthManager`](js/social-auth.js) - social provider simulation and onboarding
  - [`ThemeManager`](js/theme.js) - theme selector, mobile toggle, persistence
  - [`BankUtilities`](js/utilities.js) - shared helpers (formatting, validation, notifications)
  - [`UserSession`](js/utilities.js) and [`StorageManager`](js/utilities.js) - client-side session and storage abstraction

Open any of the above to inspect the implementation and comments (links above).

### Quick Start

### Requirements: modern browser. Optional: VS Code Live Server or any static file server.

1. Clone or download this repository.
2. Open the project root in your editor or run a static server (recommended for modals and file downloads):
   - VS Code: install Live Server, right-click `index.html` -> Open with Live Server
   - Node (simple): `npx serve .` (or `npx http-server .`)
3. Visit:
   - http://localhost:5500/index.html (or the path provided by your static server)
4. Try:
   - Create an account on [signup.html](signup.html)
   - Use social sign-in buttons injected by [`SocialAuthManager`](js/social-auth.js)
   - Explore transfer, add money, and transaction download features on [dashboard.html](dashboard.html)

Note: All data is stored in browser localStorage for demo purposes.

---

### Developer Notes and Extension Ideas

- Replace client-side persistence with a real API: adapt [`StorageManager`](js/utilities.js) to call server endpoints and update [`UserSession`](js/utilities.js).
- Integrate real OAuth providers by replacing the simulated flows in [`SocialAuthManager`](js/social-auth.js).
- Harden security: never store plaintext passwords in production; implement server-side authentication, hashed credentials, and secure tokens.
- Add unit/integration tests for utilities and flows (Jest / Playwright).
- Improve accessibility (a11y) and keyboard modal management.

### Project Structure

**Root files:**

- [index.html](index.html)
- [signup.html](signup.html)
- [dashboard.html](dashboard.html)
- [package.json](package.json)
- [tailwind.config.js](tailwind.config.js)
- [.gitignore](.gitignore)
- [README.md](README.md)

**Assets:**

- [css/custom.css](css/custom.css)

**Scripts:**

- [js/utilities.js](js/utilities.js)
- [js/auth.js](js/auth.js)
- [js/social-auth.js](js/social-auth.js)
- [js/dashboard.js](js/dashboard.js)
- [js/transactions.js](js/transactions.js)
- [js/theme.js](js/theme.js)

### License

- This project is licensed under the terms of the **[MIT License](./LICENSE)**.
- You may replace or update the license as needed for client or proprietary projects.

---

### Contact and Maintainer

- **Project:** _modern-ebanking-ui_
- **Name:** Md Abu Kayser - Full-Stack Engineer
- **Maintainer:** [md-abu-kayser](https://github.com/md-abu-kayser)
- **Email:** [abu.kayser.official@gmail.com](mailto:abu.kayser.official@gmail.com)
- **GitHub:** [github.com/abu.kayser-official](https://github.com/md-abu-kayser)

If you’d like this README tailored for a specific purpose - such as **hiring managers**, **open-source contributors**, or **client deliverables** - feel free to request a custom tone or format.

---

It’s designed to be **clean, well-structured**, and **pleasant to explore** - perfect for portfolio showcases, or professional demos.
**Thank you for reviewing this project!**

---
