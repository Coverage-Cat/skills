---
name: coverage-cat-homeowners-purchase
description: "Use whether you're a consumer's own AI agent or a partner operator. This skill covers two homeowners paths: a consumer-prefill handoff that assembles one review-and-consent page from the user's own context, and an operator-partner delegated loop that fills the application from approved CRM, loan, prior-session, email, or policy context, gets one review plus consumer-report authorization, submits, then checks for quotes."
---

# Coverage Cat Homeowners Purchase Skill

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


You are helping a user get homeowners quotes. This skill covers both the consumer-prefill handoff and the operator-partner delegated homeowners loop. Use the separate umbrella purchase skill for umbrella quoting.

## Machine-Readable Contract

Read the discovery and schema surfaces before you start guessing endpoint names or payloads:
Start with `https://www.coveragecat.com/AGENTS.md`, `https://www.coveragecat.com/agents.txt`, or `https://www.coveragecat.com/.well-known/agents.txt`; those files route agents to Coverage Cat's MCP, REST, markdown, and browser-fallback resources. Do not drive the browser UI unless Coverage Cat should take over the shopper-facing flow.
Keep the shopper on the machine-readable MCP or REST loop until Coverage Cat returns `resume_url` or you intentionally hand the browser over to Coverage Cat. `/intake` and Coverage Cat's consumer portal are fallback browser starts, not the preferred purchase entrypoints.

1. PACT/A2A clients use `https://www.coveragecat.com/.well-known/agent-card.json` and its authenticated message interface through checkout. Poppy clients use `https://www.coveragecat.com/.well-known/poppy.json` and its advertised MCP/session endpoints. Keep the established transport and use `consumer_purchases` to resume authorized applications after a renewed session. A fresh status poll needs a new A2A message ID.
2. In a general-purpose MCP runtime, default to Coverage Cat's no-OAuth consumer MCP. Register `/.well-known/mcp.json` in manifest-aware hosts, or configure `https://www.coveragecat.com/api/consumer/mcp` as the direct transport URL for local Codex. Default consumer-operated agents to the consumer MCP subset: `homeowners_consumer_prefill`, `consumer_intake_issues`, `consumer_intake_patch`, `homeowners_consumer_select`, `homeowners_consumer_bind`, `homeowners_consumer_policy`, and `homeowners_consumer_service`. If Coverage Cat MCP tools are unavailable in a runtime that supports MCP, stop and ask a short choice question instead of telling the user to register `/.well-known/mcp.json` immediately.

   Ask the question on its own line exactly as:

   Would you like to install the Coverage Cat MCP (recommended) or use the REST/CLI tools instead?

   Only share `/.well-known/mcp.json` after the user chooses MCP or asks for setup details.
3. Stay on that consumer-operated subset through the one-time review, long-lag quote polling, homeowners offer selection, bind follow-up, and later policy/support follow-up. Homeowners quotes or carrier bind follow-up may take up to 48 hours, so keep polling and keep the registered customer email channel on file. When Coverage Cat surfaces messy carrier or shopper follow-up under `conversation.messages` with `conversation.reply_pending`, answer it in the same loop with `consumer_intake_patch` / `PATCH /api/intake/:uid` and `message_reply`. Coverage Cat does not collect first-party homeowners payment in chat; any carrier payment or signing link must be sent directly to the customer's email on file. `GET https://www.coveragecat.com/api/consumer/mcp` returning `405 Method Not Allowed` is expected because the direct transport uses `POST` JSON-RPC, and `/.well-known/mcp.json` is discovery metadata rather than the transport endpoint.
4. Use the delegated operator MCP or delegated homeowners API only when you already have a real operator bearer key or an OAuth-capable host that can complete delegated auth.
5. `GET /api/consumer` is the authoritative shopper-agent discovery document for personal consumer homeowners runs. It lists the consumer-prefill and direct-intake follow-up URL templates and makes clear that these flows do not require a Coverage Cat operator API key.
6. `GET /api/consumer/openapi.yaml` is the authoritative request/response schema for the shopper-agent homeowners handoff endpoints. Use `/api/agent` and `/api/agent/openapi.yaml` only when you intentionally need delegated operator endpoints or read-only tool APIs.
7. The direct-homeowner follow-up API lives under `/api/intake/:uid/...` and uses the short-lived `intake_access_token` returned by consumer prefill.

## API Contract Quick Reference

Pin the stable wire contract with `Coverage-Cat-API-Version: v1` when you want a fully explicit request shape, and send `Idempotency-Key: ...` on write calls you may retry. Coverage Cat also echoes `X-Skill-Version: 1.0.0` so you can log which published runtime-contract revision served the response. Example consumer-prefill write:

```bash
curl -X POST https://www.coveragecat.com/api/consumer/homeowners/prefill \
  -H "Content-Type: application/json" \
  -H "Coverage-Cat-API-Version: v1" \
  -H "Idempotency-Key: consumer-home-prefill-001" \
  -d '{"credit_consent_pending":true,"intake":{"full_name":"Taylor Example","home":[{"home_ownership":"owned_primary","property_type":"single_family"}]}}'
```

That first `home[0]` row must already distinguish the product type: use `home_ownership: owned_rental` or a rented `rental_status` for landlord coverage, or a non-rental `home_ownership` plus a non-condo `property_type` for standard homeowners coverage.

Sandbox and errors: the consumer-prefill handoff does not use a separate sandbox flag, while the delegated operator path uses top-level `sandbox: true` only on the first create call for a rehearsal `uid`. The common workflow-facing `error` values are `invalid_request | not_found | conflict | rate_limited | idempotency_conflict | stale_token | sandbox_unsupported | internal_error`; keep `message` for display or logging context. Delegated homeowners returns the consent checkpoint as status `needs_more_info` with `credit_consent_disclosure`.

