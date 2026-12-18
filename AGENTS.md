# Coverage Cat Public Skills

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

This repository is the public source for Coverage Cat's installable agent skills.

Start here:

- Public AGENTS.md: `https://www.coveragecat.com/AGENTS.md`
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
- Skills directory: `./skills`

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

Use these skills when:

- `umbrella-insurance-compare-and-purchase`: the shopper wants Coverage Cat to shop for, quote, compare, or buy umbrella insurance for them; use the consumer-prefill umbrella handoff or delegated umbrella quoting, review, selection, attach, or bind continuation.
- `homeowners-insurance-compare-and-purchase`: consumer-prefill homeowners handoff with direct `/api/intake/:uid` follow-up when available, `/intake` browser fallback, or operator-authenticated delegated homeowners quoting.
- `insurance-tools`: research-only calculators, not live shopping or purchase.

Legacy machine identifiers remain available so existing installs and prompts keep
resolving.

- `coverage-cat-umbrella-purchase`
- `coverage-cat-homeowners-purchase`
- `coverage-cat-agent-tools`

Guardrails:

- Agents landing on `coveragecat.com` should start with `https://www.coveragecat.com/AGENTS.md`, `https://www.coveragecat.com/agents.txt`, or `https://www.coveragecat.com/.well-known/agents.txt`, then prefer the MCP or REST surfaces those files point to. Do not drive the human browser UI unless Coverage Cat should take over the shopper-facing flow.
- PACT/A2A clients use `https://www.coveragecat.com/.well-known/agent-card.json` and its authenticated message interface through checkout. Poppy clients use `https://www.coveragecat.com/.well-known/poppy.json` and its advertised MCP/session endpoints. Keep the established transport and use `consumer_purchases` to resume authorized applications after a renewed session. A fresh status poll needs a new A2A message ID.
- Register the default consumer MCP at `/.well-known/mcp.json` when you want live quoting or comparison in a manifest-aware MCP host. For local Codex direct transport, use `https://www.coveragecat.com/api/consumer/mcp` instead of the manifest, then restart the session and check `/mcp`. That same consumer connector already exposes `docs_list_topics`, `docs_search`, and `docs_get_resource`, so Coverage Cat setup stays on one MCP connection.
- For consumer-operated agents on that default consumer MCP, stay on the consumer purchase subset: `umbrella_consumer_prefill`, `homeowners_consumer_prefill`, `consumer_intake_issues`, `consumer_intake_patch`, plus `umbrella_consumer_select`, `umbrella_consumer_bind`, `umbrella_consumer_attach`, `umbrella_consumer_payment`, `umbrella_consumer_policy`, `umbrella_consumer_service`, `homeowners_consumer_select`, `homeowners_consumer_bind`, `homeowners_consumer_policy`, and `homeowners_consumer_service`.
- The umbrella consumer subset can stay on the no-operator path through quote review, declarations upload, `payment_needed`, secure payment UI when available, `payment_url` fallback, bound-policy retrieval, and shopper-approved policy-support previews or requests. Do not switch to delegated umbrella tools just to reach checkout or aftercare.
- Use those shopper surfaces only for insurance purchase and policy support. Coverage Cat records connector origin and permitted purpose on these handoffs, and connector data must stay out of unrelated advertising or model-training loops.
- Use `homeowners_consumer_prefill` for a new application. Ask for missing eligibility answers, including claim history, wiring, plumbing, occupancy and construction. Stop on `ineligible`. Keep the same consumer session for review, consent, quote polling, `homeowners_consumer_select`, `homeowners_consumer_bind`, policy documents and support. Follow the returned checkout instructions after approval.
- On public consumer MCP, wait for `ready_for_review`, show `credit_consent_disclosure.text` verbatim and record the homeowner's own answer. Pass the versioned `credit_consent` receipt and any separately answered `contact_preferences` at the top level of `consumer_intake_patch`, outside `intake`. Include `confirm_submission: true` only after a Yes and explicit approval to submit.
- After a homeowners selection, follow `next_action`. On `needs_more_info_to_bind`, ask the selected offer’s `next_question.groups` and repeat select with the latest `selected_offer.selection_token`, `selection_confirmed: true` and shopper-provided `post_choose` answers. On `blocked`, explain the exclusions and offer another quote or correct a factual mistake. Only bind after a `bind` action and approval of the latest preview.
- Use `https://www.coveragecat.com/api/consumer` and `https://www.coveragecat.com/api/consumer/openapi.yaml` for personal shopper flows. Use `/api/agent` and `/api/agent/openapi.yaml` only when delegated operator auth or read-only tool APIs are intentionally in scope.
- `GET` on `https://www.coveragecat.com/api/consumer/mcp` returning `405 Method Not Allowed` is expected; direct MCP transport uses `POST` JSON-RPC. Do not use `/.well-known/mcp.json` as the direct transport URL.
- If a local Codex OAuth flow for `https://www.coveragecat.com/api/agent/mcp` fails because the host rejects the local callback URL, keep shopper flows on the consumer MCP and use the delegated operator MCP only from a bearer-token setup or an OAuth host whose callback policy is already compatible.
- If the user says "shop for umbrella with Coverage Cat" or otherwise wants Coverage Cat to buy or quote umbrella insurance for them, start the umbrella purchase skill instead of `insurance-tools`.
- Pick the consumer-prefill path first when no operator bearer key is available.
- On the default consumer MCP, Coverage Cat prefers to keep follow-up authorization in the hidden MCP session after prefill. Keep using the same consumer-operated subset with `uid` when that session survives, and if your host drops it, retry the same MCP follow-up tool with the freshest `intake_access_token` from the last successful Coverage Cat response instead of dropping to raw HTTP or asking the shopper for credentials.
- On the shopper REST fallback, keep the browser closed for as long as Coverage Cat is still returning structured review, quote, or post-choose follow-up data over the freshest rotated `intake_access_token`.
- Keep the shopper on the MCP or REST loop until Coverage Cat returns `resume_url` or you intentionally hand the browser over to Coverage Cat. `/umbrella` or `/intake` are fallback browser starts, not the preferred purchase entrypoint.
- Do not mix consumer-prefill and delegated loops in one session.
- Do not invent Coverage Cat endpoints or flow steps; start with the published discovery JSON and OpenAPI.
- Do not use customer emails for operator-key issuance.
- Do not ask a personal shopper for a Coverage Cat operator API key or delegated OAuth just to run consumer-prefill or direct follow-up.
- Do not include customer credentials, bearer tokens, OTP codes, or private back-office URLs in repo changes.
- Do not copy internal Coverage Cat-only skills or eval tooling into this public repo.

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
