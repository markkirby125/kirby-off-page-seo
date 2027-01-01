# Module 29: Change-First Editorial Correction Outreach & Hunter.io Full MCP Operations

*Source: Kasra Dash (29 December 2026; `FE9LM1UkGd0`, audited). Ground truth: `kb_get("seo.links.editorial_correction_outreach")`.*

> **Explicit Epistemic & Conversion Caveat (`unverified_0_send`):** The source demonstration assembled 12 editorial correction emails that had **not been sent**, providing **zero live reply-rate or earned-link conversion data**. Many editors accept a free factual fix without adding a third-party link. Treat this protocol strictly as a **dual-win play**: (1) earned editorial backlinks where your URL delivers genuine replacement utility, and (2) **GEO / AI-citation hygiene** by correcting stale facts on high-authority listicles that feed Google AI Overviews and ChatGPT.
>
> **Vertical Fit:** High leverage on **SaaS, technical, and B2B hubs** (rapid pricing, RFC, standard, and tool churn). **Skip for local trades** (high-authority roundups rarely depend on fast-changing factual tool/pricing facts for local trades; route local trades to Module 16 and `../../kirby-local-seo/SKILL.md`).

---

### **29.1 Gate 1 — Change-First 5-Fact Trigger**

Never start prospecting from an old year in a `<title>` tag — dated titles frequently have updated body copy (false positives).

1. **Build a 5-Change Niche Sheet:** List **5 verifiable factual changes from the last 12–24 months** in your vertical:
   - Discontinued/sunsetted products (e.g., consumer Skype retired 5 May 2025).
   - Acquisitions, ownership changes, or rebrands (e.g., HARO acquired by Featured Apr 2025; `connectively.us` revived May–Jun 2026).
   - Vendor pricing hikes (e.g., Ahrefs Lite moving to `$129/mo` monthly).
   - Replaced technical standards, RFCs, or compliance rules.
   - Moved or cancelled industry events.