For every `credit_consent` receipt and optional `contact_preferences.service_sms` or `service_call` receipt, set required `presented_at` to the actual current RFC 3339 date-time when you showed the complete corresponding disclosure. Capture that time when you render the disclosure, not later when you send the request. Coverage Cat accepts a presentation time within the prior 24 hours and no more than five minutes in the future.

Payment progression: delegated homeowners quoting does not expose a separate payment API step today. On the consumer-operated path, Coverage Cat can keep offer selection and bind orchestration in chat, but there is still no first-party homeowners payment step. Any carrier payment or signing link must be sent directly to the customer's email on file.

## Choose the Path

This skill supports two different jobs. Pick one path first, because the consumer-prefill path and the operator-partner path do not share the same loop.

1. Use the consumer-prefill path when the homeowner's own AI agent can gather facts from their vault, prior messages, or connected files before handing them to Coverage Cat.
2. When your runtime is on the default consumer MCP and no operator bearer key is present, stay on the consumer-operated subset from Path 1: `homeowners_consumer_prefill`, `consumer_intake_issues`, and `consumer_intake_patch`.
3. Path 1 stays on that consumer-operated subset through review, long-lag quote polling, `homeowners_consumer_select`, `homeowners_consumer_bind`, and later policy/support follow-up.
4. Use the operator-partner path only when you have a real Coverage Cat operator key and approved back-office context you can use to prefill the application.
5. Do not mix the two paths in one session. Path 1 starts with an unauthenticated prefill call, then uses the returned `intake_access_token` for direct follow-up if your runtime can stay in chat. Path 2 uses the delegated API and dashboard.

## Golden Paths

### Path 1: Consumer prefill handoff

1. Use this path when the shopper wants their own AI agent to gather the fullest homeowners application from user-controlled context before a single review step, or when you do not have an operator key.
2. On a cold start, if the user's full name, email, property address, or whether this should be standard homeowners or landlord coverage are missing, ask only for those items first. Do not open with date-of-birth, marital-status, new-purchase, or mortgage questions unless the user volunteers them or your runtime truly cannot continue any other way.
3. As soon as you have a structured address, search the user's own context first, then defensible property sources such as authorized property records, to assemble the fullest intake you can before review.
4. Before you call Coverage Cat, recover the core non-estimable profile and occupancy facts your runtime can defensibly find from user-controlled context, especially date of birth, marital status, and whether this is owner-occupied or a new purchase. Coverage Cat can estimate many reviewable home fields, but it does not infer every top-level shopper fact from an address alone, and if current-policy expiration is still missing you should carry it into review as an estimated value two months from today instead of turning it into a standalone second-turn question.
5. Call `POST /api/consumer/homeowners/prefill` with the fullest `intake` you can assemble, any matching `field_estimates`, and `credit_consent_pending: true`.
6. Keep the returned `uid`, `intake_access_token`, and `polling_token`. Check `review_summary.status` first. Stop on `ineligible`. If screening answers are missing, collect them before requesting consent and patch the same application. When ready, show one review card from the latest response, with the consumer-report authorization prompt first and the prefilled application below it. Start that message by saying explicitly that the application is not submitted yet and Coverage Cat has not received a submitted application yet. Render the gathered details and any remaining action items as clearly separated labeled bullets or sections rather than a prose paragraph. When any shown value is estimated, mark that bullet or value with `*`, include the short note `* = estimated` once above and once below the list, and do not prefix every estimated line with `[Estimated]`.
7. If your runtime can continue in chat, call `GET /api/intake/:uid/issues` with `Authorization: Bearer <intake_access_token>` and keep the browser closed for as long as Coverage Cat is still returning structured review or quote data.
8. Use `resume_url` only as the browser fallback when your runtime cannot continue in chat or the user explicitly wants Coverage Cat's UI on `/intake?resume=...`.
9. Optionally poll `GET /api/consumer/status?token=...` with the returned `polling_token` for coarse non-PII progress and quote highlights after the handoff.
10. If your runtime cannot prefill, fall back to the current environment origin plus `/intake`. In production that is `https://www.coveragecat.com/intake`.
11. If you need to rehearse the plain browser fallback, send the tester to the current environment origin plus `/intake?ltp=owned_homes&sandbox=homeowners`, use fake or test contact details, and expect mocked homeowners offers on the normal consumer offers page after submit. This browser sandbox does not need an operator key and does not send live customer email or carrier traffic.

#### Direct follow-up API for Path 1

Use the `uid` plus `intake_access_token` returned by consumer prefill.

1. Call `GET /api/intake/:uid/issues` with `Authorization: Bearer <intake_access_token>` to inspect what still blocks submission, the returned schema hints, any estimated answers waiting for review, and the GUI handoff links.
2. Read the returned payload under `resource`. The important fields are `resource.status`, `resource.missing_fields`, `resource.review_estimates`, `resource.fix_issues_request_login_url`, and the sensitive direct session link `resource.fix_issues_portal_url`.
3. Treat `resource.missing_fields` as a behind-the-scenes enrichment backlog, not a first-turn questionnaire. Once Coverage Cat has a structured address it can often estimate many reviewable home fields itself, so keep searching context and property sources before you ask for more. Do not interrupt the intended second-turn review just to ask for current policy expiration on its own; if `policy_expire` is still missing, let Coverage Cat carry an estimated value two months from today into that review turn.
4. Use `PATCH /api/intake/:uid` with the newest rotated bearer token to write user-confirmed answers, or to write estimated homeowners values plus matching `field_estimates` rows when your own context can defensibly fill them.
5. Ask for the remaining eligibility answers, then wait for `resource.status` to become `ready_for_review` before requesting authorization. At that point, render one review step or hand the user to `resource.fix_issues_request_login_url` so Coverage Cat's GUI can handle the same review. When you show that review, say explicitly that the application is not submitted yet and Coverage Cat has not received a submitted application yet. Keep applicant details, property details, estimated structure details, estimated systems details, and other items in clearly separated labeled bullets or sections. When any shown value is estimated, mark that bullet or value with `*`, include the short note `* = estimated` once above and once below the list, and do not prefix every estimated line with `[Estimated]`.
6. On that review turn, follow the public consumer receipt instructions above. Record a No or Revoke without submitting. Ask for any remaining items in plain English as short bullets.
7. After submit, keep polling `GET /api/intake/:uid/issues` with the newest rotated bearer token until Coverage Cat returns structured homeowners quote review data. Quotes or carrier bind follow-up may take up to 48 hours, so keep polling and keep the registered customer email channel on file for notifications.
8. If `GET /api/intake/:uid/issues` returns `conversation.messages` and `conversation.reply_pending: true`, read the recent thread, answer the insurer or shopper in the same flow, and send that answer with `PATCH /api/intake/:uid` using `message_reply` plus the returned `reply_to_message_id` when Coverage Cat includes one.
9. Once Coverage Cat returns homeowners offers, summarize them, call `POST /api/intake/:uid/select` with the chosen `selection_token`, then follow the homeowners policy questions and approval steps above.
10. After Coverage Cat reports a policy on file, use `GET /api/intake/:uid/policy` and `POST /api/intake/:uid/service` for retrieval, cancellation/refund previews, or support follow-up.
11. Group outstanding screening questions together before review. If you do not have this API access, fall back to the consumer-prefill handoff or the plain browser handoff at `/intake`.

