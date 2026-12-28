# ASP Chef code guide

## Tracing an answer set through the interface

Start with the page in [SvelteKit routes](../src/routes/) and follow its imports into [shared code](../src/lib/). For layout issues, compare [application styles](../src/app.css) with [Bulma styles](../src/bulma.css) before changing a shared rule.

## Suggested check

Use a small answer set with a known result. Compare the output before and after the change, then repeat with empty input. Look in [tests](../tests/) for existing cases and [Playwright configuration](../playwright.config.ts) for browser settings.
