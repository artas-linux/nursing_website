# Research: Home Nursing Care Website

## Decision: Technology Stack

- **Frontend**: React with Vite for a fast development experience.
- **Styling**: Tailwind CSS for a utility-first CSS framework that aligns with the modular component approach.
- **Backend**: Node.js with Express.js for the API to handle the contact form.
- **Deployment**: Vercel for the frontend and Heroku for the backend, providing a simple and scalable deployment solution.

## Rationale

This stack was chosen for its popularity, robustness, and ease of development. React's component-based architecture is a perfect fit for the modular design requirement. Tailwind CSS allows for rapid UI development while maintaining a consistent design system. The Node.js/Express.js backend is lightweight and sufficient for the simple contact form functionality. Vercel and Heroku offer a streamlined deployment process with a generous free tier.

## Alternatives Considered

- **Vue.js/Nuxt.js**: A viable alternative to React, but React has a larger community and more available resources.
- **Next.js**: While powerful, it's more than what's needed for this simple website. A basic React setup with Vite is more appropriate.
- **CMS (e.g., WordPress, Contentful)**: A CMS could be used to manage content, but for the initial version, a static site with hardcoded content is simpler and faster to build.