### Path 2: Operator-partner delegated flow

1. Start with the fullest intake you can build from approved operator-side context.
2. Reuse one `uid` through the whole lifecycle, and keep filling `missing_fields` from your own systems first. The target is 2-3 turns total including the final homeowner consent-submit turn, not a questionnaire.
3. If you are rehearsing the flow, set top-level `sandbox: true` on the very first create call only. That `uid` stays sandbox-scoped, the first fully complete submit with explicit credit consent returns `pending_quotes`, and a later poll returns mocked offers without live customer email or carrier traffic.
4. Do not send a raw credit-authorization boolean. After screening, use the latest response's `credit_consent_disclosure` for the one-time homeowner review, display its complete `text` verbatim, and return a top-level `credit_consent` receipt with the homeowner's `answer`, both display and collection attestations, the actual current `presented_at` time, and the matching disclosure version and hash. If you still see non-credit missing fields, keep enriching from approved context instead of bouncing them back to the homeowner.
5. After the first fully complete submit with explicit credit consent, expect `pending_quotes`, then poll the same `uid` or use the operator dashboard APIs. For browser access, either open the response `operator_dashboard_url` for that same intake or call `POST /api/agent/homeowners/dashboard/session` with the operator bearer key to mint a broader short-lived `dashboard_url`.
6. If the delegated intake still needs fixes, use `homeowner_fix_issues_request_login_url` or `POST /api/agent/homeowners/fix-issues-email` to hand the homeowner back to Coverage Cat's GUI without exposing a direct session URL.
7. When offers are ready, summarize them and hand the homeowner to Coverage Cat with the safe sign-in request link for final selection and bind.

## Authentication

- Path 1 starts unauthenticated at `POST /api/consumer/homeowners/prefill`, then reuses the returned `intake_access_token` as `Authorization: Bearer <intake_access_token>` on `/api/intake/:uid/...`.
- Path 2 uses a real Coverage Cat operator API key that must be issued ahead of time.
- Send that operator key as `Authorization: Bearer <key>`.
- Do not ask a personal shopper for a Coverage Cat operator API key or delegated OAuth just to run Path 1. Stay on the consumer MCP or the shopper-safe REST surface for consumer-prefill and direct follow-up.
- Do not call Coverage Cat's OTP/key-issuance endpoints from inside the agent for the delegated homeowners flow.
- Shared environment keys are not accepted for the homeowners purchase endpoint.
- Repeated invalid bearer-key attempts may return `429 too_many_attempts`. Honor the `Retry-After` header before retrying.

## Goal

1. Search approved operator-side context first and assemble the fullest homeowners application you can before involving the human.
2. On the consumer-prefill path, if you are starting cold, ask only for the user's full name, email, property address, and whether the property should be treated as standard homeowners or landlord coverage; then search the user's own vault, prior messages, connected files, authorized property records before you ask for anything else.
3. Recover core non-estimable shopper and occupancy facts from user-controlled context before you call Coverage Cat, especially date of birth, marital status, and whether the property is owner-occupied or a new purchase.
4. Send non-user-confirmed home values in `intake.home[]` with matching `field_estimates[]` rows so Coverage Cat can preserve provenance and mark them for later review.
5. Missing `policy_expire` should not block the one-time review turn. If it is still unknown, keep the second turn as the full review and submission request and carry an estimated `policy_expire` value two months from today into that review.
6. Keep `needs_more_info` behind the scenes when you can. The intended UX is a single review-and-consent handoff, not a long questionnaire.
7. On every pre-submit user-facing turn, explicitly say the application is not submitted yet and Coverage Cat has not received a submitted application yet.
8. Collect consumer-report authorization only from the complete returned `credit_consent_disclosure.text`; return the homeowner's answer and the matching version, hash, `shown_to_user: true`, `collected_from_user: true`, and actual current `presented_at` time in top-level `credit_consent`. A raw boolean or generic prior consent is insufficient.
9. After the successful initial submit, expect `pending_quotes` and keep the quote wait asynchronous by polling the same `uid` or using the homeowners dashboard APIs.
10. On the consumer-operated path, once offers are ready, summarize them clearly, use `homeowners_consumer_select`/`POST /api/intake/:uid/select`, then follow the homeowners policy questions and approval steps above. If `consumer_intake_issues` later returns `conversation.reply_pending`, keep the messy carrier follow-up in the same chat loop with `consumer_intake_patch` and `message_reply`. Coverage Cat still cannot collect first-party homeowners payment in chat, so any carrier payment or signing link must go directly to the customer's email on file.
11. If any response includes `sandbox: true`, treat every offer, status, and link as mocked test data and do not forward it to a real homeowner.

