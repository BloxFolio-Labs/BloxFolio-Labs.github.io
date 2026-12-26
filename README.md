# BloxFolio — Interactive Roblox Creator & Studio Hub

**Built & Maintained by BloxFolio Labs**

BloxFolio is a public, zero-trust showcase and commission hub designed
for Roblox developers, scripters, UI designers, and studios to present
complete, production-ready systems (*Full Deliverables*).

## Core Features

- **Full-Deliverable Showcase:** Inspect complete Roblox systems with
  *What's Included* breakdowns, Roblox `Explorer` directory trees,
  and live Luau code snippets.

- **Smart Commission System:** Automated complexity and price estimator
  (starting at **150 R$**), 30% Marketplace tax calculator, and chat-free
  file delivery via tracking receipts (`TRK-XXXX`).

- **Zero-Trust Security:** Strict file whitelist (`.webp`, `.png`, `.jpg`,
  `.jpeg`, `.mp4`, `.webm`, `.luau`, `.lua`, `.md`), blocking raw binary
  files (`.rbxl`, `.rbxm`, `.zip`, `.svg`) from public uploads.

- **Role-Based Ecosystem:** Supports *Guest*, *Starter*, *Plus*,
  *Creator Pro*, *Studio Partner*, *Moderator*, and
  *Verified • BloxFolio Labs* badges.

## Backend Architecture

BloxFolio uses a serverless backend architecture powered by Supabase.

- **Database:** Supabase REST API (PostgREST) handles structured
  application data through the `bloxfolio_docs` table.

- **File Storage:** Supabase Storage REST API handles image uploads
  through the public `bloxfolio-works` bucket.

- **Native Fetch:** The frontend communicates directly with Supabase
  using the browser's built-in `fetch()` API without requiring
  `@supabase/supabase-js`.

- **Image Delivery:** Successfully uploaded images are displayed using
  their public Supabase Storage URLs. Base64 remains available as
  a fallback when Storage uploads fail.

## Live Website

Visit the public platform:

**[https://bloxfolio-labs.github.io/](https://bloxfolio-labs.github.io/)**

---

**BloxFolio Labs**
