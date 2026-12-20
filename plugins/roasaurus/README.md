# ROASaurus plugin

Connects your coding agent to the ROASaurus MCP server and adds 22 skills, 22 commands and an analyst agent for webshop
profit, ads, customers, products, search and tracking.

- MCP server: `https://app.roasaurus.com/mcp` (streamable HTTP, OAuth 2.1 with dynamic client registration). This is
  the only network endpoint the plugin uses.
- Skills: `ads-audit`, `wasted-spend`, `tracking-health`, `weekly-brief`, `budget-planner`, `customer-ltv`,
  `product-profit`, `seo-site`, `costs-setup`, `campaign-changes`, `profit-report`, `attribution-compare`,
  `anomaly-explainer`, `meta-ads`, `google-ads`, `ad-platforms`, `creative-fatigue`, `leads-crm`, `multi-store-report`,
  `custom-metrics`, `change-history`, `promo-planner`.
- Commands: one per skill: `/roasaurus:audit`, `/roasaurus:wasted-spend`, `/roasaurus:tracking-health`,
  `/roasaurus:weekly-brief`, `/roasaurus:profit`, `/roasaurus:budget`, `/roasaurus:attribution`, `/roasaurus:ltv`,
  `/roasaurus:products`, `/roasaurus:why`, `/roasaurus:seo`, `/roasaurus:costs`, `/roasaurus:change`, `/roasaurus:meta`,
  `/roasaurus:google-ads`, `/roasaurus:ad-platforms`, `/roasaurus:creative-fatigue`, `/roasaurus:leads`,
  `/roasaurus:stores`, `/roasaurus:metric`, `/roasaurus:history`, `/roasaurus:promo`.
- Agent: `roasaurus-analyst`, a webshop analyst for multi-step questions; read-only unless you ask for a change.

## Requirements

A ROASaurus account with a connected store, as an owner or admin of its workspace. No API keys or other credentials go
into the plugin: on first use you sign in through the browser and pick the store on the consent page. Most read-only
tools are always on; `ad_entities`, `meta_delivery_diagnosis` and proposals to the Actions inbox need the `actions:write`
box ticked there; an owner or admin then approves
each one in the inbox. The skills never apply ad changes themselves, so leave `actions:apply` (changes without the inbox) off.

## What the skills do

- `ads-audit` (`/roasaurus:audit [platform] [7|14|30|90]`, default 30 days): read-only; covers every connected ad account,
  also those ROASaurus may not change; ranks findings by measured profit over the period and labels platform-reported
  conversions apart from ROASaurus attribution.
- `wasted-spend` (`/roasaurus:wasted-spend [7|14|30|90]`, default 14 days): two categories (spend without attributed orders;
  orders but negative profit); the campaigns you confirm become proposals in the Actions inbox, with the status the tool returns.
- `tracking-health` (`/roasaurus:tracking-health [platform]`): read-only; purchase-event acceptance and consent only from
  the delivery and consent data of `admin:read` (an unticked box at sign-in, or a named API key with that scope), and says
  so when that is missing.
- `weekly-brief` (default 7 days): read-only; profit against the previous period, goals, profit per channel,
  anomalies, notifications and the open action plan.
- `budget-planner`: the marketing mix model, the budget optimiser and peer benchmarks next to measured profit; the budget
  changes you confirm become proposals in the Actions inbox.
- `customer-ltv`: read-only; lifetime value, cohorts, CAC payback, what customers buy next, subscriptions and audiences.
- `product-profit` (default 30 days): read-only; product revenue, margins, stock days left and first products worth advertising.
- `seo-site`: Search Console, GA4, web analytics, Google Business Profile and WordPress; the fixes you confirm become
  proposals (Site changes or the Actions inbox).
- `costs-setup`: reads the cost picture; with `admin:write` (an unticked box at sign-in) it sets product, shipping and
  custom costs and custom metrics, only as you ask and after your yes.
- `campaign-changes`: pause, budgets, bids, Meta builds, Google Ads keywords and ads, TikTok, LinkedIn, Reddit and X
  changes, always as proposals in the Actions inbox.

- `profit-report` (`/roasaurus:profit`, default 30 days): read-only; the P&L against the period before, contribution margins
  CM1 to CM3, VAT and peer benchmarks.
- `attribution-compare` (`/roasaurus:attribution`, default 30 days): read-only; attribution models side by side per channel and
  campaign, platform-reported conversions labelled apart, view-through labelled as modelled.
- `anomaly-explainer` (`/roasaurus:why`): read-only; what moved, the campaign, product or channel behind it, and what to do.
- `meta-ads`, `google-ads`, `ad-platforms` (`/roasaurus:meta`, `/roasaurus:google-ads`, `/roasaurus:ad-platforms`, default 30 days): read-only
  analysis of Meta, Google Ads, and TikTok, Reddit, LinkedIn and X; changes go through `campaign-changes`.
- `creative-fatigue` (`/roasaurus:creative-fatigue`, default 14 days): read-only; ads whose click-through rate is falling and which
  to refresh first.
- `leads-crm` (`/roasaurus:leads`, default 30 days): leads, cost per lead and pipeline, plus HighLevel contacts, conversations and
  appointments; the CRM changes you confirm become proposals in Site changes.
- `multi-store-report` (`/roasaurus:stores`, default 7 days): read-only; one table across every store or client you can open
  (needs `admin:read`).
- `custom-metrics` (`/roasaurus:metric`): read-only; one metric or formula for a period, compared and filtered by channel,
  country, customer type or order type.
- `change-history` (`/roasaurus:history`): read-only; what changed in the ad accounts and sites, and the results before and after.
- `promo-planner` (`/roasaurus:promo`): read-only; a sale or discount planned on profit per order, break-even ad cost and stock.

Any other number of days gets the list of valid options instead of a report.

## Links

Docs: https://roasaurus.com/integrations/mcp/claude-code · Privacy: https://roasaurus.com/privacy ·
Support: hello@roasaurus.com