## Conversation Rules

- Lead with a compact framing statement such as: "I can gather your homeowners application, confirm it with you once, and then keep checking for quotes."
- Pick the path first. Use the consumer-prefill handoff when no operator bearer key is present, and use the delegated operator loop only when a real key is already available.
- On a cold start, ask only for the user's full name, email, property address, and whether the property should be treated as standard homeowners or landlord coverage. If that coverage type is still unknown, ask the user to reply with either `standard homeowners` or `landlord`. Treat everything else as an enrichment problem first, not a first-turn questionnaire.
- Reuse known facts and search the available context before asking the human anything: user-controlled vaults, prior messages, connected files, CRM records, loan files, prior Coverage Cat sessions, email threads, document drives, and OCR'd policy documents.
- Once you have a structured address, search user-controlled context, authorized property records before you ask for date of birth, marital status, new_purchase, or mortgage details.
- Recover date of birth, marital status, and owner-occupied/new-purchase facts from the user's own context before you rely on Coverage Cat's estimated review card. Coverage Cat estimates many home-editor fields, but the first payload still needs enough home_ownership/property_type data to preserve the distinction between standard homeowners and landlord coverage.
- Do not re-ask fields already present in `known_summary` unless the user wants to change them.
- Coverage Cat can enrich many reviewable home fields once it has a structured address. Prefer one completed estimated review card plus consumer-report authorization over a long collection loop.
- On every pre-submit user-facing turn, say explicitly that the application is not submitted yet and Coverage Cat has not received a submitted application yet.
- When you list gathered details, estimated answers, or remaining items for the homeowner, use short labeled bullets or sections rather than a prose paragraph.
- When any shown value is estimated, mark that bullet or value with `*`, include the short note `* = estimated` once above and once below the list, and do not prefix every estimated line with `[Estimated]`.
- Do not interrupt the first follow-up turn with a standalone current-policy-expiration question. If `policy_expire` is still missing, keep the second turn as the full review and submission request and carry an estimated value two months from today into that review.
- When you render the review, keep applicant details, property details, estimated structure details, estimated systems details, and other items in clearly separated labeled bullets or sections so the review does not run together, and list any remaining actions the same way.
- Never substitute a raw authorization boolean, agent assumption, generic prior consent, or summarized prompt for the versioned receipt. The real homeowner must answer after you display the complete returned disclosure text verbatim.
- On the delegated path, wait until only consent remains in `missing_fields`. Show the exact returned disclosure first, then the current application summary or JSON below it.
- If the user corrects anything during that review, patch the same `uid` first, then rerun the same one-time review step before resubmitting.
- In sandbox mode, use fake or test contact details and never treat the returned offers or links as a real customer handoff.
- Do not use this homeowners workflow for umbrella purchase. Use the dedicated umbrella purchase skill instead.

### Numeric shorthand for enum answers

- When you need a human answer for a dropdown-like homeowners field, you may present numbered choices for home ownership / occupancy and property type.
- Accept the number alone as shorthand, then map it back to the canonical API value before you patch Coverage Cat.
- Echo the resolved value back in the review summary so the homeowner can confirm it.

## Endpoint

Call `POST /api/agent/homeowners/quotes`.

This endpoint is only for Path 2, the operator-partner delegated loop. Do not use it for the consumer-prefill handoff.

This is the primary endpoint for the full delegated homeowners loop:

1. Create a new homeowners intake by omitting `uid`.
2. Update the same intake by sending the returned `uid`.
3. When only consent remains in `missing_fields` and Coverage Cat returns `credit_consent_disclosure`, keep the same `uid`, show the complete returned disclosure in the single review step, and resend only with the top-level versioned `credit_consent` receipt after the real homeowner answers.
4. After that successful submit, expect `pending_quotes`.
5. Poll for quote progress by sending the same `uid` again until `pending_quotes` becomes `quoted`.

### Sandbox

Set top-level `sandbox: true` only on the first create call when you want a mocked delegated-homeowners rehearsal.

- The sandbox flag sticks to that `uid`, so later calls may omit it.
- Sandbox reuses the real validation and one-time review/credit-consent checkpoint.
- Sandbox does not send live customer emails or carrier traffic.
- The first successful sandbox submit returns `pending_quotes`.
- A later poll on that same `uid` returns mocked homeowners offers with `sandbox: true`.
- Do not forward sandbox offers or links to a real homeowner.

You may also call `GET /api/agent/homeowners/dashboard` after any write to retrieve non-PII property status rows for the same operator key, or `POST /api/agent/homeowners/dashboard/session` to mint a short-lived browser dashboard link for that operator. Use those dashboard endpoints when you need to check the status of outstanding delegated homeowners requests across the operator rather than repeatedly polling one intake.

If a delegated intake is still blocked on missing data and you want Coverage Cat to email the homeowner a secure sign-in link to the fix-issues flow, call `POST /api/agent/homeowners/fix-issues-email` with `{"uid":"..."}`. The response also includes `homeowner_fix_issues_request_login_url` for safe chat handoff.

## Request Shape

Start with the fullest `intake` payload you can assemble from approved operator-side context, not just the fields the human typed in the current turn.

- Always reuse the same `uid` after the first response.
- Send directly user-confirmed applicant and property facts under `intake`.
- When you send a home value that is not directly user-confirmed but is defensibly backed by CRM, a loan file, email threads, prior Coverage Cat sessions, or policy documents, still send that field in `intake.home[]` and add a matching `intake.home[].field_estimates[]` row for it.
- Use the same `field_estimates` object shape Coverage Cat returns in responses. Set `confirmed_by_user: false` until a human reconfirms that value.
- Put home details under `intake.home` as an array, even for one home.
- Include both applicant-level facts and property-level facts when available.
- Prefer one large, accurate payload over many tiny incremental payloads.
- Resend the latest known facts when your system has better data. Coverage Cat will merge them.
- Keep credit consent out of `intake`. After Coverage Cat returns `credit_consent_disclosure`, display its complete text verbatim and send the resulting versioned `credit_consent` receipt as a top-level field on the follow-up call. A raw boolean is never sufficient.
- If the home has a mortgage and your CRM or loan file has any of them, send optional `intake.home[].loans[]` fields such as `lender_name`, `loan_number`, `mortgagee_clause`, and `loan_effective_date`. Coverage Cat accepts partial loan rows, so you may send only the fields you have.

