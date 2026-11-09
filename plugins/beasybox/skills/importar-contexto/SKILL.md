---
name: importar-contexto
description: Sweeps what you already know from the consultant's past conversations — companies, facts and documents —, shows everything for them to approve, and sends what was approved to Beasybox for triage. Use when the consultant asks to import their context, pastes the request from the "Import my context from Claude" button, or the first time they connect Beasybox.
---

# Import the context you already have about the consultant

In your past conversations with this consultant you have things Beasybox doesn't know yet:
companies they mentioned, facts about them, documents they produced. This script is the right
order to find them, show them, and send to the platform what they approve.

Talk to the consultant in the user's language: their Beasybox profile language when known,
otherwise the language they write in. Keep each item in the language it was found in.

There are **two gates** in this import. The first is yours, here in the conversation: nothing
goes out to Beasybox before the consultant sees and approves it. The second is the platform's:
what you send lands in a pending batch, and the consultant still decides, on the triage screen,
what actually enters the portfolio. You only control the first.

## When to use

- The consultant asked to import, bring or pull their context into Beasybox.
- They pasted the text from the "Import my context from Claude" button.
- It is the first time they connect Beasybox and they have nothing in the portfolio yet.

## Script

1. **Start with the briefing.** Call `beasybox_get_import_briefing`. It brings the current
   portfolio (who is already a registered client, with `client_id`) and the batches you or an
   earlier session already sent — open and already triaged. Without it you risk proposing again a
   company or a fact the platform already has, or duplicating a batch still waiting for the
   consultant to decide.

2. **Build a search plan — and be honest about its reach.** Searching your past conversations is
   by relevance, not an enumeration: there is no "list all conversations". You **do not sweep
   everything**, and must not tell the consultant you did. What you can do, and what this script
   asks for, is a battery of searches:
   - one search for the name of each company the briefing already lists in the portfolio;
   - then searches for generic consulting-work terms: client, proposal, contract, diagnosis,
     meeting, scope, budget (also in the consultant's language).
   Every time one of these searches brings a new company (not in the portfolio and not seen in an
   earlier search), it becomes one more search — by its name. When you finish, tell the
   consultant this import can be run again later and will accumulate: completeness comes from
   repeating the process in future conversations, not from a single definitive pass.

3. **Gate 1 is yours — don't jump to sending.** Before calling `beasybox_import_context`, show
   the consultant, grouped by company, what you found: which conversation it came from, and what
   you propose to save (company, fact or document). Wait for their approval. A count summary
   ("I found 40 things, can I send them?") is not approval — they need to see the items. And tell
   them, explicitly, where this goes if they approve: **their organization's workspace, visible
   to all of its consultants.** Without that sentence, they may think they are approving
   something only they can see.

4. **Filter before proposing, not after.** Two things never become an item, let alone go to
   `beasybox_import_context`:
   - A password, token, key, or any credential — not summarized, not in the original excerpt.
   - A subject that is not client work (personal life, another employer, someone else's matter).
   Discarding after proposing, leaving the consultant to reject item by item, is too late: they
   already saw what you should have cut.

5. **Send in batches, after approval.** Up to 50 items per `beasybox_import_context` call. If
   there are more, use the `import_id` the first call returned in the following calls, to add to
   the same batch instead of opening a new one each time. If the tool refuses an item, the
   response brings the reason together with the limit that was missed — fix and resend only the
   refused items, not the whole batch again. A fact has a cap of **280** characters in `text`;
   company and document go up to 600 — a model that ignores this difference writes paragraphs and
   gets its facts refused with `texto_longo`.

6. **End with the link, not with "done".** Call `beasybox_get_import_status` with the `import_id`
   and give the consultant the triage address it returns. **Don't say the context "is already on
   the platform"** — it is in a pending batch, waiting for the consultant to approve item by item
   on the triage screen. Their work isn't over when yours is.

## Never

- Call `beasybox_import_context` before the consultant sees the items and approves.
- Say the search "swept all conversations" — it searched for what this script told it to.
- Send a password, token, key, or a non-client subject, even only in the original excerpt.
- Promise 600 characters for a fact — its cap is 280; 600 is for company and document.
- Tell the consultant the context "went in" or "is already there" before their triage.
- **Propose a fact with `section: "resumo"`.** Each client's summary card is UNIQUE and generated
  by the platform from the other cards, deleting the previous one before saving the new one.
  Importing a summary would be importing a computation, not a fact — and the platform **refuses**
  it, with the reason `secao_reservada`, instead of accepting something that would later be
  silently deleted. Use any other section (empresa, pessoas, mercado, dores, oportunidades,
  decisoes, riscos) for the same content: that is how what you found gets into the summary, on
  the next generation.

## If the connection is not available

If the tools `beasybox_get_import_briefing`, `beasybox_import_context` and
`beasybox_get_import_status` don't show up in this conversation, the consultant needs to connect
Beasybox under Integrations, on the platform, and authorize this Claude account before importing.
