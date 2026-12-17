# Prior Art — Developer Console Lists, Filters, States, Publishing and Component Docs

**Date:** 2026-12-17
**Status:** research findings — frozen history
**Sources accessed:** 2026-12-17 throughout

> This is external evidence gathered at a point in time, plus recommendations drawn from it. It is
> not a design and not current truth about UBB. The design belongs in the spec or ADR that cites it.

## What this had to answer

What do leading developer-facing consoles and published design systems do, and which of it should
the tenant console (`apps/ui`) adopt, for five things: cursor-paginated lists; filter and search
bars; error, empty, loading and no-permission states; declaring and publishing configuration; and
documenting a shared component.

**Fixed before this research, and not reopened:** cursor pagination with Previous / Next, page size
and URL-held state; no totals; a black, white and grey look with red for failure and small
green/amber on status badges; WCAG 2.2 AA; no dark mode; developers are the users; no billing,
pricing or spend logic changes; no Storybook site.

## Method, and how to read the evidence

Primary sources only: vendor API and product docs, published design systems, W3C and IETF
documents, public source, and GitHub's live public pages. No blogs or listicles.

| Grade | Meaning |
|---|---|
| **documented** | The source says it in its own words |
| **observed** | We fetched the live page and read the HTML |
| **repo** | Read from this repository at `d0c6089c` |
| **inferred** | Our reasoning from the above; always labelled |