2. **Prefer 2-Way Breaking Changes:** Prioritise changes that break articles in two directions (e.g., HARO's shutdown and subsequent revival break both posts pointing to the defunct service *and* posts claiming HARO is dead forever). One 5-fact sheet scales across every client in the same vertical.

---

### **29.2 Gate 2 — Dual-Engine Google + Bing `intitle:[year]` Prospecting, AI-Citation Value Gate & Farm Filter**

1. **Search Both Google and Bing:** Query `intitle:[2024|2025] [topic]` and `[deprecated tool] alternatives [year]` across **both Google and Bing** — Bing's slower/divergent index routinely holds stale 2024 listicles in Top 3 positions. Log the query, rank position, and check date.
2. **AI-Citation Value Gate:** Keep a prospect URL **only** if it meets at least one of:
   - Ranks on **Google Page 1**,
   - Ranks in **Bing Top 3–5**, or
   - Is actively cited by **Google AI Overviews or ChatGPT** for the target topic (*"best X"* listicles reportedly represent **`~43.8%`** of cited AI Overview URLs [reported, directional, single-source, unverified]; fixing stale facts on cited listicles corrects downstream LLM answers even without a link).
3. **Domain Quality / Farm Filter:** Discard thin link farms, write-for-us dumps, and synthetic AI directories to prevent **AI Entity Poisoning** and wasted outreach credits.

---

### **29.3 Gate 3 — Two-Part Delegate-Safe Proof Gate**

Apply a binary evidence standard simple enough to delegate to a junior researcher with zero subjective judgment calls:

* **Hard Drop Rule:** **No verbatim exact wrong quote** (located via `Ctrl+F` / `Cmd+F` on the live page) **+ no official primary-source URL** (vendor pricing page, shutdown notice, government/RFC page, or the publisher's own newer guide) **= drop immediately.**
* Also drop duplicate domains already queued and pages already corrected.
* **Internal Contradiction Multiplier:** Flag when the publisher's *own* newer dedicated guide already states the updated fact while their ranking listicle still carries the stale claim.
* **Send-Day Price Re-Verification:** Prices fluctuate continuously; always re-verify vendor pricing figures on the exact day the outreach batch is sent.
* **Hold Error #2 for Follow-Up #1:** If a target page contains a second verifiable factual error, log it separately and reserve it strictly for Follow-Up #1 (§29.5).

---

### **29.4 Gate 4 — Replacement-Utility Gate (Solving the Editorial Attribution Paradox)**

* **The Editorial Attribution Paradox:** When you hand an editor an official primary-source URL, editors typically update the text and link to the primary source (or edit the text with zero link) rather than linking to a generic third-party blog post.
* **Utility Filter:** Before pitching your URL as a replacement reference, verify that:
  1. Your own target URL is genuinely current and factually accurate, and
  2. It delivers **irreplaceable replacement utility** — a live interactive tool or calculator (Module 28 §28.2), an active replacement for a dead/sunsetted product, or an original benchmark table — rather than generic commentary.

---

### **29.5 Gate 5 — Paste-Ready Fix Pitch & 3-Day Non-Bumping Follow-Up Cadence**

Apply Module 22 word-count and value-first discipline (`./module_22_cold_email_reply_benchmarks_edward_sturm_ep_1194.md`) with a **dedicated correction cadence distinct from Module 18 §18.9's `10–15 day` commercial listicle cadence**:

1. **Email 1 (Initial Correction Pitch):**
   - Plain, task-first subject (`Correction for your [topic] list`).
   - Quote the exact wrong text verbatim + provide the official primary-source proof link.
   - Supply **1–2 paste-ready replacement sentences** reflecting the current fact and date.
   - Offer one optional, zero-pressure line pointing to your up-to-date utility resource.
   - Include a clear opt-out line (`reply "stop"`) and a **valid physical postal address** (mandatory for US CAN-SPAM compliance per §29.8). **Strictly ban cash offers or link swaps** (Google link-spam policy breach).
2. **Follow-Up #1 (~3-Day Real Gap, Same Thread):**
   - Leave the subject line **blank** in Hunter Sequences so it threads as a reply.
   - Deliver a **second verifiable factual error** on the same page with its primary-source link — never send an empty *"just bumping"* reminder.
   - *Cadence boundary:* Use **~3 days** here because editorial accuracy fixes are non-commercial maintenance; keep paid/commercial listicle outreach on Module 18 §18.9's `10–15 day` cadence (`./module_18_saas_listicle_placement_edward_sturm_ep_1168.md`).
3. **Follow-Up #2 (~3 Days Later, Same Thread):**
   - Send a 2-line polite close-out (*"Leaving both notes with you for your next refresh — won't follow up again"*) and stop, respecting Module 22 §22.2's 1–2 follow-up cap.

---

### **29.6 Gate 6 — Secondary Outreach Domain Gate & SHA-256 Pre-Send Batch Hash**

1. **Secondary Outreach Domain Gate:** Send all cold correction sequences from a **warmed, dedicated secondary lookalike domain** configured with valid **SPF, DKIM, and DMARC** — **never** from your primary money-site business mailbox. Even at `<= 10` emails/day, spam complaints degrade primary domain deliverability.
2. **Small-Batch Review (`<= 10`) & SHA-256 Pre-Send Hash:**
   - Review every recipient, sender, quote, proof link, and message end-to-end in small batches of **`<= 10` emails**.
   - When drafting or queuing batches via scripts/agents, compute a **SHA-256 hash** over the human-approved CSV/JSON payload and re-verify the exact hash immediately before send so silent edits or prompt drift cannot slip through.

---

### **29.7 Hunter.io Full MCP & Sequences Operations (`verify_official`)**

*(Confirm live Hunter.io plan tiers, credit pricing, and MCP capabilities against official docs before scaling.)*

* **MCP Endpoint Split:** Connect Hunter's **Full MCP** endpoint **`https://mcp.hunter.io/mcp`** via custom OAuth connector (supports adding recipients, starting sequences, and resuming sequences). Do **not** rely on the limited directory connector at **`https://mcp.hunter.io/claude`** when sequence management is needed.
* **Free Plan & Credit Math:**
  - Free tier includes **50 credits/month**, 1 connected email account, and **Sequences** (up to 500 recipients per sequence; note **Data Platform** plans exclude Sequences).
  - Previewing editorial job titles is free.
  - **Email Finder = `1 credit`** (email verification is bundled inside that 1 credit — do not double-count as 1.5).
  - **Standalone Email Verifier = `0.5 credits`** (for externally sourced addresses).
  - Email **`valid` corporate addresses only** — never guess addresses, never email personal mailboxes, and **skip stale article bylines** (verify the *current* `Managing Editor`, `Head of Content`, or `Content Marketing Director`).
* **Timing Offset:** In Hunter Sequences, setting **"wait 2 days"** produces a **3-day real gap** because Hunter begins counting the day after dispatch.
* **CRITICAL Out-of-Office (OOO) Trap:** Hunter Sequences auto-stops on replies, unsubscribes, and hard bounces — **it does NOT auto-stop on Out-of-Office replies**. Hunter scans the first 500 characters, tags the reply (`Auto reply` / `Out of Office`), and **continues sending scheduled follow-ups** unless manually paused. **Mandatory daily ops check:** inspect Sequences Inbox daily, click **Pause follow-ups** on any OOO-tagged contact, and set a reminder to resume after their return date.

---

### **29.8 Email Law Compliance Split (US CAN-SPAM vs. UK PECR & UK GDPR vs. EU/EEA)**

Confirm recipient jurisdiction before launching any sequence (`verify_official`; not legal advice):

* **US (CAN-SPAM):** Accurate `From`/routing headers and non-deceptive subject lines, a clear working opt-out honoured within **10 business days**, and a valid physical postal address (must appear in Email 1 per §29.5).
* **UK (PECR + UK GDPR):**
  - **Corporate subscribers (`Ltd` / `LLP`):** UK PECR permits unsolicited B2B marketing emails to corporate addresses with valid sender identity and easy opt-out.
  - **Sole traders & non-LLP partnerships:** Treated as individual subscribers under PECR — **prior opt-in consent is required** (do not cold-email sole traders/partnerships without consent).
  - **UK GDPR personal data rule:** Named corporate addresses (`firstname.lastname@company.co.uk`) remain personal data under UK GDPR — document a lawful basis (e.g., legitimate interests assessment) and honour opt-outs immediately.
* **EU / EEA Strict B2B Opt-In Jurisdictions (`verify_official`):** Do **not** assume UK PECR's corporate-subscriber exception applies across the EU/EEA. Several member states — notably **Germany** (UWG §7) and **Austria** (TKG), along with other strict ePrivacy transpositions — require **prior express opt-in consent even for B2B cold emails** alongside EU GDPR lawful-basis duties; verify national ePrivacy/GDPR rules before emailing EU/EEA domains.

---

### **29.9 Cross-Links**
* Cold-email length, subject-line, and follow-up benchmarks -> `./module_22_cold_email_reply_benchmarks_edward_sturm_ep_1194.md`.
* Commercial SaaS listicle placement (`10–15d` follow-up cadence) -> `./module_18_saas_listicle_placement_edward_sturm_ep_1168.md`.
* Interactive calculators and zero-gate utility link magnets (passing Gate 4) -> `./module_28_proprietary_data_pr_and_interactive_calculators_ep_1207.md`.
* Page-level ChatGPT retrieval & citation verification -> `../../kirby-chatgpt-retrieval-auditor/SKILL.md`.
