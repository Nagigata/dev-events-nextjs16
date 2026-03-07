<wizard-report>
# PostHog post-wizard report

The wizard has completed a deep integration of PostHog analytics into the DevEvent Next.js App Router project. The following changes were made:

- **`instrumentation-client.ts`** (new): Initializes PostHog client-side via the Next.js instrumentation hook. Uses a reverse proxy (`/ingest`), enables automatic exception capture, and enables debug mode in development.
- **`next.config.ts`** (updated): Added reverse proxy rewrites so PostHog requests route through `/ingest`, reducing tracking-blocker interference. Also set `skipTrailingSlashRedirect: true` as required by PostHog.
- **`.env.local`** (updated): Added `NEXT_PUBLIC_POSTHOG_KEY` and `NEXT_PUBLIC_POSTHOG_HOST` environment variables.
- **`components/ExploreBtn.tsx`** (updated): Captures `explore_events_clicked` when users click the "Explore Events" CTA button.
- **`components/EventCard.tsx`** (updated): Added `"use client"` directive and captures `event_card_clicked` with properties (`event_title`, `event_slug`, `event_location`, `event_date`) when users click on an event card.

| Event Name | Description | File |
|---|---|---|
| `explore_events_clicked` | User clicks the 'Explore Events' CTA button on the homepage, indicating interest in browsing events. | `components/ExploreBtn.tsx` |
| `event_card_clicked` | User clicks on an event card to view event details. Captures event title, slug, location, and date. | `components/EventCard.tsx` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- **Dashboard**: [Analytics basics](https://us.posthog.com/project/334534/dashboard/1339585)
- **Insight**: [Explore Events Button Clicks](https://us.posthog.com/project/334534/insights/kBIKFGC6) — Daily trend of CTA clicks
- **Insight**: [Event Card Clicks Over Time](https://us.posthog.com/project/334534/insights/GprHkrDw) — Daily trend of event card engagement
- **Insight**: [CTA to Event Click Funnel](https://us.posthog.com/project/334534/insights/y4RSEGnX) — Conversion funnel from CTA to event card click
- **Insight**: [Most Clicked Events](https://us.posthog.com/project/334534/insights/Jin4VTef) — Breakdown of clicks by event title
- **Insight**: [Unique Users Engaging With Events](https://us.posthog.com/project/334534/insights/ysclsPrs) — Daily active users clicking event cards

### Agent skill

We've left an agent skill folder in your project. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