No signed-in dashboard was opened. What Stripe, Cloudflare or LaunchDarkly consoles do is taken from
their documentation. See [Not verified](#not-verified).

## Headline findings

1. **A backward cursor is standard.** Stripe, GitHub, Relay, Shopify and JSON:API all express one;
   Google and Slack do not. Our envelope has only `next_cursor`, so Previous needs either an API
   addition or a client-side trail that a shared link does not carry. §1.1
2. **Changing a filter invalidates a cursor, and several APIs refuse the combination.** Ours accepts
   it silently, so the console has to drop the cursor itself. §1.3
3. **A bad cursor must never look like an empty list.** GitHub's commits page does exactly that
   today. §1.4
4. **Our API already sends a correlation id on every response and the console never shows it.** A
   cross-origin console could not read it either, because the header is not CORS-exposed. §3.2
5. **"Empty", "no matches", "no permission" and "failed" are four states.** Every system that covers
   the topic separates at least two; Primer names all of them plus loading. §3.1
6. **Publishing is a reviewed act with a visible difference; retiring is not deleting.** Our book
   publish API already returns the diff the pattern needs. §4

---

## 1. Cursor-paginated lists

### 1.1 How APIs express a backward cursor

| API | Forward | Backward | How the ends are signalled |
|---|---|---|---|
| [Stripe v1](https://docs.stripe.com/api/pagination) | `starting_after=<id>` | `ending_before=<id>`; the two are mutually exclusive | one `has_more` |
| [Stripe v2](https://docs.stripe.com/api-v2-overview#list-pagination) | `next_page_url` | `previous_page_url` | each is `null` at its end |
| [GitHub GraphQL](https://docs.github.com/en/graphql/guides/using-pagination-in-the-graphql-api) | `first` + `after` | `last` + `before` | `hasNextPage`, `hasPreviousPage`, `startCursor`, `endCursor` |
| [GitHub REST](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api) | `Link: rel="next"` | `Link: rel="prev"` | the link is absent |
| [Shopify REST (legacy)](https://shopify.dev/docs/api/admin-rest/usage/pagination) | `Link` with opaque `page_info` | same parameter, `rel=previous` | the link is absent |
| [Shopify GraphQL](https://shopify.dev/docs/api/usage/pagination-graphql) | `first` + `after` | `last` + `before` | as GitHub GraphQL |
| [JSON:API cursor profile](https://jsonapi.org/profiles/ethanresnick/cursor-pagination/) | `page[after]` | `page[before]` | `links.prev` / `links.next`, `null` at the end |
| [Google AIP-158](https://google.aip.dev/158) | `page_token` | none defined | empty `next_page_token` |
| [Slack](https://docs.slack.dev/apis/web-api/pagination/) | `cursor` | none described | empty, null or missing `next_cursor` |

So there are two styles: **two named parameters** (Stripe v1, GitHub, JSON:API) or **one opaque
token that carries its own direction**, returned as a separate previous and next value (Stripe v2,
Shopify REST).

Rules that matter when building one:

- **Order must not flip.** Relay: the ordering "should not be reversed when using `last`/`before`";
  the edge closest to the cursor comes last
  ([spec](https://relay.dev/graphql/connections.htm)). JSON:API says the same of its last item.
- **The "other" direction is expensive to answer, and may be approximated.** JSON:API lets a server
  return a link that turns out to lead to an empty page; Relay lets `hasPreviousPage` be `false`
  when it cannot be found cheaply (same two links).
- **A unique tie-breaker is required** for a stable order
  ([JSON:API](https://jsonapi.org/profiles/ethanresnick/cursor-pagination/)). Ours has one:
  `(time_field, id)` (**repo**, `ubb-platform/core/pagination.py`).
- **Cursors are opaque.** AIP-158 says they must not be user-parseable and warns that base-64 alone
  "is not a sufficient obfuscation mechanism". Ours is base-64 JSON (**repo**). The console must
  treat it as opaque whatever its encoding.

**For us (inferred).** Adding a nullable `prev_cursor` beside `next_cursor`, with the direction
inside the opaque token, keeps the single `cursor` parameter and is additive. It matches Stripe v2
and Shopify REST. `has_more` should keep meaning "more after this page in display order" in both
directions; a single flag that changes meaning with direction is the trap in the Stripe v1 shape.
The cursor payload already carries a version field (`"v": 1`), which leaves room for this.

### 1.2 The control

- **Previous / Next without page numbers is a supported form.** Primer documents "Previous and next
  links only" ([Pagination](https://primer.style/product/components/pagination/)). PatternFly has an
  "indeterminate" form for an unknown total that keeps the page-size selector
  ([Pagination](https://www.patternfly.org/components/pagination/design-guidelines/)). Cloudscape
  has "open end" for an API that "does not return the total number of items"
  ([Pagination](https://cloudscape.design/components/pagination/index.html.md)).
- **Placement is below the table.** Carbon: "Do not stack the pagination component above the data
  table" ([Pagination](https://www.carbondesignsystem.com/building-blocks/core/components/pagination/guidelines)).
  PatternFly wants it above and below.
- **At an end, disable that button.** Archived Polaris says to
  ([source](https://github.com/Shopify/polaris/blob/main/polaris.shopify.com/content/components/navigation/pagination.mdx));
  Cloudscape makes the arrow "inactive". The ARIA Authoring Practices use this very case as one where
  native `disabled` is fine, because users can infer Previous from Next
  ([Keyboard interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)).
- **Real links, on GitHub.** The [commits page](https://github.com/primer/react/commits/main/)
  renders `<nav aria-label="Pagination">` around `<a rel="prev">` / `<a rel="next">`, with
  `?after=…` and `?before=…` in the address (**observed**). Back, open-in-new-tab and copy-link all
  follow from that (**inferred**).
- **Name the landmark** when a page has more than one, and leave the word "navigation" out of the
  name ([Landmarks](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/)). Label the buttons
  "Previous page" and "Next page", not "left" and "right" (Cloudscape, above).
- **Single page:** GOV.UK says "Do not show pagination if there's only one page of content"
  ([Pagination](https://design-system.service.gov.uk/components/pagination/)). Cloudscape says
  enabled features should persist when the number of items changes
  ([Table](https://cloudscape.design/components/table/index.html.md)).
- **Previous / Next over "load more".** Cloudscape: "Don't use progressive loading when pagination
  will work" (Table, above). This supports the decision already taken.

**Page size.** Defaults and caps: Stripe 10 / 100; Shopify REST 50 / 250; AIP-158's example 50 /
1000; GitHub REST caps most endpoints at 100. Primer says "20 rows is a good place to start" but
that no single size suits every table
([DataTable](https://primer.style/product/components/data-table/guidelines/)). Ours is 50 / 100
(**repo**). Offering 25, 50 and 100 fits inside that; the exact steps are our choice, not a sourced
rule.

**While a page loads**, TanStack Query's own guide keeps the old rows with `keepPreviousData` and
disables Next while `isPlaceholderData` is true
([Paginated queries](https://github.com/TanStack/query/blob/main/docs/framework/react/guides/paginated-queries.md)).
Its sample keeps the page in component state, which we should not copy: ours lives in the URL.

### 1.3 What the URL holds, and what changes it

- Cloudscape: update the URL on every filter change; optionally include page size and visible
  columns; treat the URL as "the single source of truth"; validate what is read and discard invalid
  parts; never put sensitive data in it; do not do this when several filtered tables share a page
  ([Filter persistence](https://cloudscape.design/patterns/general/filter-patterns/filter-persistence-in-collection-views/index.html.md)).
  It does not mention the page position.
- Stripe: search terms are in the URL, so a search can be bookmarked or shared
  ([Dashboard search](https://docs.stripe.com/dashboard/search)).
- GitHub puts the cursor itself in the URL (**observed**, above).
- TanStack Router: search params come from "a user-facing raw-text input", so validate them and give
  sensible fallbacks
  ([Search params](https://github.com/TanStack/router/blob/main/docs/router/guide/search-params.md)).
  The events ledger already does this with zod `.catch` (**repo**,
  `apps/ui/src/features/events/lib/search.ts`).

**When filters or sort change, the cursor is dead.** AIP-158: all other arguments must match, and if
they differ the API should return `INVALID_ARGUMENT`. Shopify REST: a request with `page_info`
accepts only `limit` beside it. Stripe v2: "You can't change list filters after the first request."
(Links in §1.1.) **Our cursor encodes only a time and an id** (**repo**), so old cursor + new filter
returns a page from the middle of the new list with no error. The console must remove the cursor
whenever a filter or sort changes.

**Page size is the exception at the API.** AIP-158 says a service "must honor the new page size"
mid-list, and Shopify shows the same. No source says what the *screen* should do. Returning to the
first page gives one rule: changing anything except the cursor clears the cursor (**inferred**).

**Selection**, if a list ever has it, resets on page, sort, filter and page-size change (Cloudscape
Table).

### 1.4 Stale and invalid cursors

| Source | Position |
|---|---|
| [Slack](https://docs.slack.dev/apis/web-api/pagination/) | Cursors expire; "do not persist cursors for hours or days"; `invalid_cursor` error |
| [AIP-158](https://google.aip.dev/158) | May expire; three days is "a good rule of thumb" |
| [Shopify REST](https://shopify.dev/docs/api/admin-rest/usage/pagination) | Link URLs are temporary; do not save them |
| [JSON:API](https://jsonapi.org/profiles/ethanresnick/cursor-pagination/) | A cursor can outlive its row; invalid cursor is a 400 |
| [GOV.UK](https://design-system.service.gov.uk/components/pagination/) | "Redirect users to the first page if they enter a URL of a page that no longer exists" |

**The failure to avoid (observed):**
[`/commits/main?after=garbage`](https://github.com/primer/react/commits/main?after=garbage) returns
HTTP 200 and "No commits history. There isn't any commit history to show here" for a repository that
has many pages of them.

**Ours:** the cursor is a keyset position with no stored state, so it does not expire, and a bad one
is a 400 `invalid_cursor` (**repo**). A cursor in a URL is therefore safe to bookmark. Two repo
details to fix when this is built:

- `CODE_MESSAGES.invalid_cursor` says the reference "has expired", which is not what happened.
- That friendly text is not shown when the API sends a `detail`: `problemMessage` prefers `detail`,
  and `paginate()` puts the raw decoder error there.

**Data moves between pages.** Pagination "doesn't take a snapshot of the list"
([Shopify GraphQL](https://shopify.dev/docs/api/usage/pagination-graphql)), and sorting by a value
that can change may skip or repeat rows. Going back on a newest-first list may reveal newer rows, so
"Previous" from page 2 is not guaranteed to be the page the user left (**inferred**).

---

## 2. Filter and search bars

**Choosing the control.** Cloudscape offers three: text filter for a known string; select filters
for one or two properties; property filter (tokens with operators) for complex resources
([Filtering patterns](https://cloudscape.design/patterns/general/filter-patterns/index.html.md)).
Archived Polaris says promote "no more than 2 or 3" filters
([IndexFilters](https://github.com/Shopify/polaris/blob/main/polaris.shopify.com/content/components/selection-and-input/index-filters.mdx)).
Our list endpoints take at most seven filters, and usually none, and no general
operators (**repo**, `openapi/v1.json`). A query language like Stripe's `status:canceled`
([search](https://docs.stripe.com/dashboard/search)) would promise more than the API supports
(**inferred**).

**Filter the whole collection, never just the loaded page** — Cloudscape says it outright
([Property filter](https://cloudscape.design/components/property-filter/index.html.md)). If an
endpoint has no such parameter, the console should not offer the filter.

**When to apply.** Carbon: instant when one selection is expected; a batch "Apply filters" button
for several choices or slow data
([Filtering](https://www.carbondesignsystem.com/building-blocks/core/patterns/filtering)).
PatternFly: for text, prefer submit-on-Enter when querying on every keystroke is a performance worry
([Filters](https://www.patternfly.org/patterns/filters/design-guidelines/)).

**Showing what is applied.**

- Cloudscape: one token per filter, each editable and removable, plus "Clear filters".
- PatternFly: use labels when the control does not show its value or has several; "Don't use filter
  labels when the current settings of the controls are sufficient".
- Carbon: if filters are hidden in a menu or drawer, show at least the count and a way to clear
  without reopening it.
- Cloudscape and Carbon both require one action that clears everything.

**Combining.** PatternFly: OR inside a category, AND between categories. Cloudscape defaults to AND.

**Tell assistive technology.** Primer: announce the outcome through a `role="status"` element that is
always in the page ([Loading](https://primer.style/product/ui-patterns/loading/)). WCAG's own
examples of status messages include "18 results returned" and "No results returned"
([4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)). With no totals we can
only say what is true: "50 events shown, more available" (**inferred** wording).

**Sorting**, where offered: a `button` inside the header and `aria-sort` on the sorted column only
([APG sortable table](https://www.w3.org/WAI/ARIA/apg/patterns/table/examples/sortable-table/)). Our
lists are fixed newest-first (**repo**), so no header should look sortable.

---

## 3. Error, empty, loading and no-permission states

### 3.1 Which state is it?

Primer's requirement, written for its CLI but general in sense: "An empty result must be
distinguishable from a loading state, filtered result, permission problem, and failure"
([CLI accessibility](https://primer.style/accessibility/foundations/cli-accessibility/)).

| State | What sources say | Action |
|---|---|---|
| **Nothing yet** | Name what is missing; PatternFly: "No service accounts yet", not "none have been found" | Create, or a docs link |
| **No matches** | Cloudscape: separate "zero results" state titled "No matches" | "Clear filter" |
| **No permission** | PatternFly: say what is needed ("Access permissions needed", not "Access denied") and who can grant it. Carbon: suggest how to request access | A way back |
| **Failed** | Primer: "If we know a user created something, don't show a generic 'empty state'" | Retry when useful |
| **Loading** | Skeleton rows matching the columns | none |

Links: [PatternFly](https://www.patternfly.org/components/empty-state/design-guidelines/) ·
[Cloudscape](https://cloudscape.design/patterns/general/empty-states/index.html.md) ·
[Carbon](https://www.carbondesignsystem.com/building-blocks/core/patterns/empty-states) ·
[Primer degraded](https://primer.style/product/ui-patterns/degraded-experiences/).

There is a fifth case for us: an **empty later page** (rows gone since the cursor was made). It
should offer "Back to first page", not claim that nothing exists (**inferred** from §1.4).

### 3.2 Errors, request ids and retry

**Request ids.**

- Stripe returns `Request-Id` on every request and asks for it in support contacts
  ([Request IDs](https://docs.stripe.com/api/request_ids)); its error object also has
  `request_log_url` ([Errors](https://docs.stripe.com/api/errors)).
- AWS S3: you "must provide the request IDs" when contacting support
  ([Request IDs](https://docs.aws.amazon.com/AmazonS3/latest/developerguide/get-request-ids.html)).
- GitHub sends `X-GitHub-Request-Id` and lists it in `Access-Control-Expose-Headers`
  (**observed** on `api.github.com`).
- RFC 9457 gives `instance`, a URI for "the specific occurrence of the problem", and allows
  extension members ([§3.1.5](https://www.rfc-editor.org/rfc/rfc9457#section-3.1.5)). It does not
  define a request id.

**Ours (repo).** `CorrelationIdMiddleware` sets `X-Correlation-ID` on responses, and the same id is
available to logs, the event outbox and the audit ledger. `toApiProblem` never reads it.
`config/settings.py` sets no `CORS_EXPOSE_HEADERS`, and browsers hide unlisted headers from
cross-origin script ([Fetch](https://fetch.spec.whatwg.org/#http-access-control-expose-headers)), so
a console on another origin gets `null`. Showing the id needs one server setting and one field on
`ApiProblem`. A network failure has no response and therefore no id.

**Wording.** Sources split on technical detail (see [Disagreements](#where-sources-disagree)).
Cloudscape fits a developer audience best: plain primary message, codes and details included when
they help, extra detail in an expandable section, and no claim that the team "has been informed"
unless it has ([Error messages](https://cloudscape.design/patterns/general/errors/error-messages/index.html.md)).

**Where it goes.** Next to what failed, with section-level failure leaving the rest of the page
usable (same page). Primer says to show an error page only when the page's primary content is gone,
and to limit a page to about five outage messages
([Degraded experiences](https://primer.style/product/ui-patterns/degraded-experiences/)).

**When to offer retry.**

- Stripe: `GET` is safe to retry. A `500` on a write is *indeterminate*: retry only with the same
  idempotency key, or look up what happened first
  ([Low-level errors](https://docs.stripe.com/error-low-level)).
- GitHub: after a rate limit, wait for `Retry-After`
  ([Best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)).
- So (**inferred**): retry on reads for network errors, 5xx and 429 (after the wait). Not on 403,
  404 or validation errors, where the same request fails again. A failed write keeps the form and
  its values and reuses its idempotency key.

`ErrorCard` already hides retry for `forbidden` and `feature_not_enabled`, but still offers it for
`not_found` and validation errors (**repo**).

### 3.3 Loading

- Skeletons over spinners for tables ([Cloudscape](https://cloudscape.design/patterns/general/loading-and-refreshing/index.html.md),
  Primer, [Carbon](https://www.carbondesignsystem.com/building-blocks/core/patterns/loading)). This
  matches the existing console rule.
- Primer: show nothing under one second, because a flash makes the product feel slower; one
  announcement per group of skeletons, not one each
  ([Loading](https://primer.style/product/ui-patterns/loading/)).
- Keep existing rows visible while refreshing (Cloudscape).
- A loading button stays focusable: `aria-disabled="true"`, not `disabled`, plus a polite live
  message ([Primer Button accessibility](https://primer.style/product/components/button/accessibility/)).

### 3.4 No permission

- **Page or section:** explain, as in §3.1. Google's AIP-211 wants 403 with a message that does not
  confirm the resource exists ([AIP-211](https://google.aip.dev/211)); GitHub returns 404 for some
  private resources (Best practices, above). So the console cannot always tell "missing" from "not
  yours", and not-found copy should not insist the thing was deleted. Ours says "no longer exists"
  (**repo**).
- **Control:** sources disagree; see below.
- **If a disabled control is explained**, the reason must be reachable. Our `DisabledHint` puts
  `aria-label` on a focusable `<span>`, which
  [HTML-AAM](https://www.w3.org/TR/html-aam-1.0/) maps to the `generic` role. ARIA 1.2 lists `generic` among roles that
  [cannot be named](https://www.w3.org/TR/wai-aria-1.2/#namefromprohibited), so that label may be
  ignored. This needs a screen-reader test; we did not run one.

### 3.5 WCAG 2.2 AA points that bind here

All from [WCAG 2.2](https://www.w3.org/TR/WCAG22/): status messages exposed without moving focus
(4.1.3); colour never the only signal (1.4.1); targets at least 24 by 24 CSS px or suitably spaced
(2.5.8); same function, same name everywhere (3.2.4); errors described in text (3.3.1); and 3.3.4
for publishing, in §4.

---

## 4. Declaring and publishing configuration

| Product | Draft | Publish | Afterwards |
|---|---|---|---|
| [Google Tag Manager](https://support.google.com/tagmanager/answer/6107163) | Workspace changes, inert until published | "Submit" opens a list of changes with per-item differences, plus a version name and description | Every publish is a version; history shows when and by whom; an old version can be republished |
| [Cloudflare Workers](https://developers.cloudflare.com/workers/versions-and-deployments/) | A version, uploaded | A separate deployment chooses which version is live | Versions record who, when and from where; rollback |
| [Stripe invoices](https://docs.stripe.com/invoicing/overview) | Editable and deletable | "Finalize" locks most details | Cannot be deleted; void instead |
| [Stripe prices](https://docs.stripe.com/products-prices/manage-prices) | none | none | Amount cannot change in the API: create a new price, make the old one inactive. Archived prices keep serving existing subscriptions. Only never-used prices can be deleted |
| [LaunchDarkly](https://launchdarkly.com/docs/home/flags/archive) | Pending change with optional [approval](https://launchdarkly.com/docs/home/releases/approvals) | Apply | Archive runs checks: active dependents **block**, other checks **warn**; a restore is available |
| [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository) | `Disabled`, or `Evaluate` to test without enforcing | `Active` takes effect immediately | — |

What they share:

1. **Say what is live and what is not.** A draft affects nothing until published.
2. **Show the difference before publishing.** Primer generalises it: "Preview what else an edit will
   affect before someone confirms it" ([Edit](https://primer.style/product/scenario-patterns/edit/)).
3. **Published things are not edited or deleted.** They are superseded, and history stays readable.
4. **Retire means "no new use"**, with existing use stated explicitly.
5. **State is not a field you edit.** AIP-216: use a transition method such as `:publish`, not a
   writable status ([AIP-216](https://google.aip.dev/216)). So show a status badge and a verb button,
   not a status dropdown (**inferred**).

**Confirmation.** Match friction to damage: type-to-confirm only for irreversible, wide impact; a
simple dialog for single resources; none for reversible actions; label the button with the verb,
never "Yes", "OK" or "Confirm" ([Primer Delete](https://primer.style/product/scenario-patterns/delete/)).
Our `ConfirmDialog` defaults its label to "Confirm" (**repo**). Confirmation prompts are the APG's
example for `role="alertdialog"`
([APG](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/)).

**WCAG 3.3.4 (AA)** covers pages that cause financial transactions or modify or delete
user-controllable data, and needs one of: reversible, checked, or confirmed after review
([Understanding](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html)).
It explicitly does not ask for a confirmation on every save. Treating a price publish as in scope is
our cautious reading.

**Forms.** Keep the save button enabled and explain on submit; warn before losing unsaved changes
([Primer Saving](https://primer.style/product/ui-patterns/saving/)).

**How this maps to our API (repo, `openapi/v1.json` and `apps/platform/CONTEXT.md`).** Nothing here
needs a logic change:

- A **book publish** is declared as a draft with a diff, then published or discarded. A published one
  cannot be withdrawn; a further publish undoes it. The dialog should therefore say "to undo this,
  publish another change", not offer Undo. `effective_at` may be in the future, so "Published,
  takes effect on 1 March" differs from "Live".
- A draft can be refused at publish because the book moved on
  (`effective_at_before_scheduled_boundary`). The recovery is to discard and redeclare; say so.
- An **Event Type** returns to draft *in place* when edited, while production keeps using the last
  published revision. A bare "Draft" badge would mislead. "Draft" with `published_revision` at zero
  and "Published, with unpublished changes" otherwise are two different things to show (**inferred**
  from those fields).
- `publication_blockers` arrives on the read, so the reasons can be listed before the user tries.

---

## 5. Documenting a shared component

| System | Structure |
|---|---|
| [Primer Button](https://primer.style/product/components/button/) | Overview with examples and props · [Guidelines](https://primer.style/product/components/button/guidelines/) (anatomy, do / don't) · [Accessibility](https://primer.style/product/components/button/accessibility/) split into *built-in features*, *implementation requirements* and *how to test* |
| [Carbon Button](https://www.carbondesignsystem.com/building-blocks/core/components/button/accessibility) | Keyboard, labelling, development considerations, and a test status for default state, advanced states, keyboard and screen reader |
| [Cloudscape Property filter](https://cloudscape.design/components/property-filter/index.html.md) | Development and testing guidance, Do / Don't, features and states, writing, accessibility; plus Markdown and JSON forms |

**Docs can live as data beside the code.** Primer keeps a `Component.docs.json` next to each
component. Its
[schema](https://github.com/primer/react/blob/main/packages/react/script/components-json/component.schema.json)
requires `id`, `name`, `status`, `a11yReviewed`, `stories`, `importPath` and `props`; a prop
requires a name and type, and can have a default, a description and a deprecated flag.

Useful habits:

- **Separate what the component guarantees from what the caller must do** (Primer). This is the most
  valuable of these for us: an icon-only button needs a name that only the caller can give.
- **Say when not to use it, and what to use instead** (Primer DataTable, Carbon Pagination).
- **State each variant's meaning, not its look.** Primer: primary is "Highest-priority action; use
  sparingly".
- **Be honest about test status.** Carbon separates automated from manual screen-reader testing.

**For us (inferred).** With no Storybook, put a short doc comment above the component, in fixed
order: *purpose · when not to use · variants · states · component guarantees · caller must · tests*.
Let the TypeScript props be the prop table, with a comment only where the type does not say enough.
`DisabledHint`, `ConfirmDialog` and `CursorListResult` already do parts of this (**repo**). No source
prescribes this exact form; it is Primer's content without its site.

---

## Where sources disagree

| Topic | One side | Other side | Suggested for us |
|---|---|---|---|
| Action the user may not perform | Primer: hide it ([Links and buttons](https://primer.style/accessibility/design-guidance/links-and-buttons/)) | Cloudscape: lack of permission is an example of a reason to show on a disabled control, but hide it if the user has no way to enable it ([Disabled states](https://cloudscape.design/patterns/general/disabled-and-read-only-states/index.html.md)) | Show disabled with a reason when an admin could grant it and the action is central to the page; hide it otherwise |
| Empty-state component for errors | Cloudscape: "Don't use empty states for errors" | Primer, Carbon, PatternFly: a blank slate with an alert icon is right for large areas | Keep `ErrorCard` separate from `EmptyState` |
| Codes in error text | Carbon quotes "no codes"; Primer only when relevant; PatternFly keeps them out of the heading | Cloudscape: include codes and details when they help | Plain heading; `code` and request id in small secondary text |
| Empty table cell | Primer: leave blank, never "-" | Cloudscape: hyphen | Keep the console's "—", which already carries meaning for economic states, and give it accessible text |
| Table headers when empty | Carbon: replace the whole table | Cloudscape: keep filtering and pagination controls when nothing matches | No data: replace the table. No matches: keep the filter bar |
| Filter label text | Polaris (archived): "Fulfilled", without the property | Cloudscape: property, then value | Property and value; our values are often ids |
| Page size over the maximum | Coerce (AIP-158, GitHub) | 400 (JSON:API) | Already clamps; leave it |
| Success messages | Primer recommends against toasts ([Notifications](https://primer.style/accessibility/patterns/accessible-notifications-and-messages/)) | Cloudscape: flash messages that stay until dismissed ([Flashbar](https://cloudscape.design/components/flashbar/index.html.md)) | Both reject auto-dismissing; never put an error or request id in something that disappears |
| Cursor lifetime | Slack, AIP-158, Shopify: short-lived | Stripe v1: an object id | Ours does not expire; a URL cursor is fine |

---

## Not verified

- **Signed-in dashboards.** Not opened. In particular, whether Stripe's dashboard lists keep a
  cursor in the URL, and what they do on a filter change, is unknown.
- **Contentful** (draft / published / changed) returned HTTP 429 to us, so it is not cited.
- **Current Shopify Polaris.** `polaris-react` is
  [archived and unmaintained](https://github.com/Shopify/polaris); its guidance is cited as
  historical. We found no equivalent filter or pagination guidance on the page its old addresses now
  redirect to.
- **Primer's filter pattern and component-lifecycle pages.** The addresses tried lead to the home
  page. Only DataTable and loading guidance covers filtering here.
- **Deployment origin.** We did not check whether the production console and API share an origin. If
  they do, the CORS point in §3.2 does not apply.
- **`DisabledHint` with a screen reader**, and whether its label is ignored in practice.
- **Public documentation changes.** All quotations are as read on the access date.

---

## Recommended rules

Confidence: **high** = several primary sources agree, or a standard requires it; **medium** = one
strong source, or agreement with an adaptation; **low** = our judgement where sources are silent or
split.

| # | Rule | Source | Confidence |
|---|---|---|---|
| 1 | Add a nullable `prev_cursor` to the envelope, with direction inside the opaque token. Rows keep the same order both ways; `has_more` keeps its meaning. | Stripe v2, Shopify REST, JSON:API, Relay (§1.1) | High that a backward cursor is needed; medium on this shape |
| 2 | Below the table: a named `nav` with "Previous page" and "Next page" as real links, the unavailable one disabled, and a page-size choice up to 100. No page numbers or totals. | Primer, PatternFly, APG, GitHub (§1.2) | High |
| 3 | The URL holds filters, page size and cursor, validated on read. Any change except the cursor clears the cursor. | Cloudscape, AIP-158, Shopify, Stripe v2 (§1.3) | High; low for page size |
| 4 | An invalid cursor returns the user to the first page with filters kept and a short notice. Never an empty state. | GOV.UK; GitHub as the counter-example (§1.4) | High |
| 5 | Offer only filters the API applies to the whole list. Show applied filters whenever the control does not, each removable, with one "Clear filters". Announce the outcome in a `role="status"` element. | Cloudscape, PatternFly, Carbon, WCAG 4.1.3 (§2) | High |
| 6 | Keep five states distinct: loading, nothing yet, no matches, no permission, failed. Each says what happened and gives one next step. | Primer, PatternFly, Cloudscape, Carbon (§3.1) | High |
| 7 | Every API failure shows a plain message plus a copyable request id; expose `X-Correlation-ID` through CORS. | Stripe, AWS, GitHub, Cloudscape (§3.2) | High |
| 8 | Offer retry for failed reads that may succeed (network, 5xx, 429 after its wait), not for 403, 404 or validation. Failed writes keep their input and idempotency key. | Stripe, GitHub (§3.2) | Medium |
| 9 | Publishing: show the diff and when it takes effect, confirm with the verb, and separate "draft" from "live with unpublished changes". Retire, never delete, and say what keeps working. | Tag Manager, Stripe, LaunchDarkly, Primer, WCAG 3.3.4 (§4) | High; medium for the badge wording |
| 10 | Each shared component carries a fixed doc comment: purpose, when not to use, variants, states, what it guarantees, what the caller must do, tests. | Primer, Carbon, Cloudscape (§5) | High on content; low on the format |