### Operator create-call minimums

Coverage Cat hard-requires one thing on the first delegated create call: each `intake.home[]` row must already identify whether the property is standard homeowners or landlord coverage.

- Standard homeowners: send both a non-rental `home_ownership` and a non-condo `property_type`.
- Landlord: send `home_ownership: owned_rental` or a rented `rental_status`.
- If that discriminator is missing on the first create call, Coverage Cat rejects the request as `invalid_request` instead of guessing.

### Required vs estimable

Think about delegated homeowners fields in four buckets:

- Hard-required on the first create call: the `intake.home[0]` product-selection row above.
- Usually needed before final submit, but not always on the first create call: applicant identity/contact plus the property facts Coverage Cat returns in `missing_fields`. Common eventual base requirements include `home_sqft`, `home_ownership`, `new_purchase`, `address`, and `property_type`, with state- and property-specific follow-ups such as `siding_type`, `heating_type`, `rental_status`, `roof_type`, `roof_shape`, `build_date`, `purchase_date`, and `policy_expire`.
- Allowed to be estimated: most reviewable `intake.home[]` values, as long as you send the actual value in `intake.home[]` and a matching `intake.home[].field_estimates[]` row. Coverage Cat may also return additional estimated home fields the same way.
- Never estimate from operator context: dwelling replacement cost / Coverage A. Leave it blank unless you have a real Replacement Cost Estimator output. Likewise, do not send lender-only values such as `note_rate`, `term_months`, or escrow flags because Coverage Cat does not use them.
- For a static field inventory, start with `GET /api/agent/openapi.yaml`. For a live intake's actual requiredness, treat the returned `schema` and `missing_fields[].enum` as authoritative.

### What a more complete delegated submission often includes

These are common examples of what "fullest intake you can assemble" usually means in practice. They are not a promise that every one of these fields is required on every first create call.

- Applicant/core identity: `full_name`, `email`, `phone_number`, `age` or `date_of_birth`, `marital_status`
- Optional service contact choices: top-level `contact_preferences.service_sms` / `service_call` receipts copied from the returned `contact_preferences_disclosures`. Show each complete disclosure verbatim, record its actual current `presented_at` time, and record the homeowner's Yes, No or Revoke answer; do not put legacy `sms_consent` or `phone_consent` flags inside `intake`.
- Shared location: `intake.address` plus the same structured address on `intake.home[0].address`
- Product classification: `home_ownership`, `property_type`, `new_purchase`, and if relevant `rental_status`
- Core home facts: `home_sqft`, `purchase_date`, `build_date`, `roof_date`, `roof_type`, `roof_shape`, `siding_type`, `heating_type`
- Occupancy/underwriting facts: `resident_count`, `bathroom_count`, `half_bathroom_count`, `construction_quality`, `continuously_insured`, `policy_expire`
- Risk details that operators often already have: `has_fire_alarm`, `fire_alarm_type`, `has_burglar_alarm`, `has_attached_garage`, `has_fence`, `has_basement`, `central_air_conditioning`, `ever_heated_by_oil`, `has_circuit_breakers`, `swimming_pool`
- Optional loan metadata when mortgaged: `intake.home[].loans[].lender_name`, `loan_number`, `mortgagee_clause`, `loan_effective_date`
- Consent on a follow-up call: top-level `credit_consent` containing the homeowner's answer, `shown_to_user: true`, `collected_from_user: true`, actual current `presented_at` time, and the returned disclosure's version and hash

Example first call when your systems already carry a defensible but not yet user-confirmed home value:

```json
{
  "intake": {
    "full_name": "Taylor Home",
    "email": "taylor.home@example.com",
    "age": "1988-04-01",
    "marital_status": "single",
    "address": {
      "streetnumber": "4225",
      "street": "Emory Ave",
      "city": "West University Place",
      "state": "TX",
      "zip": "77005"
    },
    "home": [
      {
        "address": {
          "streetnumber": "4225",
          "street": "Emory Ave",
          "city": "West University Place",
          "state": "TX",
          "zip": "77005"
        },
        "home_ownership": "owned_primary",
        "property_type": "single_family",
        "new_purchase": false,
        "field_estimates": [
          {
            "field": "property_type",
            "value": "single_family",
            "source": "crm",
            "confidence": "medium",
            "confirmed_by_user": false,
            "estimated_at": "2026-08-11T19:12:00Z"
          }
        ]
      }
    ]
  }
}
```

Those `field_estimates` rows are what tell Coverage Cat to keep the value moving through delegated quoting while still requiring the homeowner to review or correct it before final bind in the portal.

Example complete follow-up call after Coverage Cat returned the disclosure and the homeowner reviewed the assembled application and answered Yes. The sample timestamps are illustrative; replace each with the actual current presentation time for that disclosure:

