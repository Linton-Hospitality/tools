# Ferncrest Tools

Free planning tools for people building a glampground: Ferncrest franchisees, prospects and independent owners. The site is tools.campferncrest.com, owned by Linton Hospitality, the company behind the Ferncrest brand.

## What's here

| Path | What it is |
|---|---|
| `index.html` | Landing page that links to each tool |
| `project-planner/index.html` | **Budget Planner.** Users enter their own cost for every line of a build budget, with ranges and cost drivers as guidance. It has a sticky total with a category breakdown, line statuses (not started, ballpark, vendor quote), Save a version, Compare budgets, a printable summary, Start over, and a feedback button |
| `proforma/index.html` | **Pro Forma.** A three-year projection with an Excel export. It has email sign-in, autosave, a franchise or independent switch, franchisee-only notes, and a feedback button. It can pull the budget total from the Budget Planner |
| `backend/` | Git-ignored. `budget-planner.gs` is the local copy of the Google Apps Script backend. It is never published |
| `CNAME`, favicons, `logo.png` | GitHub Pages setup and brand assets |

Each tool is one self-contained HTML file with inline CSS and JS and no build step. External scripts come from a CDN with a pinned version.

## How it runs

- **Hosting:** GitHub Pages from `main` in `Linton-Hospitality/tools`, which is a **public repo**. A push to `main` goes live in about a minute. Check with `gh api repos/Linton-Hospitality/tools/pages/builds/latest`.
- **Backend:** one Google Apps Script web app, called through the `ENDPOINT` constant in each page and bound to a private Google Sheet. Requests are POSTs with a JSON body and an `action` field:
  - Budget: `create`, `save`, `load`, `resend`
  - Pro forma: `pf_create`, `pf_save`, `pf_load`
  - Shared: `feedback`
- **Sheet tabs:** Budgets, Line items, All Budgets (a formula view), plus Feedback, Pro Formas and Franchisees, each created on first use.
- **No logins.** Each budget has a private link (`?b=<32 hex id>`) that is emailed to the owner. Anyone with a link can view and edit that budget. "Email me my link" resends every link for an email address. A pro forma link carries an id and a key (`?p=…&k=…`).
- **Browser storage:** `ferncrest-budget-v3` holds the current budget, `ferncrest-budgets-v1` the budgets on this device, `ferncrest-budget-bd` whether the breakdown is open, and `fc-proforma-v6` the pro forma.
- **Slack:** new budgets and feedback post to a Slack channel through an incoming webhook. The webhook URL lives only in Apps Script Script Properties as `SLACK_WEBHOOK_URL`. Never put it in this repo.

## Changing the backend

Claude cannot deploy Apps Script. Edit `backend/budget-planner.gs`, put the changed part on the clipboard, and tell Stephanie exactly what to replace. She then redeploys: Deploy, Manage deployments, pencil, New version, Deploy. The URL stays the same. A function that needs a new permission, like UrlFetchApp, has to be run once from the editor so she can approve it.

Keep `backend/budget-planner.gs` in sync with what is deployed. It is the only copy outside Google.

## Adding a budget line

1. Add the line to its category in `project-planner/index.html`, with a new id that is never reused.
2. Append the id to the **end** of `LINES` in the Apps Script. That array sets the column order in the Line items tab, so never reorder it.
3. Add a matching header column at the end of the Line items tab. Check that the tab has a free column first: a range past the grid edge makes saves fail.
4. Redeploy the script.

The planner's line names and the Sheet headers are separate. When you rename a line, update its header too.

## Testing

Never test against the live Sheet, because it is real customer data. Copy the page to the scratchpad, point `ENDPOINT` at a local mock (a small Python server that answers each action), or set it to `''` for local-only mode. Drive the copy in the built-in browser, and check phone width and the print view when the layout changes.

## Working with Stephanie

- She wants a summary and a go-ahead before anything goes live. Ask before every push, even small wording fixes.
- Copy is plain and direct. No em dashes. Guest- and franchisee-facing text uses the Ferncrest brand voice.
- Never make up prices or ranges. Ask for the number, and keep "Ferncrest pricing" separate from general market ranges.
- Explain backend steps for someone who doesn't write code: name every click.

## Open ideas

- Excel export of the budget, probably from the Pro Forma side.
- Deeper Budget to Pro Forma linking. Keep the budget data format stable.
- A dome build or assembly range. Right now the Delivery and setup line covers dome freight only, so the build cost needs a number from Stephanie.
- clasp, so Apps Script changes can be pushed without copy and paste.
