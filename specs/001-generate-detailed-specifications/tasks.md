# Tasks: Home Nursing Care Website

**Input**: Design documents from `/home/archbtw/dev/projects/nursing_bizz/specs/001-generate-detailed-specifications/`

## Phase 3.1: Setup
- [ ] T001 Create project structure with `dist` and `src` directories.
- [ ] T002 [P] Create a `src/css` directory and a `src/css/style.css` file.
- [ ] T003 [P] Create a `src/js` directory and a `src/js/main.js` file.
- [ ] T004 [P] Create an `images` directory.

## Phase 3.2: Core Implementation (HTML)
- [ ] T005 Create the `index.html` file in the `src` directory.
- [ ] T006 Create the `services.html` file in the `src` directory.
- [ ] T007 Create the `about.html` file in the `src` directory.
- [ ] T008 Create the `contact.html` file in the `src` directory.
- [ ] T009 Create the `testimonials.html` file in the `src` directory.

## Phase 3.3: Core Implementation (CSS)
- [ ] T010 [P] Add styles for the header and footer in `src/css/style.css`.
- [ ] T011 [P] Add styles for the buttons and cards in `src/css/style.css`.
- [ ] T012 [P] Add responsive styles for all pages in `src/css/style.css`.

## Phase 3.4: Core Implementation (Backend)
- [ ] T013 Create the contact form API endpoint in `backend/src/api/contact.js`.
- [ ] T014 Implement the logic to send an email with the contact form data.

## Phase 3.5: Integration
- [ ] T015 Integrate the contact form on `contact.html` with the backend API using JavaScript in `src/js/main.js`.

## Phase 3.6: Polish
- [ ] T016 [P] Add content to all HTML files.
- [ ] T017 [P] Optimize images for the web and add them to the `images` directory.
- [ ] T018 [P] Perform an accessibility audit and fix any issues in the HTML and CSS.
- [ ] T019 [P] Perform an SEO audit and add relevant keywords and meta tags to all HTML files.

## Phase 3.7: Deployment
- [ ] T020 Copy all files from `src` to `dist`.
- [ ] T021 Deploy the `dist` directory to a static web hosting provider (e.g., Netlify, Vercel).
- [ ] T022 Deploy the `backend` project to Heroku.
- [ ] T023 Configure the domain and SSL certificate.

## Dependencies
- `T001` blocks all other tasks.
- `T005`-`T009` block `T010`-`T012` and `T015`.
- `T013` and `T014` block `T015`.
- All implementation tasks block the polish and deployment tasks.

## Parallel Example
```
# Launch T002, T003, and T004 together:
Task: "Create a src/css directory and a src/css/style.css file."
Task: "Create a src/js directory and a src/js/main.js file."
Task: "Create an images directory."
```