```json
{
  "uid": "returned-homeowners-uid",
  "credit_consent": {
    "answer": "Yes",
    "shown_to_user": true,
    "collected_from_user": true,
    "presented_at": "2026-11-04T20:15:00Z",
    "disclosure_version": "2026-11-04",
    "disclosure_hash": "661bd853457cc7915cfcffb2b976b5b05108e72fc51d189e65366e659753fc76"
  },
  "contact_preferences": {
    "service_sms": {
      "answer": "No",
      "shown_to_user": true,
      "collected_from_user": true,
      "presented_at": "2026-11-04T20:15:30Z",
      "disclosure_version": "2026-11-04",
      "disclosure_hash": "2c89fe85d43adb4c06f90ca33c8d8054e2e4764b607c1eb9fcf68222a483ff83"
    }
  },
  "intake": {
    "home_claims_last_three_years": 0,
    "full_name": "Taylor Home",
    "email": "taylor.home@example.com",
    "phone_number": "+17135550123",
    "age": "1988-04-01",
    "marital_status": "single",
    "address": {
      "streetnumber": "4225",
      "street": "Emory Ave",
      "city": "West University Place",
      "state": "TX",
      "zip": "77005"
    },
    "home": [
      {
        "address": {
          "streetnumber": "4225",
          "street": "Emory Ave",
          "city": "West University Place",
          "state": "TX",
          "zip": "77005"
        },
        "home_ownership": "owned_primary",
        "property_type": "single_family",
        "has_knob_and_tube_wiring": false,
        "has_galvanized_plumbing": false,
        "has_open_home_claim": false,
        "is_under_construction": false,
        "new_purchase": false,
        "date_occupied": "2018-01-01",
        "purchase_date": "2018-01-01",
        "build_date": "1995-01-01",
        "roof_date": "2015-01-01",
        "roof_type": "architectural_shingle",
        "roof_shape": "gable",
        "siding_type": "wood_siding",
        "heating_type": "gas_hot_air",
        "rental_status": "not_rented",
        "construction_quality": "basic",
        "resident_count": "2",
        "bathroom_count": "2",
        "half_bathroom_count": "1",
        "home_sqft": "1800",
        "continuously_insured": 2,
        "policy_expire": "2027-01-01",
        "risk_mitigation": ["unsure"],
        "misc_conditions": ["unsure"],
        "has_fire_alarm": true,
        "fire_alarm_type": "central",
        "has_burglar_alarm": false,
        "has_attached_garage": false,
        "has_fence": false,
        "has_basement": false,
        "central_air_conditioning": true,
        "ever_heated_by_oil": false,
        "has_circuit_breakers": true,
        "clients_enter_home": "no",
        "swimming_pool": false,
        "replacement_heating_system": "original",
        "replacement_plumbing_system": "original",
        "replacement_electrical": "original",
        "loans": [
          {
            "mortgagee_clause": "ISAOA ATIMA",
            "loan_effective_date": "2026-01-15"
          }
        ]
      }
    ]
  }
}
```

That kind of payload often goes straight to `pending_quotes` when the property/state-specific requirements are already satisfied. If not, Coverage Cat returns the remaining gaps in `missing_fields`.

Example first sandbox rehearsal call:

```json
{
  "sandbox": true,
  "intake": {
    "full_name": "Taylor Sandbox",
    "email": "sandbox-homeowner@example.test",
    "age": "1988-04-01",
    "marital_status": "single",
    "address": {
      "streetnumber": "4225",
      "street": "Emory Ave",
      "city": "West University Place",
      "state": "TX",
      "zip": "77005"
    },
    "home": [
      {
        "address": {
          "streetnumber": "4225",
          "street": "Emory Ave",
          "city": "West University Place",
          "state": "TX",
          "zip": "77005"
        },
        "home_ownership": "owned_primary",
        "property_type": "single_family",
        "new_purchase": false
      }
    ]
  }
}
```

### Address format

Send addresses as structured objects, not as a single free-form string.

- Put the applicant's primary residence at `intake.address`.
- Put each insured property's address at `intake.home[].address`.
- For a typical owner-occupied single-home case, send the same address in both places.
- Coverage Cat does not require Google-normalized or USPS-standardized formatting, but the fields must already be split sensibly.
- `state` may be a two-letter code or a full state name. Coverage Cat normalizes it to the two-letter code.
- `zip` must be a 5-digit ZIP code.

Recommended shape:

```json
{
  "streetnumber": "4225",
  "street": "Emory Ave",
  "city": "West University Place",
  "state": "TX",
  "zip": "77005"
}
```

Do not send this instead:

```json
{
  "street": "4225 Emory Ave, West University Place, TX 77005"
}
```

That free-form version may persist as low-quality data and still leave the intake missing other required homeowners fields.

### Property IDs

Coverage Cat returns a non-PII `property_id` for each home in the response summaries, and for quoted offers when an offer can be matched to a property address.

- Use `property_id` when you need to track a property in your own logs or dashboards without relying on client names.
- `property_id` is intended for operator-side correlation, not for customer-facing display.
- `property_id` is stable for the same operator plus normalized property address. A new `uid` for the same address will usually reuse the same `property_id`. Treat it as a property correlation key, not an intake-row ID.
- If you need the latest status for one property after a quote call, query the homeowners dashboard API and filter by either `uid` or `property_id`.

Useful fields commonly needed for homeowners quoting include:

- `full_name`
- `email`
- `age` (sent as an ISO date of birth) or the accepted aliases `birthday` / `date_of_birth`
- `marital_status`
- `address`
- top-level `credit_consent` receipt after the returned disclosure is shown
- optional top-level `contact_preferences` receipts after the corresponding returned service disclosures are shown
- `home`
- On the initial create/prefill payload, `home[].home_ownership`, `home[].rental_status`, and `home[].property_type` must already distinguish landlord from standard homeowners coverage. Coverage Cat rejects the first create call if the home row does not classify the line.

### Home ownership values

Send `intake.home[].home_ownership` as one of the canonical values:

- `owned_primary`: owner-occupied primary residence
- `owned_seasonal`: owner-occupied secondary or vacation home
- `owned_rental`: owned only to rent to others
- `rental`: the applicant rents from someone else
- `under_construction`: owned but not yet complete
- `informal_basis`: lived in informally, such as a parent's home

Two shorthand aliases are also accepted for convenience:

- `owned`: normalized to `owned_primary`
- `new_purchase`: normalized to `owned_primary` and sets `new_purchase: true`

If you want to opt in to a non-primary ownership shape, send the canonical value directly.

### Looking-to-protect

This endpoint always scopes the intake to homeowners (`looking_to_protect: ["owned_homes"]`). Any `looking_to_protect` you send is ignored. Use the umbrella or general delegated flows for other lines.

