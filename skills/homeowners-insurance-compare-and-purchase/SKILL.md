---
name: homeowners-insurance-compare-and-purchase
description: "Discoverability alias for Coverage Cat's homeowners purchase skill. Use whether you're a consumer's own AI agent or a partner operator: start with the consumer-prefill handoff when no operator bearer key is available, or use the delegated homeowners flow when one is."
---

# Homeowners Insurance Compare And Purchase

## Choose the connection

Use the public consumer MCP or REST flow below for a personal shopper.
In ChatGPT or Claude, use only the tools advertised by that dedicated connector.
If it does not advertise homeowners shopping, offer the [homeowners web form](https://www.coveragecat.com/intake?ltp=owned_homes).
For a hosted connector that offers homeowners shopping, follow these steps.

1. Check the property state with `homeowners_availability`. Stop if unavailable.
2. Resume an existing homeowners application with `consumer_intake_issues`.
   For a new request call `homeowners_consumer_prefill` with only `state` and,
   if supplied, `property_type`. Stop if the supplied type is outside the
   advertised choices. Never omit a known unsupported type to proceed.
   Share the returned `secure_action_url`.
   Explain that platform personal-data rules require the secure site for
   identity, address, declarations, consent and submission. Do not collect
   homeowners consent in chat or use `consumer_intake_patch` for this line.
3. Ask the shopper to return and check the same `uid`. Compare available
   offers by price, coverage, deductible and estimate status. After the shopper
   explicitly chooses one, use `homeowners_consumer_select` with that `uid`,
   the current `selection_token` and `selection_confirmed: true`.
4. Return to the secure site for the selected carrier’s questions. For `blocked`,
   correct factual errors only or return to Choose to select another quote.
   For `carrier_blocked`, check email and contact Coverage Cat before changes.
   Leave payment and signing to the shopper. Use `homeowners_consumer_policy`
   to check policy status. Label sandbox results as simulated.

Stop here on hosted connectors. Never switch APIs to bypass their restrictions.
The rest of this guide applies to public consumer and delegated clients.

## Homeowners eligibility

Homeowners shopping is open through the [web form](https://www.coveragecat.com/intake?ltp=owned_homes) and supported AI agents.
Start a personal application with `homeowners_consumer_prefill` or
`POST /api/consumer/homeowners/prefill` and `credit_consent_pending: true`.
Use `consumer_intake_issues` and `consumer_intake_patch` on the same application.
Delegated operators use `POST /api/agent/homeowners/quotes` with their own credentials.
Classify **each** home on the first call with its actual property type and occupancy.
Do not start or update a quote for a condo, even if the unit is rented to others.

Before submission, use the returned `missing_fields` and `schema` to collect these answers.
Leave unknown screening answers out and ask the homeowner. Never default them to zero or false.

- Send the applicant's three-year homeowners claim count as `intake.home_claims_last_three_years`.
- For each `intake.home[]`, include the property address, `property_type`, `build_date`,
  `home_ownership`, applicable `rental_status`, `has_knob_and_tube_wiring`,
  `has_galvanized_plumbing`, `has_open_home_claim` and `is_under_construction` (unless
  `home_ownership` is already `under_construction`). Townhouses also need `owns_townhouse_exterior`.
- If work is underway, ask about `coverage_after_construction`. For coverage during
  work, collect `under_construction_type` and `is_vacant`. For rentals without active work, also collect vacancy.
  Coverage after construction requires analyst review.

Coverage Cat cannot quote homes in FL, NY or WA, condos, manufactured or mobile homes,
buildings with five or more units, townhouses without exterior ownership, or homes built
before 1900. Other exclusions include knob-and-tube wiring, galvanized plumbing, an
open home claim, more than two claims in three years, two or more nonpayment
cancellations, vacancy, structural work during coverage, and an owner renting out
part of a California single-family home.

If the response says `ineligible`, explain the reasons and stop. Correct factual errors on
the same application only. For public consumer MCP and REST, wait for `ready_for_review`
before requesting consent, even if the disclosure appears earlier. The application
is still unsubmitted. Show the review and the complete `credit_consent_disclosure.text`
verbatim. Collect the homeowner's answer separately from approval to submit.

On public consumer MCP, send
`consumer_intake_patch` with the same `uid` and one top-level `credit_consent` receipt
containing the answer, `shown_to_user: true`, `collected_from_user: true`, the actual
RFC 3339 `presented_at` and the returned `version` and `text_hash` as `disclosure_version`
and `disclosure_hash`. Include `confirm_submission: true` in that call only with a Yes
and explicit approval. Send optional `contact_preferences` alongside it only for
separately answered service disclosures. Omit `intake` unless editing facts. Never
duplicate receipts inside it.

For consumer REST, send the same top-level receipts and confirmation to
`PATCH /api/intake/:uid` with any factual edits directly at the top level.
Carry the newest access token forward privately. Use
`homeowners_consumer_select` and `homeowners_consumer_bind` only after the shopper
approves each step. Carrier signing and payment follow by email.

### After the shopper chooses a homeowners quote

1. Send the chosen `selection_token` and `selection_confirmed: true` to
   `homeowners_consumer_select` or `POST /api/intake/:uid/select`. Follow
   `next_action`. For a browser action, use the returned secure checkout link.
2. On `needs_more_info_to_bind`, ask only the selected offer’s
   `next_question.groups[].fields`. Read every checklist item and ask for
   each acknowledgment explicitly. Never estimate these answers. Delos may ask
   about five years of losses, Lightspeed about three, and Swyfft about roof terms.
3. Repeat select with the latest `selected_offer.selection_token`,
   `selection_confirmed: true` and a top-level `post_choose` object keyed by
   each field’s `key`. Use JSON booleans, numbers and exact option strings.
   Send losses as an ordered array of `count` objects using the nested fields.
   Partial answers are allowed. Read the response for follow-up questions.
4. On `blocked`, explain `next_question.exclusions` or `eligibility_reasons`.
   Correct factual mistakes only. Otherwise show the returned alternatives
   and let the shopper choose again. If none remain, suggest contacting Coverage Cat.
5. Only when `ready_to_finalize` returns a `bind` action, read back the current
   `purchase_preview` and get fresh approval. Send the latest `preview_token`
   and `bind_confirmed: true` to `homeowners_consumer_bind` or
   `POST /api/intake/:uid/bind`. This starts carrier follow-up.


This alias mirrors Coverage Cat's canonical `coverage-cat-homeowners-purchase` skill.

Use it when a shopper wants their own AI agent to gather context before a Coverage Cat handoff, or when a partner-operator agent needs Coverage Cat to run the delegated homeowners quote loop.

## Start Here

Start with `https://www.coveragecat.com/AGENTS.md`, `https://www.coveragecat.com/agents.txt`, or `https://www.coveragecat.com/.well-known/agents.txt`; those files route agents to Coverage Cat's MCP, REST, markdown, and browser-fallback resources. Do not drive the browser UI unless Coverage Cat should take over the shopper-facing flow.
Keep the shopper on the machine-readable MCP or REST loop until Coverage Cat returns `resume_url` or you intentionally hand the browser over to Coverage Cat. `/intake` and Coverage Cat's consumer portal are fallback browser starts, not the preferred purchase entrypoints.

1. PACT/A2A clients use `https://www.coveragecat.com/.well-known/agent-card.json` and its authenticated message interface through checkout. Poppy clients use `https://www.coveragecat.com/.well-known/poppy.json` and its advertised MCP/session endpoints. Keep the established transport and use `consumer_purchases` to resume authorized applications after a renewed session. A fresh status poll needs a new A2A message ID.
2. In a general-purpose MCP runtime, default to Coverage Cat's no-OAuth consumer MCP. Register `/.well-known/mcp.json` in manifest-aware hosts, or configure `https://www.coveragecat.com/api/consumer/mcp` as the direct transport URL for local Codex. Default consumer-operated homeowners runs to the consumer MCP subset: `homeowners_consumer_prefill`, `consumer_intake_issues`, `consumer_intake_patch`, `homeowners_consumer_select`, `homeowners_consumer_bind`, `homeowners_consumer_policy`, and `homeowners_consumer_service`. If Coverage Cat MCP tools are unavailable in a runtime that supports MCP, stop and ask a short choice question instead of telling the user to register `/.well-known/mcp.json` immediately.

   Ask the question on its own line exactly as:

   Would you like to install the Coverage Cat MCP (recommended) or use the REST/CLI tools instead?

   Only share `/.well-known/mcp.json` after the user chooses MCP or asks for setup details.
3. Fetch `GET /api/consumer`.
4. Fetch `GET /api/consumer/openapi.yaml` or `GET /api/consumer/openapi.json`.
5. Read `GET /api/agent/homeowners/skill.md`.
5. Read `/ai/skills/homeowners/setup` if you need the delegated operator path.

## Choose The Path

1. Use the consumer-prefill path when there is no operator key or the shopper wants their own AI agent to assemble the application from user-controlled context before the handoff.
2. On the default consumer MCP, stay on that same consumer-operated subset through review, long-lag quote polling, `homeowners_consumer_select`, `homeowners_consumer_bind`, and later policy/support follow-up. When `consumer_intake_issues` returns `conversation.reply_pending`, answer that insurer or shopper follow-up in the same loop with `consumer_intake_patch` and `message_reply`. Coverage Cat does not collect first-party homeowners payment in chat, and any carrier payment or signing link goes directly to the customer's email on file. Quotes or carrier bind follow-up may take up to 48 hours, so keep polling and keep that registered customer email channel on file. `GET https://www.coveragecat.com/api/consumer/mcp` returning `405 Method Not Allowed` is expected because the direct transport uses `POST` JSON-RPC, and `/.well-known/mcp.json` is discovery metadata rather than the transport endpoint.
3. Use the delegated operator MCP or delegated homeowners API only when you already have a real operator bearer key or an OAuth-capable host that can complete delegated auth.
4. Do not ask a personal shopper for a Coverage Cat operator API key or delegated OAuth just to run the consumer-prefill path.
5. Use the delegated operator path only when you have a real Coverage Cat operator bearer key and approved back-office context to prefill the application.
6. If your runtime cannot prefill, fall back to the direct browser handoff at `/intake`.
7. Do not mix the consumer-prefill and delegated paths in one session.

## Delegated Homeowners Loop

- `POST /api/agent/homeowners/quotes`
- `GET /api/agent/homeowners/dashboard`
- `POST /api/agent/homeowners/dashboard/session`
- `POST /api/agent/homeowners/fix-issues-email`
- For browser access, open `operator_dashboard_url` from a delegated homeowners response when you want the operator view for one intake, or call `POST /api/agent/homeowners/dashboard/session` and open the returned `dashboard_url`. The `GET /api/agent/homeowners/dashboard` endpoint is the JSON status API.

## Guardrails

- On a cold start, ask only for the user's full name, email, property address, and whether the property should be treated as standard homeowners or landlord coverage. Then search the user's own context, authorized property records before asking anything else.
- On the first delegated `POST /api/agent/homeowners/quotes` create call, each `intake.home[]` row must already classify the line: `home_ownership: owned_rental` or a rented `rental_status` for landlord coverage, or both a non-rental `home_ownership` and a non-condo `property_type` for standard homeowners. Coverage Cat rejects the initial create call if that classifier is missing.
- Before you call Coverage Cat, recover core shopper and occupancy facts your runtime can defensibly find from user-controlled context, especially date of birth, marital status, and whether the home is owner-occupied or a new purchase.
- Do not open with a date-of-birth or marital-status questionnaire when the consumer-prefill handoff can already carry an estimated review card.
- Do not break the second turn into a standalone current-policy-expiration question. Keep current-policy expiration in the review turn as an estimated value two months from today when needed.
- On every pre-submit user-facing turn, say explicitly that the application is not submitted yet and Coverage Cat has not received a submitted application yet.
- When you list gathered details, estimated answers, or remaining items for the homeowner, use short labeled bullets or sections rather than a prose paragraph.
- When any shown value is estimated, mark that bullet or value with `*`, include the short note `* = estimated` once above and once below the list, and do not prefix every estimated line with `[Estimated]`.
- For dropdown-like homeowners fields such as home ownership / occupancy and property type, numbered options are fine and the number alone as shorthand is acceptable.
- Keep the review output split into clearly labeled applicant details, property details, estimated structure details, estimated systems details, and other sections so the review does not blur together.
- Use `POST /api/consumer/homeowners/prefill` plus one review card and consumer-report authorization when you do not have an operator bearer key.
- When the default consumer MCP is available, use the consumer-operated subset named above instead of switching to delegated homeowners tools without operator auth.
- Once homeowners offers are ready on the consumer-operated path, use `homeowners_consumer_select` or `POST /api/intake/:uid/select`, then follow the homeowners policy questions and approval steps above. If `consumer_intake_issues` later returns `conversation.reply_pending`, keep that messy carrier or shopper follow-up in the same chat loop with `consumer_intake_patch` and `message_reply`.
- Homeowners quotes or carrier bind follow-up may take up to 48 hours. Keep polling and keep the registered customer email channel on file because any insurer payment or signing link must be sent directly to the customer's email on file.
- Reuse the same `uid` for the delegated session.
- Use `sandbox: true` only on the first delegated create call when rehearsing.
- At `ready_for_review` for public clients or when only consent remains for delegated quotes, display its complete `text` verbatim and return top-level `credit_consent` with the homeowner's `answer`, `shown_to_user: true`, `collected_from_user: true`, actual current RFC 3339 `presented_at` time, and `disclosure_version` / `disclosure_hash` copied from its `version` / `text_hash`. Capture `presented_at` when you render the disclosure. Coverage Cat accepts it only within the prior 24 hours and no more than five minutes in the future. A raw authorization boolean is not consent evidence.
- When Coverage Cat returns `contact_preferences_disclosures`, any service-text or service-call choice is optional. Show the applicable complete text and return the homeowner's Yes, No or Revoke answer as a versioned top-level `contact_preferences.service_sms` or `service_call` receipt with its own actual current `presented_at` time; the same 24-hour/5-minute limits apply. Do not send legacy intake consent flags.
- For the field-by-field API contract, use `GET /api/agent/openapi.yaml`; for a live intake's actual required fields, trust the returned `schema` and `missing_fields[].enum`. Most reviewable `intake.home[]` values may be estimated with matching `field_estimates`, but never guess dwelling replacement cost and do not send lender-only `note_rate`, `term_months`, or escrow flags.
- Expect `202 Accepted` / `pending_quotes` semantics for long-running delegated quote work and keep polling asynchronous.

## Product feedback

Use MCP `submit_feedback` or `POST /api/consumer/feedback` at any stage to
report a bug, suggestion, or purchase-flow problem. The CLI equivalent is
`coveragecat feedback "Describe the issue"`; operator REST clients can use
`POST /api/agent/feedback`. No application or operator key is required.

Send `message` (1–4000 characters), optional `category` (`bug`, `suggestion`,
`other`), and optional `tool` (an interface/tool name using letters, numbers,
underscores, or hyphens, up to 80 characters). An optional UUID `request_id`
deduplicates retries; reuse it only with the same content. A successful response
contains `status: "received"` and `feedback_id`. Feedback is saved in Coverage
Cat's internal Notifications queue for admin review and acknowledgement.

Share feedback the shopper asks to send or your own technical observations;
do not invent shopper opinions, send transcripts, or include personal details,
credentials, application tokens, or payment information. Do not interrupt or
gate a purchase to solicit feedback. Feedback does not submit, select, bind,
change coverage, or open a policy service request. Use the advertised policy
service tool for policy support. Stay on the current MCP connection, including
ChatGPT or Claude; use the REST fallback only when MCP is unavailable.
