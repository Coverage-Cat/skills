# Coverage Cat Skills

## Connect before shopping

Use the shopper’s existing connection. If it is starting, wait for discovery
and check once more. If there is no connection and the shopper has not already
requested setup, offer it before asking for documents or personal details.
For example, “Should I connect Coverage Cat to compare your options?”
With permission, follow the host’s setup steps.
In Codex, try “Install the Coverage Cat MCP from coveragecat.com.”
In a new session, verify the public consumer connection with `docs_list_topics`
and check for the shopping tool. If setup is declined or unavailable, offer
the website. Honor an explicit request for a supported API or CLI. Keep hosted
shopping on its dedicated connection.

## ChatGPT and Claude connectors

In ChatGPT, open [Coverage Cat Insurance](https://chatgpt.com/plugins/plugin_asdk_app_6ae5aae4a2d4819194f408ff03f33626) and select **Connect**.
Complete sign-in when prompted. Do not create a private plugin.
For custom connections, use the endpoint for the hosted assistant.

- ChatGPT: `https://www.coveragecat.com/api/chatgpt/mcp`
- Claude: `https://app.coveragecat.com/api/claude/mcp`

Discovery and public research do not require sign-in. Application tools use the
connector's account OAuth. To resume, list applications with
`consumer_intake_issues` and match the insurance line and application ID.

For homeowners, resume with `consumer_intake_issues` and `line: "homeowners"`.
Omit `uid` to find an authorized home. Ask which home only if ambiguous.
For new shoppers, check `homeowners_availability`. Stop on an unsupported
state or property type. Send the state, optional property type and, for a
renewal, `secure_upload_requested: true` to `homeowners_consumer_prefill`.
Share `secure_action_url` or the existing application’s `renewal_upload_url`.
Use the authenticated website for uploads, identity, addresses, consent,
submission, carrier questions, payment and signing. Keep files and private
answers out of hosted chat. The synthetic reviewer starts with sample quotes
and can compare sample amounts without a document.

Use `consumer_intake_patch` on a home only for comparison terms and
preferences. Use `homeowners_consumer_select` only for the customer's
explicit choice. On `blocked` correct factual errors only or return to Choose.
On `carrier_blocked` check email and contact Coverage Cat before changes.
Check recorded coverage with `homeowners_consumer_policy`.

For umbrella, use the advertised coarse estimate fields, show the
saved review, and collect the required approvals before comparing or selecting
estimates. Initial modeled estimates are not final carrier quotes.

After choosing an umbrella estimate, use the authenticated website link for identity
details, underwriting questions, declarations, and checkout.
“To comply with this platform's personal-data handling rules, Coverage Cat
collects identity details and declarations on its secure website after you choose
an estimate.” Do not collect those details, document contents, or card data in
hosted chat, and do not switch APIs to bypass this boundary.

Return to the same assistant connection and check the same application after the
website step. `website_steps_complete` means the required website inputs are
saved. Check payment and coverage separately. Do not request another
upload merely because a secure link remains available. Restore an expired
connection and list accessible applications rather than creating a replacement.

The public consumer MCP, REST, PACT, and Poppy instructions below apply to their
own clients and retain their existing application, upload, and payment contracts.

Public installable skills for Coverage Cat.

## Comparing a home renewal

Treat “Can you beat my renewal?”, “Am I overpaying for home insurance?”,
“Find me something cheaper without sacrificing coverage” and a rate increase
in a home insurance conversation as reasons to compare coverage. Use
authorized records first. If needed, ask the homeowner for a renewal notice
or current policy and explain that you’ll ask only for missing details.

Compare offers against the saved `current_policy` and `shopping_preferences`,
including after resumption. For “What if I accept a $2,500 deductible?” use
`consumer_intake_patch` with `uid`, `shopping_preferences: {max_deductible: 2500}`
and `preview_only: true`. Save only explicit changes. Explain annual savings,
deductible differences, limit shortfalls, roof exclusions or actual cash value,
non-admitted status and unverified terms. Avoid claiming equivalent coverage
when terms are missing. Keep flood, earthquake and differences-in-conditions
policies separate from replacement quotes.

Follow `next_action`. Give `shopper_summary` once per change. For `poll`,
schedule checks of the same application at `poll_after_seconds` if supported.
Notify once when quotes arrive with the best match and annual savings. Stop
when a decision is needed or shopping ends. Otherwise explain any returned
quote-ready email fallback and resume prompt. Never promise an unscheduled
update. For “Did my home insurance go through?” check the authorized record.
Distinguish purchase requested, payment, outstanding signature, carrier
confirmation, issuance and document availability. A null milestone is unknown.

### Public consumer MCP and REST

For a new home, use `homeowners_consumer_prefill` with `credit_consent_pending: true`.
With permission, send `policy_document: {content: "<base64>"}` for one PDF,
JPEG or PNG up to 5 MiB. Coverage Cat stores it in the homeowner’s profile
and uses OpenAI to extract policy and property details. Send the file once.
For an existing application use `consumer_intake_patch`. Wait through
`processing_document` and review the recovered facts. If extraction fails,
reuse the same draft and ask only for missing information. Without a file,
send known `intake` details. Never infer screening answers or authorization.

Compare or upload for one home per application. Keep the latest
`intake_access_token` private. On MCP use `consumer_intake_issues` with
`line: "homeowners"` and omit `uid` to resume an authorized home. REST
clients keep `uid` and call `GET /api/intake/:uid/issues` with the latest
bearer. Read `resource` and rotate the private grant after each response.
If session access was lost, reuse the latest private grant or reconnect.
Do not ask the homeowner for a token or create a duplicate application.
Use the current review and disclosure. Ask explicitly for authorization and
for submission. Group inferred values once under **Assumptions and estimates**.
After selection, get separate approval for the exact purchase preview.
Explain checkout at handoff. Use secure website payment only when returned.
Otherwise follow the insurer instructions at the customer's email on file.
Never collect payment details in chat.

## Install

```bash
npx skills add Coverage-Cat/skills --list
```

Install a specific skill:

```bash
npx skills add Coverage-Cat/skills --skill umbrella-insurance-compare-and-purchase -a codex -y
```

## Available skills

- `umbrella-insurance-compare-and-purchase`
- `homeowners-insurance-compare-and-purchase` — shop, compare and request coverage for eligible homes
- `insurance-tools`

## Legacy compatibility skill names

These machine identifiers remain available so existing installs and prompts keep
resolving.

- `coverage-cat-umbrella-purchase`
- `coverage-cat-homeowners-purchase`
- `coverage-cat-agent-tools`

## Homeowners eligibility

Homeowners shopping is open through the [web form](https://www.coveragecat.com/intake?ltp=owned_homes) and supported AI agents.
Start a personal application with `homeowners_consumer_prefill` or
`POST /api/consumer/homeowners/prefill` and `credit_consent_pending: true`.
Use `consumer_intake_issues` and `consumer_intake_patch` on the same application.
Delegated operators use `POST /api/agent/homeowners/quotes` with their own credentials.
Confirm the actual property type and occupancy of **each** home before submitting.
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
approves each step. Use the returned checkout handoff.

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

## Product docs

- Public agents.txt: `https://www.coveragecat.com/agents.txt`
- Well-known agents.txt: `https://www.coveragecat.com/.well-known/agents.txt`
- Developer portal: `https://www.coveragecat.com/developers`
- Consumer discovery JSON: `https://www.coveragecat.com/api/consumer`
- Consumer OpenAPI: `https://www.coveragecat.com/api/consumer/openapi.yaml`
- Delegated/tools discovery JSON: `https://www.coveragecat.com/api/agent`
- Delegated/tools OpenAPI: `https://www.coveragecat.com/api/agent/openapi.yaml`
- RFC 9727 API catalog: `https://www.coveragecat.com/.well-known/api-catalog`
- integrations.sh owner declaration: `https://www.coveragecat.com/.well-known/integrations.json`
- Delegated operator OAuth protected-resource metadata for MCP: `https://www.coveragecat.com/.well-known/oauth-protected-resource/api/agent/mcp`
- Delegated operator OAuth authorization-server metadata: `https://www.coveragecat.com/.well-known/oauth-authorization-server`
- PACT/A2A agent card for Instinct and similar personal agents: `https://www.coveragecat.com/.well-known/agent-card.json`
- Recommended MCP registration URL for manifest-aware hosts: `https://www.coveragecat.com/.well-known/mcp.json`
- Skills hub: `https://www.coveragecat.com/ai/skills`

## Consumer-operated MCP default

- If an agent first lands on `coveragecat.com`, start with `https://www.coveragecat.com/AGENTS.md`, `https://www.coveragecat.com/agents.txt`, or `https://www.coveragecat.com/.well-known/agents.txt`, then prefer the MCP or REST surfaces those files point to. Do not drive the human browser UI unless Coverage Cat should take over the shopper-facing flow.
- PACT/A2A clients use `https://www.coveragecat.com/.well-known/agent-card.json` and its authenticated message interface through checkout. Poppy clients use `https://www.coveragecat.com/.well-known/poppy.json` and its advertised MCP/session endpoints. Keep the established transport and use `consumer_purchases` to resume authorized applications after a renewed session. A fresh status poll needs a new A2A message ID.
- Register `https://www.coveragecat.com/.well-known/mcp.json` in manifest-aware hosts when the runtime supports MCP.
- For local Codex direct transport, use `https://www.coveragecat.com/api/consumer/mcp` instead of the manifest, then restart the session and check `/mcp`.
- Stay on the consumer purchase subset: `umbrella_consumer_prefill`, `homeowners_consumer_prefill`, `consumer_intake_issues`, `consumer_intake_patch`, plus `umbrella_consumer_select`, `umbrella_consumer_bind`, `umbrella_consumer_attach`, and `umbrella_consumer_payment` for umbrella post-quote follow-up.
- The umbrella consumer subset can stay on the no-operator path through `payment_needed`, secure payment UI when available, and `payment_url`; do not switch to delegated tools just to reach checkout.
- Use `homeowners_consumer_prefill` for a new application. Ask for missing eligibility answers, including claim history, wiring, plumbing, occupancy and construction. Stop on `ineligible`. Keep the same consumer session for review, consent, quote polling, `homeowners_consumer_select`, `homeowners_consumer_bind`, policy documents and support. Follow the returned checkout instructions after approval.
- On public consumer MCP, wait for `ready_for_review`, show `credit_consent_disclosure.text` verbatim and record the homeowner's own answer. Pass the versioned `credit_consent` receipt and any separately answered `contact_preferences` at the top level of `consumer_intake_patch`, outside `intake`. Include `confirm_submission: true` only after a Yes and explicit approval to submit.
- Use `https://www.coveragecat.com/api/consumer` and `https://www.coveragecat.com/api/consumer/openapi.yaml` for personal shopper flows. Use `/api/agent` and `/api/agent/openapi.yaml` only when delegated operator auth or read-only tool APIs are intentionally in scope.
- Use `https://www.coveragecat.com/api/agent/mcp` only for delegated operator workflows that already have bearer auth or OAuth support.
- If local Codex delegated OAuth fails because the host rejects the local callback URL, keep shopper flows on the consumer MCP and use the delegated operator MCP only from a bearer-token setup or an OAuth host whose callback policy is already compatible.

## Source of truth

- `docs/agents/`: canonical agent-facing OpenAPI and runtime markdown sources that Coverage Cat syncs into the private app repo at build time.
- `skills/`: installable public skill packages for agent runtimes and the Skills CLI.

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