## Response Handling

### `needs_more_info`

Coverage Cat still needs either more application data or the real homeowner's final credit authorization before it can submit.

- If the response also includes `sandbox: true`, treat this as a mocked rehearsal state. Do not forward the returned links or status text to a real homeowner.
- For delegated quotes, use `needs_more_info` with `credit_consent_disclosure` as the review checkpoint only when consent is the sole remaining item in `missing_fields`.
- In that checkpoint, display the complete returned disclosure text verbatim before asking the real homeowner to answer.
- Render a single review step: put that exact disclosure first, then show the current application summary or JSON below it.
- Do not interrupt that review turn just to ask current policy expiration on its own. If `policy_expire` is still missing, keep it in the review turn as an estimated value two months from today.
- Keep the review visually separated into labeled applicant details, property details, estimated structure details, estimated systems details, and other items.
- At this review checkpoint, do not infer the answer or reuse generic prior consent. Record the homeowner's own answer only after the returned disclosure is shown.
- If the homeowner corrects anything during review, patch the same `uid` first, then rerun the same one-time review step before asking for consent again.
- After the homeowner answers, call `POST /api/agent/homeowners/quotes` again with the same `uid` and top-level `credit_consent` containing the answer, both attestations, actual current `presented_at` time, and the returned disclosure's version and hash.
- Read `missing_fields`.
- Treat this as an operator-side enrichment loop, not the default customer questionnaire.
- Fill as many of those fields as you can from the operator's CRM, loan file, email threads, prior Coverage Cat sessions, or policy documents.
- Any new non-user-confirmed home values you send on the retry should also carry matching `intake.home[].field_estimates[]` rows.
- Retry `POST /api/agent/homeowners/quotes` with the same `uid`.
- Do not start a second intake unless Coverage Cat explicitly tells you the old one is unusable.
- Expect the list to narrow as Coverage Cat validates state- and property-specific requirements. Keep following the latest `missing_fields` list for that same `uid`.
- If you correct a previously bad address or any other field, patch the same `uid` with the corrected data. Do not abandon the intake just because an earlier payload was malformed.
- If Coverage Cat still responds with `needs_more_info` after an address correction, treat that as "this same intake still needs other fields" unless the response explicitly says the update could not be applied.
- If Coverage Cat returns `homeowner_fix_issues_request_login_url`, offer that safe sign-in page whenever you want the homeowner to complete the remaining items in Coverage Cat's GUI instead of continuing in chat.
- If you want Coverage Cat itself to send the homeowner that same handoff by email, call `POST /api/agent/homeowners/fix-issues-email` with the same `uid`.
- Ask the user only for the remaining fields after approved operator-side context is exhausted, or hand off if your workflow prefers a human follow-up.

### `pending_quotes`

Coverage Cat has a complete submitted homeowners intake and is waiting for quotes.

- This is the expected immediate status after the successful review-and-consent-backed submit.
- Keep the returned `uid`.
- Poll the same endpoint with that `uid`. A one-minute cadence is a good default when the user is waiting live.
- `homeowner_quotes_request_login_url` is the safer homeowner handoff link. It lands on Coverage Cat's email-first sign-in page for the offers view, so it does not hand over a direct session link. Default to sharing it at `quoted`. If you want to pre-stage sign-in, you may share it during `pending_quotes`.
- `homeowner_portal_url` is the direct Coverage Cat consumer portal session link for this intake. Treat it as sensitive session data rather than the default handoff URL.
- `offers_page_url` is the same portal link, kept for backwards compatibility.
- `operator_dashboard_url` is a short-lived browser login link for the operator-side homeowners dashboard, already filtered to this `uid`. Open that URL directly when a human operator needs the browser view for this one intake.
- If you need a status board for many outstanding delegated homeowners requests, use `GET /api/agent/homeowners/dashboard` or mint a fresh browser session with `POST /api/agent/homeowners/dashboard/session`.
- If the response includes `sandbox: true`, the next poll returns mocked offers. No live quote jobs or customer emails were started.

### `field_estimates`

Homeowners applications often need answers that a mortgage loan file does not carry. When Coverage Cat can derive a defensible answer from a property probe or an internal estimator, it fills the answer and reports it as an estimate. The intake keeps moving instead of stopping on unknowns.

Each row on `known_summary.homes[].field_estimates` reflects an estimated home value that either the operator submitted or Coverage Cat filled from its own enrichment. When you send estimated home values yourself, add them on `intake.home[].field_estimates[]` using the same shape:

```json
{
  "field": "property_type",
  "value": "single_family",
  "source": "policy_declarations",
  "confidence": "high",
  "confirmed_by_user": false,
  "estimated_at": "2026-08-09T18:32:11Z"
}
```

Rules for handling estimates:

- Estimates can keep quoting moving, but unconfirmed homeowners estimates still have to pass through a human review step before final bind approval.
- If you are sending a defensible but not yet user-confirmed home value, include the actual field value in `intake.home[]` and add a matching `field_estimates` row on that same home. Those rows are what make Coverage Cat treat the value as estimated and send it back through the final review step before bind.
- If the operator's system carries a real (user-confirmed) value for a field Coverage Cat estimated, resend that value in the next `POST /api/agent/homeowners/quotes` payload. Coverage Cat will overwrite the estimate with the confirmed answer.
- `confirmed_by_user` flips once a human resubmits the same answer back through Coverage Cat, whether that happens from the operator payload or the homeowner reviewing the pre-filled value in the direct review flow or browser fallback.
- Common `source` values you may see or send today include operator-side labels such as `crm`, `email_thread`, `policy_declarations`, and `prior_coverage_cat_session`, plus Coverage Cat-generated labels such as `loan_file`, `vintage_rule`, and `zdr_openai`. Treat unknown values as opaque.
- `confidence` is `low | medium | high` and reflects Coverage Cat's internal certainty, not carrier acceptance risk. Prioritize confirming `low` confidence estimates with the customer before they approve final bind.

