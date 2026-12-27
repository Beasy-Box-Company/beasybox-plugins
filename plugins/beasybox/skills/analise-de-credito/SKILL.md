---
name: analise-de-credito
description: Runs a client's Bbox Credit Analysis end to end without opening the platform — finds the client, gathers the Balance Sheet and the Income Statement (DRE) (from the document library, the conversation or by asking), has the platform read them, checks what it flags with the consultant, confirms, completes with their yes and hands back the opinion, the report link and the PDF. Use when the consultant asks to run, do or redo a client's credit analysis, credit diagnosis or credit opinion.
---

# Run the Bbox Credit Analysis

The Bbox Credit Analysis reads a company's **Balance Sheet** (Balanço) and **Income Statement**
(DRE) for the last two fiscal years, computes seven ratios, gives an opinion (positive, neutral or
negative, in the base and the best scenario) and estimates the credit and working-capital limits.
On the platform it is a three-step wizard; here it is a conversation — you are the wizard. The
platform does the math; you gather the papers, ask for what is missing and **never make up a
number**.

Talk to the consultant in the user's language: their Beasybox profile language when known,
otherwise the language they write in. The example questions below are to be said in that
language.

Two "yes" answers are mandatory, and the server enforces them: to **start when it will charge
credit** and to **complete**. A third one, to **create the project**. Without the yes, the
tool refuses.

## When to use

- The consultant asked to run, do, redo or update a client's credit analysis (or credit
  diagnosis, or credit opinion).
- They sent a balance sheet or an income statement and asked "how is this company doing?".

## Script

1. **Find the client.** `beasybox_list_clients`; confirm by name and CNPJ. If it is not there,
   follow the `criar-cliente` script and come back with the `client_id`.
0. **Before anything, the credit.** Call `beasybox_credit_analysis_start` with the `client_id`,
   **without** `confirmado_pela_pessoa`. If the response comes with `precisa_confirmar: true`,
   show: "This will use 1 of N diagnosis credits (M left)" and wait for the yes; only then call
   again with `confirmado_pela_pessoa: true`. Re-running the same client within 30 days is free
   and doesn't ask for the yes. Without credit, the refusal brings `compra_url`: hand over the
   link and stop.
2. **Open the analysis** (step 0 already opened it, as a draft). The response brings
   `o_que_falta`: `setor` (ask: commerce, industry or services), `exercicios` (which two years)
   and `documentos`. If the client already had an **open** analysis, `start` returns that same one
   (`retomada: true`), without charging: say you are continuing version N from where it stopped.
3. **Gather the papers.** `start` already returns `documentos_no_acervo`: the balance sheets,
   income statements and spreadsheets in the client's document library (`beasybox_search` only
   finds indexed text — don't rely on it to find a balance sheet). Then what is in this
   conversation (files the consultant attached). Show what you found, with name and year, and
   ask: **"are these the ones?"**. Nothing found? Ask: "Attach the Balance Sheet and the Income
   Statement for the last two fiscal years (PDF, spreadsheet or photo)". Never go on with papers
   the consultant did not confirm.
4. **Upload.** For each file, `beasybox_credit_analysis_attach`:
   - already in the library: `document_id` (plus `tipo` and `exercicio`, if you know them);
   - on your machine or sandbox (Claude Code, Cowork): `arquivo: { nome, tamanho_bytes }` → the
     response brings the `upload_url` and the ready `curl`; run the command with the local path.
     The link works once and for 15 minutes. If the `curl` fails for network reasons, send the
     consultant the `pagina_de_envio_url` from the same response: they open it, drop the file and
     the page uploads it;
   - on claude.ai, a PDF or spreadsheet you can READ: `paginas: [{ numero, texto }]` with each
     page's text (and `nome_original`) — the platform stores one `.txt` per page and reads it like
     the others; up to 300 KB per call, split into parts if it is larger (with the original page
     numbers);
   - on claude.ai, a photo or a scan (which you don't read as text): `arquivo: { nome,
     tamanho_bytes }` and send the consultant the `pagina_de_envio_url` — they drop the file there.
   Up to 10 files of 200 MB: PDF, PNG, JPG, XLSX or CSV (the pages' `.txt`, 300 KB). Images over
   7.5 MB and spreadsheets over 10 MB are not read: ask for a smaller version.
5. **Read.** `beasybox_credit_analysis_extract` with the current `lock_version`, **once, after
   attaching everything** (calling it again redoes the whole reading). It waits up to 45 s for the
   reading; if it comes back `estado: "em_andamento"`, call `beasybox_credit_analysis_get` until
   the reading finishes. Show the consultant what the reading found — per fiscal year, the lines
   read and the files `lidos` (read) and `falhos` (failed) — and **what `verificacao` flagged**.
   For each blocker or warning, ask: missing line → "what is the value?"; inconsistency → "is
   this right? which one is correct?"; two companies → "which is the main one?"; unclear unit →
   "is it in reais or in thousands?". Save the answers with `beasybox_credit_analysis_set_values`
   (and `setor`/`exercicios` there too; up to 80 cells per call). If `extract` returns
   `paginas_demais` (a PDF over ~24 MB with more than 60 pages, such as an annual report), ask:
   "the PDF has N pages — which ones hold the Balance Sheet and the Income Statement?". If you
   have the file, read those pages and send them through `attach` with `paginas` (with the
   original numbers); if you don't (they uploaded through the one-click page), ask the consultant
   for a PDF with only those pages. Then, with their yes, remove the large PDF from the analysis
   with `beasybox_credit_analysis_detach` — a failed file with a fiscal year set blocks the
   confirmation (it stays in the library). If `extract` returns `estado: "indisponivel"`, read the
   files yourself and save everything with `set_values`. Repeat `get` until `verificacao` has no
   `bloqueios`.
6. **Confirm.** `beasybox_credit_analysis_confirm`. Show the `resultado_resumido`: opinion (base
   and best scenario), credit and working-capital limits, how many of the seven ratios are
   positive, and the warnings. Say that the AI reading (the narrative) is being written in the
   background.
7. **Complete with the yes.** Ask: "Shall I complete the analysis? This closes the version, saves
   the client's Context card and generates the PDF." Only with the yes,
   `beasybox_credit_analysis_complete` with `confirmado_pela_pessoa: true` (it waits up to 50 s
   for the AI reading; if the narrative is not out yet, the analysis completes without it and the
   PDF says so). Hand over **all three**: the one-sentence summary (`resumo`), the report `link`
   on the platform and the `pdf_download_url` (downloads without login, valid for 7 days).
8. **The project, with the yes.** Ask whether they want to create the diagnosis project
   for the client. With the yes: `beasybox_list_playbooks`, offer the financial ones first, ask
   when the project starts (`comeca_em`) or ends (`due_date`), one of them and always theirs, and call
   `beasybox_apply_playbook` with `credit_analysis_id` and `confirmado_pela_pessoa: true`. Hand back the project link.

## Never

- **Make up or "estimate" a balance-sheet value.** A missing line is a question for the
  consultant, not a guess.
- **Start a charged analysis, complete it or create the project without the yes** said in
  the conversation.
- **Go on with papers the consultant did not confirm** ("are these the ones?") or from another
  client.
- **Run `complete` to "see the result"**: the result is already in `confirm`; completing is final
  and uses up the version.
- **Upload the same file twice** or ask for a new link for a file that was already uploaded.
