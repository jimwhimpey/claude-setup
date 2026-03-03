# Project Overview

Photo sharing app with enhanced privacy and more personal connection. It is called Superlight.

# Project Description

Users must be logged in to use a home page.

Users not logged in are able to login or sign up.

Sign up should be as minimal as possible, require email confirmation and set a default username that is real words in camel case.

Users are prompted to update from the default username.

Users can upload photos with captions.

Captions can have tags.

Users can have a profile photo.

Users can follow other users.

All follow requests must be approved and are not reciprical by default.

The homepage lists people you follow in order of most recent photo uploads. It shows how many photo uploads there have been since you last saw. Clicking on the user will take you to their profile page in order of most recent. It shows a line when you're caught up. Looking at the photos marks them as seen.

Users can like photos and the user who posted the photo can see them but the count is not publicly visible.

# Tech Stack

- **Framework**: React front end, node backend
- **Language**: TypeScript
- **Styling**: CSS Modules
- **State Management**: Redux
- **Testing**: Jest
- **Package Manager**: npm
- **Database**: postgres on Supabase
- **Image host**: Imgix
- **Source control**: git
- **Payment handler**: stripe

# Project Structure
```
src/
  components/    # Reusable UI components
  pages/         # Route-level components (or app/ for Next.js)
  hooks/         # Custom React hooks
  store/         # State management
  services/      # API clients and external integrations
  utils/         # Pure utility functions
  types/         # Shared TypeScript types and interfaces
  api/           # Backend API
```

# Development Commands
```bash
npm run dev       # Start development server
npm run build     # Production build
npm run test      # Run tests
npm run lint      # Lint code
npm run typecheck # Run tsc --noEmit
```

# Code Style & Conventions

- Prefer named exports over default exports
- Co-locate component styles, tests, and types with the component file
- Prefix custom hooks with `use`
- Use descriptive variable names — avoid abbreviations

# TypeScript Guidelines

- Define types in `.types.ts` files co-located with their module, or in `src/types/` for shared types
- Prefer `interface` for object shapes, `type` for unions and aliases
- Use `unknown` instead of `any` when type is truly unknown

# Testing Guidelines

- Write tests for all utility functions and custom hooks
- Test files live next to source files: `Button.tsx` → `Button.test.tsx`
- Aim for meaningful coverage, not 100% coverage


# API & Data Fetching

REST API.

Calls hit /api/

Has a system of API keys, secrets and sessions

# Environment Variables

- All env vars must be defined in `.env.example` with placeholder values
- Never commit `.env` or `.env.local`
- [Framework-specific prefix, e.g. `NEXT_PUBLIC_` or `VITE_`, for client-exposed vars]

# Common Pitfalls

The API returns dates as Unix timestamps

# PR & Git Conventions

- Branch naming: `feat/`, `fix/`, `chore/`, `refactor/`
- Commit style: conventional commits (`feat: add login page`)
- Keep PRs focused — one concern per PR