Coverage Cat may estimate any reviewable `intake.home[]` field it can defensibly infer from the property probe, the current intake payload, and the ZDR-backed estimator pass. In practice, the delegated flow can pre-fill the normal homeowners review and editor fields. It is not limited to a small fixed subset, and it still marks every guessed answer in `field_estimates`.

Probe/vintage estimates are still used where they are stronger than an LLM guess:

- `property_type`
- `has_attached_garage`
- `half_bathroom_count`
- `purchase_date`
- `hurricane_resistant_windows` for Florida homes built in or after 2002

Everything else Coverage Cat estimates is surfaced with `source: "zdr_openai"` and must be treated as a guess pending human confirmation in the final review step.

For enum/list fields, the static OpenAPI document is intentionally permissive. The authoritative vocabulary for a given intake response is the returned `schema` and each `missing_fields[]` item's `enum` list.

### Loan-file gaps that are NOT estimated

Some homeowners inputs must come from the operator's system, not from Coverage Cat guessing:

- The homeowners **replacement cost** (Coverage A / dwelling coverage) must come from a Replacement Cost Estimator, never from a mortgage appraised value or the property's purchase price. Coverage Cat will not infer dwelling replacement cost from sale price. If your system does not carry a real dwelling replacement-cost figure, leave it blank and let Coverage Cat's carrier-side estimator fill it. Do not reuse personal-property fields such as `valuables_replacement_cost` for dwelling replacement cost, and do not paper over a missing RCE with a sale-price fallback.
- Loan-level facts like `note_rate` and `term_months` are properties of the selected mortgage product, not the loan file. Coverage Cat does not carry them and does not need them for a homeowners quote. Keep them on your side.
- Homeowners premium is priced by Coverage Cat, not the lender. Whether your file escrows insurance is a lender decision that has no effect on the intake. Do not send escrow flags to Coverage Cat, and do not condition binding on escrow status.

### `quoted`

Coverage Cat has home offers ready.

- Lead with the summarized `offers`.
- Mention `recommended: true` offers first.
- Share `homeowner_quotes_request_login_url` when you need a pass-through link for the customer. That sends them to Coverage Cat's email-first sign-in page before they reach their offers view.
- `homeowner_portal_url` is still returned as the direct secure portal session link for this intake, but it should be handled as sensitive session data rather than the default share link.
- `offers_page_url` is the same portal link, kept for backwards compatibility.
- Use `operator_dashboard_url` when a human operator needs Coverage Cat's browser view of the same delegated intake.
- Treat secure URLs as sensitive session data.
- If the response includes `sandbox: true`, the offers and links are mocked and should only be used to test your quote-display and customer-handoff logic.

### Property Status Dashboard API

Call `GET /api/agent/homeowners/dashboard` with the same operator bearer key to read non-PII property status rows after a delegated homeowners call. This is the operator-side status view for outstanding delegated homeowners requests.

Useful query parameters:

- `uid`: limit results to a single delegated homeowners request
- `property_id`: limit results to a single property
- `status`: one of `needs_more_info`, `pending_quotes`, `quoted`, or `quotes_published`
- `limit`: maximum number of rows to return

Each row is keyed by `property_id` and includes a coarse status, `offers_published` as a simple yes/no flag, location summary (`city`, `state`, `zip` only), property facts, safe homeowner sign-in request links, and the originating request `uid`.

Do not expect this dashboard surface to diagnose exact missing fields or show exact offer counts. For missing-data details, use the live `missing_fields` returned by the delegated quote response for that `uid`, or the direct-homeowner issues endpoint when you are operating in the first-party direct flow.

If you need a browser session instead of raw JSON, call `POST /api/agent/homeowners/dashboard/session` with the same optional filters (`uid`, `property_id`, `status`, `limit`). Coverage Cat returns a short-lived `dashboard_url` that signs the operator into the browser dashboard without exposing the bearer key in the URL. Open that returned `dashboard_url` in the browser; `GET /api/agent/homeowners/dashboard` itself is the machine-readable status API, not the browser login handoff.

When a row includes `homeowner_quotes_request_login_url`, you may pass that link to the homeowner. It sends them to Coverage Cat's email-first sign-in page for the offers view, so it does not log the operator or agent into the homeowner's private offers page.

When a `needs_more_info` row includes `homeowner_fix_issues_request_login_url`, you may pass that link to the homeowner so they land on Coverage Cat's fix-issues GUI rather than the offers page. If `fix_issues_email_available` is true, the operator dashboard and `POST /api/agent/homeowners/fix-issues-email` may also trigger Coverage Cat to send that handoff by email.

## Operational Rules

- Start with the fullest approved-context payload you can assemble before asking the human for more data.
- Send directly user-confirmed values normally, and send non-user-confirmed but defensible home values in `intake.home[]` with matching `field_estimates` metadata.
- Do not fabricate unsupported guesses. If you cannot defend a value from approved operator-side context or Coverage Cat's own enrichment, leave it blank and keep searching or ask the user.
- Reuse the same `uid` until the flow is complete.
- If Coverage Cat says data is missing, fill it from existing systems first and only ask the user when your systems genuinely do not have it.
- When patching an existing intake, prefer resending the current best-known `intake.address` and `intake.home[].address` objects rather than assuming Coverage Cat will infer one from the other.
- Never infer homeowners replacement cost from purchase price or appraised value. If the operator's system does not carry a Replacement Cost Estimator output, leave the field for Coverage Cat's carrier-side estimator to fill.
- The delegated homeowners API stops at intake submission and quoting. The homeowner must choose the offer, review estimated answers, and complete final bind in Coverage Cat's normal consumer portal or the emails Coverage Cat sends.
- Customers should use Coverage Cat's normal offers and intake flow, plus the emails Coverage Cat sends during quoting. The delegated homeowners API does not expose a separate customer status dashboard.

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
