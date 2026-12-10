# Launch and monetization research

**Status:** research-backed launch plan, not a claim of validated demand or legal advice.

## Current project status

The web/PWA is already publicly available on [GitHub Pages](https://siyabongamofele-oss.github.io/inductive-bible-study-companion/). That is a static, free pilot: AI is disabled there, and the site has no accounts, cloud sync, subscriptions, or paid entitlements. A pull-request build workflow now checks TypeScript and the production Vite build before merge. Publishing commercially or enabling AI remains blocked on the operator's policy/contact details, content permissions, jurisdiction-specific privacy review, and production cost/abuse controls.

## Market position

YouVersion offers broad, free Scripture reading, audio, plans, notes, offline access, and community at global scale. Its own product page describes more than 710 million installs and 3,500+ Bible versions. IBS Companion should not compete on translation breadth or free Scripture access.

**Recommended positioning:** a guided workflow for serious passage study, especially observation, interpretation, application, and charting. Initial differentiation should be repeatable study templates and high-quality exports, not a new Bible library or generic AI chat.

## Best-paying customer hypotheses

1. **Individual Bible-study learner:** wants structured, repeatable study and a usable archive of notes.
2. **Small-group leader:** wants a proven passage guide, consistent exports, and low-friction preparation.
3. **Church or ministry training team:** wants reusable curricula and guided study formats for a cohort.

These are hypotheses. Do not build billing or promise paid entitlements until interviews show repeat use and willingness to pay.

## No-payment validation

Recruit 20-30 target users for a 2-week pilot.

- Show a participant one empty passage and ask them to complete the full four-step workflow.
- Track study creation, completion, repeat return within seven days, export/backup use, and abandoned steps.
- Interview participants about the one saved artifact or teaching workflow they would pay to preserve or reuse.
- Offer a paid waitlist only after users demonstrate repeated use; do not represent a waitlist as confirmed demand.

## Pricing hypotheses to test

- Free: one local study library, core four-step workflow, Markdown export, browser print/save as PDF, and JSON backup/restore.
- First payment test: an optional one-time project-support payment through a hosted payment link, with the study workflow still free. It avoids building subscription entitlements, but does not remove business, tax, consumer-law, refund, or commercial-hosting obligations. Do not describe payments as tax-deductible charitable donations unless the recipient and contribution qualify.
- Individual: reusable templates, polished export layouts beyond browser print, and richer study history. Offer AI only if a provider permits the actual audience and use, with fair-use limits based on measured cost.
- Group: leader-created templates, shared cohort guides, and export controls.
- Organization: volume pricing, branded materials, training, and support.

Use a measured provider cost, fair-use limit, and server-side quota before charging for AI, and only if a provider permits the actual audience and use. Never advertise unlimited AI.
Add feature subscriptions only after users demonstrate repeated use and willingness to pay for a specific ongoing benefit. Stripe Payment Links supports hosted one-time and recurring payments: https://docs.stripe.com/payment-links. Verify current provider fees, account eligibility, and local obligations before enabling a payment link.

## Publication blockers

1. Decide the audience and launch regions. The [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms), effective March 23, 2026, say the API is for professional or business development, not consumer use; require API users to be at least 18; prohibit clients directed to or likely to be accessed by under-18s; and require Paid Services for users in the EEA, UK, and Switzerland. The planned consumer study app does not fit those terms as currently described. For Gemini, Paid Services requires an active billing account on the Cloud project used for API access; charging app users does not itself qualify. Keep `AI_ENABLED=false` unless the actual use case is eligible, or choose a provider whose terms permit the intended audience and use.
2. Enable Gemini only after legal and provider approval. Keep AI disabled by default. Enable no human-under-18 audience.
3. Obtain permissions for every Bible translation, brand, method, font, and image used in the public or paid product.
4. Publish a real operator identity, privacy notice, terms, support address, refund policy, and data-deletion process.
5. Configure provider billing alerts, quotas, server-side rate limits, abuse monitoring, and a commercial Vercel plan if needed.
6. Run preview tests for mobile, keyboard use, recovery, backup/restore, PWA install, API errors, and AI output review.

**Privacy note:** Study notes may reveal religious or philosophical beliefs. For example, GDPR treats those beliefs as special-category personal data and requires specified privacy information when data is collected. Applicability depends on where users are and how the product processes their data; minimize collection and obtain jurisdiction-specific review before targeting those markets. See [GDPR Articles 9 and 13](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).

## Monetization dependencies

Accounts, server-side study storage, and entitlement enforcement must exist before charging for cross-device or shared content. For web subscriptions, use hosted checkout and verify subscription status on the server. Store tax, refund, cancellation, webhook, support, and cancellation behavior must be implemented deliberately. Apple and Google digital-subscription rules apply if packaging as a native store app.

## Evidence sources

- Vercel Vite deployment and preview environments: https://vercel.com/docs/frameworks/frontend/vite · https://vercel.com/docs/deployments/environments
- Vercel domains and environment variables: https://vercel.com/docs/domains/working-with-domains/add-a-domain · https://vercel.com/docs/environment-variables
- Vite client environment variables: https://vite.dev/guide/env-and-mode.html
- GDPR text (Articles 9 and 13): https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
- YouVersion product page: https://www.youversion.com/bible-app
- Gemini API terms: https://ai.google.dev/gemini-api/terms
- Google API terms: https://developers.google.com/terms
- Vercel deployment protection: https://vercel.com/docs/deployment-protection
- Stripe hosted subscriptions: https://docs.stripe.com/billing/subscriptions/build-subscriptions
- Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Google Play billing policy: https://support.google.com/googleplay/android-developer/answer/10281818
