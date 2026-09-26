---
name: site-forms
description: Use when adding or editing a managed form on a DCS customer site — `<DcsForm>` wiring, the site↔portal↔provision 3-way schema sync, form-field normalization, and the visual-editor managed-form affordance. Trigger for contact/intake/questionnaire forms or form submission issues.
metadata:
  docKind: skill
  docClass: guidance
  title: Site Forms
  status: Active
  owner: Nathan Duff
  created: 2026-05-31
  lastVerified: 2026-07-01
  stalenessSLA: 90
  relatedDocs:
    - .github/skills/site-content-editing/SKILL.md
    - .github/instructions/site-submodules.instructions.md
  codeRefs:
    - packages/site-forms/src/schema/form-definition.schema.json
    - packages/cms/src/editor/editorBridge.ts
    - cli/provision/kept/PortalSiteForms.json
  updateTriggers:
    - Form schema or 3-way sync contract changes
    - Submission pipeline or spam-gate behavior changes
    - DcsForm API-base routing changes
---
<!-- Delivered from the dcs-again monorepo by cli/ai-guidance/sync-site-guidance.ps1. Do not edit here; edit the canonical source in dcs-again/.github and re-run the sync. -->

# Site Forms

DCS manages customer site forms end-to-end so every submission lands in one portal inbox. Never wire a site form to a third-party provider (Formspree, Netlify Forms, etc.) — submissions must reach the DCS portal.

## The `<DcsForm>` Consumer

Render the managed form from `@duffcloudservices/site-forms`:

```html
<DcsForm form-id="contact" :site-slug="<slug>" :api-base="apiBase" :forms-modules="formsModules" />
```

It posts to `POST {apiBase}/sites/<slug>/forms/<formId>/submissions` and surfaces in the portal Contact Inboxes view.

## API Base Routing (CRITICAL)

- `<DcsForm>` must POST to the ABSOLUTE app-API host `https://api.duffcloudservices.com/api/v1` (customer origins are CORS-allow-listed). Same-origin bases 405: a customer apex only Front-Door-routes `/api/v1/content|pages/*` to the content CA — `/api/v1/sites/{slug}/*` falls through to the SWA.
- Trap: `site-deploy.yml` historically wrote OLD env names (`VITE_API_BASE_URL`/`VITE_SITE_SLUG`) while `<DcsForm>` reads `VITE_DCS_PUBLIC_API`/`VITE_DCS_SITE_SLUG` → the classic empty-slug `/sites//forms/...` 405. Fix pattern: pass explicit `:site-slug` / `:api-base` props from a resolver (kept's `getFormsApiBase()`); don't trust env plumbing.
- Diagnostic: `curl https://<apex>/api/v1/version` returning SPA HTML proves the app API is not same-origin on that host.

## Submission Testing Traps

- The contact pipeline (formKind `contact`/`revenue-contractor`) requires `message` ≥ 10 chars even if the form marks it optional — a blank or short message 500s the submit.
- The spam gate (deterministic obvious-junk check + AI screen over NON-PHI fields) soft-accepts flagged submissions with `202 {"status":"ok"}` and does NOT store them — a swallowed test submission looks like success. To verify the storage path, use genuine-looking data and require `id` + `contactMessageId` in the response.
- Prefer a single `name` field with `role: contact-name`; the server composes split first/last name fields, but a fully name-less mapping 500s the whole submit.
- Never mark fields `phi: true` on non-medical sites — PHI flags drop the field from the spam screen and pull submissions into medical redaction paths.

## Three-Way Schema Sync (all must agree)

A form only flows submissions when these three stay in sync:

1. **`.dcs/forms/<formId>.yaml`** — site-side schema (validated against `contracts/dist/form-definition.schema.json`).
2. **`cli/provision/<slug>/PortalSiteForms.json`** (in the DCS monorepo) — the same schema serialized as `SchemaJSON`.
3. **`cli/provision/<slug>/PortalSites.json`** (in the DCS monorepo) — `Features` must include the form's feature flag (e.g. `contactForm`).

Author the form in the portal Form Manager (through `https://localhost:4000`, not raw Vite), then snapshot the canonical YAML into the site repo.

## Form-Field Normalization (portal field editor)

When a field's `type` changes, normalize the `PortalFormField` payload: seed/drop `options`, set `html` ownership, `validation.accept`, the `defaultValue` shape, and clear layout-only stale props. Keep the nested detail-sheet index in sync on reorder/remove/add. Rename a field id through the store action (kebab-case, dedupe, and repair `steps[].fieldIds` + any `visibleIf.fieldId`).

## Visual-Editor Managed-Form Affordance

The managed surface is marked with `[data-form-key]`. The "edit this form" affordance lives in the shared `editorBridge.ts` and emits a `dcs:managed-form-click` event; portal forwarding stays thin, and every entry point (preview, toolbar, context menu) converges on one destination. This is the same first-party pattern as managed reviews (`data-dcs-reviews`) — runtime markers → shared bridge → one portal workflow → durable truth (the portal record, not the preview DOM).

## Validation

- A PHI-flagged form must NOT log submission values through `internal/logging` — assert via grep before shipping.
- Submit one real submission against the preview slot; confirm a `PortalSiteFormSubmissions` row, the portal notification, and the site-owner email all fire.
- The captcha token must be non-empty in the submission payload.

