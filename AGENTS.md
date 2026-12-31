# PRC Print Engine (`@prc/print-engine`)

This plugin serves a paged print view of a post at `/print` and makes PDFs of posts and report packages through a Firebase render service. Logged-in WordPress users open the print view, and other plugins register print markup for their blocks.

## Code map

- Bootstrap: `prc-print-engine.php` loads `includes/class-bootstrap.php`. `client-mu-plugins/plugin-loader.php` loads the plugin on the primary site only.
- PHP: `includes/`. JavaScript: `src/`. `src/view.js` runs Paged.js on the print page. `src/index.js` holds the editor controls.
- REST (`prc-print-engine/v1`): `includes/class-rest-api.php`.
- Depends on: prc-shared (signed URLs and the `prc_platform_async_on_publish` and `prc_platform_async_on_update` actions), prc-firebase, `client-mu-plugins/firebase-render.php` (render endpoints) and `pagedjs`. prc-report-package, prc-staff-bylines and prc-schema-seo are optional.
- Used by: prc-chart-builder, prc-block-library, prc-report-package and the render service in `firebase/functions-render/`.

## Rules: do not break

- Before you serve print HTML, call both `Print_Engine::can_serve_print_for_post()` and `Print_Access::request_may_access_print()` (`includes/class-print-access.php`). The first checks if this post can print. The second checks that the visitor is logged in or has a signed ticket.
- Keep `nocache_headers()` for ticketed requests in `includes/class-print-engine.php`. These requests are anonymous, so a cached copy can reach the public.
- In `includes/class-rewrite-rules.php`, a ticketed `?pdf=true` request must render in place. A redirect to `/print` drops the ticket and the PDF job gets a 404.
- `src/view.js` must set `document.body.dataset.printReady`, also when Paged.js fails. `firebase/functions-render/src/browser.ts` waits for it before it makes the PDF. Do not open an alert, because it blocks the render.
- `includes/class-print-engine.php` runs print callbacks in `pre_render_block`, before the block renders. The callback gets an empty string as its content, so build the markup from the block attributes and inner blocks. Register it on `prc_print_engine_register_block_callbacks`.
- `src/view.js` passes to Paged.js only the inline styles whose ID starts with `prc-print-engine`, and it removes their `@media print` rules. Give toolbar and page chrome styles a different ID prefix.
- `includes/class-pdf-export.php` stores one PDF for a report package, on the parent post. A chapter edit clears the parent's hash. If you add content to the print page, add it to `compute_content_hash()`, or the old PDF stays.

## Test

- PHP: `npm run test:php -- prc-print-engine` (needs a WordPress test install and database)
- JS unit: `npm run test -w @prc/print-engine`
- JS unit (Node): `node --test tests/prc-print-engine/unit/*.test.mjs`
- E2E (dev-env must run): `npx playwright test tests/prc-print-engine/e2e`
- Build: `npx turbo build --filter=@prc/print-engine`
- Add a changeset (`npx changeset`) when you change source files.

## Docs

- Developer docs: `docs/plugins/prc-print-engine/`
- User guide: https://docs.pewresearch.org/plugins/prc-print-engine/user-guide/ (`docs/plugins/prc-print-engine/user-guide.md`)
