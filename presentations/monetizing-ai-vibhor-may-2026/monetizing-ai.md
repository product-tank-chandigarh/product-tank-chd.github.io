---
marp: true
paginate: false
size: 16:9
html: true
style: |
  section {
    background: #f5f7fc;
    color: #111827;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
    padding: 56px 72px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
  }
  h1 {
    font-size: 3.4rem;
    font-weight: 800;
    color: #0d1525;
    letter-spacing: -0.03em;
    line-height: 1.05;
    margin: 0;
  }
  h2 {
    font-size: 2.2rem;
    font-weight: 700;
    color: #0d1525;
    letter-spacing: -0.02em;
    margin: 0 0 12px;
  }
  h3 {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: #0070cc;
    margin: 0 0 14px;
  }
  p {
    font-size: 1.1rem;
    color: #4b5563;
    line-height: 1.65;
    margin: 12px 0 0;
  }
  strong { color: #0070cc; font-weight: 700; }
  em { color: #d97706; font-style: normal; font-weight: 600; }
  ul { padding: 0; margin: 14px 0 0; list-style: none; }
  li {
    padding: 9px 0 9px 18px;
    font-size: 1.0rem;
    color: #374151;
    border-bottom: 1px solid #e2e8f0;
    position: relative;
  }
  li::before {
    content: '';
    position: absolute;
    left: 0; top: 50%;
    transform: translateY(-50%);
    width: 5px; height: 5px;
    background: #0070cc;
    border-radius: 50%;
  }

  /* ── Title slide ── */
  section.title { background: #ffffff; justify-content: center; }
  section.title h1 { font-size: 5.8rem; line-height: 0.92; letter-spacing: -0.04em; }
  section.title h2 { font-size: 1.35rem; font-weight: 400; color: #6b7a99; letter-spacing: 0; margin-top: 22px; }
  section.title p { font-size: 0.78rem; color: #c5ccd8; margin-top: 48px; }

  /* ── Big statement slide ── */
  section.statement { background: #f0f4fb; justify-content: center; }
  section.statement h1 { font-size: 3.5rem; line-height: 1.12; }
  section.statement p { font-size: 1.05rem; color: #6b7a99; margin-top: 24px; }

  /* ── Closing slide ── */
  section.close { background: #f0f4fb; justify-content: center; align-items: center; }
  section.close p {
    font-size: 1.85rem; font-weight: 600; color: #1a2840;
    text-align: center; line-height: 1.5; max-width: 840px; margin: 0 auto;
  }
  section.close strong { color: #0d1525; }

  /* ── Final question slide ── */
  section.final { background: #f0f4fb; justify-content: center; align-items: center; }
  section.final h1 {
    font-size: 2.45rem; font-weight: 700; color: #1a2840;
    text-align: center; line-height: 1.3; max-width: 800px;
    margin: 0 auto; letter-spacing: -0.02em;
  }
  section.final p { text-align: center; font-size: 0.75rem; color: #c5ccd8; margin-top: 44px; }

  /* ── Two-column grid ── */
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-top: 16px; }
  .col { background: #edf0f7; border-radius: 10px; padding: 20px 22px; }
  .col-hdr {
    font-size: 0.7rem; font-weight: 700; letter-spacing: 0.13em;
    text-transform: uppercase; margin-bottom: 12px; padding-bottom: 10px;
    border-bottom: 1px solid #cdd4e4;
  }
  .col-hdr.old { color: #8a9ab8; }
  .col-hdr.new { color: #0070cc; }
  .col-row { font-size: 0.95rem; color: #5a6a88; padding: 7px 0; border-bottom: 1px solid #e2e8f0; }
  .col-row.hi { color: #0d1525; font-weight: 600; }

  /* ── Timeline ── */
  .timeline { display: flex; margin-top: 28px; gap: 0; }
  .tml { flex: 1; padding: 14px 12px 14px 14px; border-left: 2px solid #dde3ed; }
  .tml.hl {
    border-left-color: #0070cc;
    background: rgba(0, 112, 204, 0.06);
    border-radius: 0 8px 8px 0;
  }
  .tml-era { font-size: 0.6rem; color: #9aabb8; text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 4px; }
  .tml-label { font-size: 0.85rem; color: #5a6a88; font-weight: 500; }
  .tml.hl .tml-label { color: #0d1525; font-size: 1.0rem; font-weight: 700; }

  /* ── Playbook staircase ── */
  .stair { display: flex; flex-direction: column; gap: 5px; margin-top: 12px; }
  .sr {
    display: flex; align-items: center; background: #edf0f7;
    border-radius: 7px; padding: 9px 16px; gap: 16px;
    border-left: 3px solid #c8d4e8;
  }
  .sr:nth-child(2) { border-left-color: #b0c4de; }
  .sr:nth-child(3) { border-left-color: #6b9ed2; }
  .sr:nth-child(4) { border-left-color: #3a7fc8; }
  .sr:nth-child(5) { border-left-color: #0070cc; background: rgba(0, 112, 204, 0.07); }
  .sr-n { font-size: 1.6rem; font-weight: 900; color: #c8d4e8; min-width: 36px; line-height: 1; }
  .sr:nth-child(2) .sr-n { color: #b0c4de; }
  .sr:nth-child(3) .sr-n { color: #6b9ed2; }
  .sr:nth-child(4) .sr-n { color: #3a7fc8; }
  .sr:nth-child(5) .sr-n { color: #0070cc; }
  .sr-title { font-size: 0.98rem; font-weight: 700; color: #0d1525; }
  .sr-sub { font-size: 0.75rem; color: #6b7a99; margin-top: 2px; }

  /* ── Callout box ── */
  .callout {
    background: rgba(0, 112, 204, 0.07);
    border: 1px solid rgba(0, 112, 204, 0.2);
    border-radius: 10px; padding: 16px 22px; margin-top: 18px;
  }
  .callout p { font-size: 1.2rem; font-weight: 600; color: #0d1525; font-style: italic; margin: 0; line-height: 1.4; }

  /* ── Workflow arrow row ── */
  .wf { display: flex; align-items: center; gap: 5px; margin-top: 22px; }
  .wf-s {
    flex: 1; background: #edf0f7; border-radius: 7px;
    padding: 10px 8px; font-size: 0.8rem; color: #4b5563;
    font-weight: 500; text-align: center; line-height: 1.2;
  }
  .wf-a { color: #0070cc; font-size: 1.1rem; flex-shrink: 0; }

  /* ── Architecture stack ── */
  .stack { display: flex; flex-direction: column-reverse; gap: 4px; margin-top: 14px; }
  .sl {
    border-radius: 5px; padding: 8px 16px; font-size: 0.8rem;
    font-weight: 600; color: #5a6a88; background: #edf0f7; text-align: center;
  }
  .sl.top {
    background: rgba(0, 112, 204, 0.1); color: #0d1525;
    border: 1px solid rgba(0, 112, 204, 0.25);
  }

  /* ── KPI cards ── */
  .kpis { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-top: 18px; }
  .kc { background: #edf0f7; border-radius: 9px; padding: 14px 16px; border-top: 2px solid #0070cc; }
  .kc-metric { font-size: 1.6rem; font-weight: 800; color: #059669; line-height: 1; }
  .kc-label { font-size: 0.72rem; color: #6b7a99; margin-top: 5px; line-height: 1.35; }

  /* ── Iceberg ── */
  .ice-above {
    background: rgba(0, 112, 204, 0.07); border: 1px solid rgba(0, 112, 204, 0.2);
    border-radius: 8px; padding: 12px 18px; margin-top: 16px; margin-bottom: 6px;
  }
  .ice-below {
    background: rgba(124, 58, 237, 0.07); border: 1px solid rgba(124, 58, 237, 0.22);
    border-radius: 8px; padding: 12px 18px;
  }
  .ice-lbl { font-size: 0.64rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.12em; margin-bottom: 8px; }
  .ice-lbl.vis { color: #0070cc; }
  .ice-lbl.hid { color: #7c3aed; }
  .tags { display: flex; flex-wrap: wrap; gap: 7px; }
  .tag {
    background: rgba(0,0,0,0.04); border: 1px solid rgba(0,0,0,0.08);
    border-radius: 4px; padding: 3px 10px; font-size: 0.76rem; color: #5a6a88;
  }
  .tag.v { color: #0070cc; border-color: rgba(0,112,204,0.2); }
  .tag.h { color: #7c3aed; border-color: rgba(124,58,237,0.25); }

  /* ── Q&A list ── */
  .q-list { margin-top: 12px; display: flex; flex-direction: column; gap: 7px; }
  .q-row {
    display: flex; align-items: flex-start; gap: 16px;
    background: #edf0f7; border-radius: 8px; padding: 10px 16px;
  }
  .q-n { font-size: 1.45rem; font-weight: 900; color: #0070cc; min-width: 32px; line-height: 1; margin-top: 2px; }
  .q-t { font-size: 0.96rem; color: #374151; line-height: 1.45; }

  /* ── Warning list ── */
  .w-list { margin-top: 12px; display: flex; flex-direction: column; gap: 6px; }
  .w-row {
    display: flex; align-items: center; gap: 14px;
    background: #edf0f7; border-radius: 7px; padding: 10px 16px;
    border-left: 3px solid rgba(220, 38, 38, 0.5);
  }
  .w-ico { font-size: 0.95rem; min-width: 20px; color: #dc2626; }
  .w-t { font-size: 0.96rem; color: #1f2937; font-weight: 500; }

  /* ── Data cards (slide 8) ── */
  .d-row { display: flex; gap: 14px; margin-top: 22px; }
  .d-card { flex: 1; background: #edf0f7; border-radius: 9px; padding: 14px 16px; border-top: 2px solid #0070cc; }
  .d-n { font-size: 1.85rem; font-weight: 800; color: #0070cc; line-height: 1; }
  .d-l { font-size: 0.7rem; color: #6b7a99; margin-top: 4px; line-height: 1.3; }

  /* ── VS-split contrast (slide 3) ── */
  .vs-split { display: flex; align-items: center; gap: 20px; margin-top: 36px; }
  .vs-left { flex: 1; background: #edf0f7; border-radius: 10px; padding: 26px 30px; }
  .vs-right { flex: 1; background: rgba(0,112,204,0.07); border: 1px solid rgba(0,112,204,0.2); border-radius: 10px; padding: 26px 30px; }
  .vs-label { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.14em; font-weight: 700; color: #8a9ab8; margin-bottom: 10px; }
  .vs-right .vs-label { color: #0070cc; }
  .vs-terms { font-size: 1.35rem; font-weight: 800; color: #8a9ab8; letter-spacing: -0.01em; line-height: 1.4; }
  .vs-right .vs-terms { color: #0d1525; }
  .vs-foot { font-size: 0.75rem; color: #a0aabf; margin-top: 10px; }
  .vs-right .vs-foot { color: #0070cc; }
  .vs-arrow { font-size: 2.2rem; color: #c0cad8; flex-shrink: 0; }

  /* ── New PM territory stack highlight ── */
  .sl.sl-new { background: rgba(0,112,204,0.09); color: #0d4a8a; border: 1px solid rgba(0,112,204,0.25); }

  /* ── Oversized callout variant — for key insight slides ── */
  .callout.xl p { font-size: 1.55rem; }
---

<!-- _class: title -->

# Monetising<br>Intelligence

## Emerging Playbooks for the AI-Native Product Era

<p>Vibhor &nbsp;·&nbsp; Product Tank Chandigarh &nbsp;·&nbsp; May 2026</p>

---

### Section 1 — The Shift

## Something Fundamental Changed

<div class="timeline">
  <div class="tml"><div class="tml-era">1950s</div><div class="tml-label">Mainframes</div></div>
  <div class="tml"><div class="tml-era">1980s</div><div class="tml-label">Personal Computers</div></div>
  <div class="tml"><div class="tml-era">1990s</div><div class="tml-label">Internet</div></div>
  <div class="tml"><div class="tml-era">2000s</div><div class="tml-label">Mobile</div></div>
  <div class="tml"><div class="tml-era">2010s</div><div class="tml-label">Cloud / SaaS</div></div>
  <div class="tml hl"><div class="tml-era">Now</div><div class="tml-label">AI-Native Systems</div></div>
</div>

<div class="callout"><p>Software can now <strong>reason</strong>.</p></div>

Every major platform shift changed business models. **AI is not another feature cycle.**

---

## The Old SaaS Contract

<div class="vs-split">
  <div class="vs-left">
    <div class="vs-label">SaaS sold</div>
    <div class="vs-terms">Access &nbsp;&nbsp; Storage &nbsp;&nbsp; Workflow</div>
    <div class="vs-foot">Monetised digitisation</div>
  </div>
  <div class="vs-arrow">→</div>
  <div class="vs-right">
    <div class="vs-label">AI sells</div>
    <div class="vs-terms">Capability &nbsp;&nbsp; Judgment &nbsp;&nbsp; Throughput</div>
    <div class="vs-foot">Monetises cognition</div>
  </div>
</div>

**The economic unit is changing.** Not the product category.

---

<!-- _class: statement -->

### The First Mistake

# "Chat was the<br>onboarding UX.<br><em>Not</em> the business model."

Everyone shipped copilots. Few changed workflow architecture. Few changed pricing logic.

---

### Section 2 — The Playbooks

## Five Emerging Monetization Playbooks

<div class="stair">
  <div class="sr">
    <div class="sr-n">1</div>
    <div><div class="sr-title">AI as Premium Productivity</div><div class="sr-sub">Save me time · Familiar SaaS mechanics · Easy upsell</div></div>
  </div>
  <div class="sr">
    <div class="sr-n">2</div>
    <div><div class="sr-title">AI as Workflow Intelligence</div><div class="sr-sub">Accelerate decisions · Embedded invisibly in operational systems</div></div>
  </div>
  <div class="sr">
    <div class="sr-n">3</div>
    <div><div class="sr-title">AI as Digital Labor</div><div class="sr-sub">Software becomes workforce · Charged per executed work</div></div>
  </div>
  <div class="sr">
    <div class="sr-n">4</div>
    <div><div class="sr-title">AI as Intelligence Infrastructure</div><div class="sr-sub">The platform becomes the product · Consumption pricing</div></div>
  </div>
  <div class="sr">
    <div class="sr-n">5</div>
    <div><div class="sr-title">AI as Outcome Systems</div><div class="sr-sub">Customers buy outcomes, not models · Strongest strategic moat</div></div>
  </div>
</div>

---

### Playbook 1

## AI as Premium Productivity

**"Save me time."** The safest play. The most crowded space.

Microsoft 365 Copilot &nbsp;·&nbsp; GitHub Copilot ($19/user) &nbsp;·&nbsp; Cursor &nbsp;·&nbsp; Notion AI &nbsp;·&nbsp; Adobe Firefly &nbsp;·&nbsp; Canva AI

<div class="callout xl"><p>"If your moat is <strong>summarisation</strong>,<br>your moat is <em>temporary.</em>"</p></div>

Easy to launch. Easy to copy. *Commoditises fast.*

---

### Playbook 2

## AI as Workflow Intelligence

<div class="wf">
  <div class="wf-s">Lead</div>
  <div class="wf-a">→</div>
  <div class="wf-s">Qualification</div>
  <div class="wf-a">→</div>
  <div class="wf-s">Prioritisation</div>
  <div class="wf-a">→</div>
  <div class="wf-s">Follow-up</div>
  <div class="wf-a">→</div>
  <div class="wf-s">Resolution</div>
</div>

**The best AI experiences disappear into workflows.**

Customers do not want another UI. They want *less friction.*

Salesforce · ServiceNow · HubSpot

---

### Playbook 3 — The Intellectual Centerpiece

## AI as Digital Labor

**Software is becoming workforce.**

You are no longer charging for *access.* You are charging for *executed work.*

<div class="d-row">
  <div class="d-card"><div class="d-n">8,000+</div><div class="d-l">Agentforce deals closed by Salesforce — half paid</div></div>
  <div class="d-card"><div class="d-n">$1B+</div><div class="d-l">Salesforce Data Cloud &amp; AI annual contract value</div></div>
  <div class="d-card"><div class="d-n">$2</div><div class="d-l">Per external agent conversation — Agentforce pricing</div></div>
  <div class="d-card"><div class="d-n">$0.99</div><div class="d-l">Per resolved outcome — Intercom Fin pricing</div></div>
</div>

<div class="callout"><p>"AI products are <em>implicitly</em> competing against <strong>payroll.</strong>" <br/>Enterprises benchmark AI spend against headcount, not software budgets.</p></div>

---

### Playbook 4

## AI as Infrastructure

<div class="stack">
  <div class="sl">Models — GPT-4o, Gemini, Claude, Llama</div>
  <div class="sl">Orchestration — LangChain, LlamaIndex, custom</div>
  <div class="sl">Memory &amp; Grounding</div>
  <div class="sl">Observability &amp; Evals</div>
  <div class="sl">Governance &amp; Compliance</div>
  <div class="sl">Agent Runtime</div>
  <div class="sl top">Applications &amp; Workflow Systems</div>
</div>

**"The platform becomes the product."** Databricks · Snowflake · OpenAI · Azure AI

---

### Playbook 5

## AI as Outcomes

<div class="kpis">
  <div class="kc"><div class="kc-metric">↓ Resolution time</div><div class="kc-label">Support cases closed without human touch</div></div>
  <div class="kc"><div class="kc-metric">↑ Claims processed</div><div class="kc-label">Per analyst, per shift, without headcount growth</div></div>
  <div class="kc"><div class="kc-metric">↑ Sales conversion</div><div class="kc-label">AI-scored leads routed to right reps</div></div>
  <div class="kc"><div class="kc-metric">↓ Onboarding time</div><div class="kc-label">Time-to-first-value cut by intelligent guidance</div></div>
</div>

<div class="callout"><p>"Customers buy <strong>outcomes</strong>. Not models."</p></div>

Zendesk: priced on *verified automated resolutions* · Hardest to operationalise · Strongest moat

---

### Section 3 — The Real Shifts

## The Hidden Moat

<div class="ice-above">
  <div class="ice-lbl vis">Visible — What everyone copies</div>
  <div class="tags">
    <div class="tag v">Model quality</div>
    <div class="tag v">Chatbot UI</div>
    <div class="tag v">Prompt library</div>
    <div class="tag v">AI branding</div>
    <div class="tag v">Feature checklist</div>
  </div>
</div>
<div class="ice-below">
  <div class="ice-lbl hid">Below the surface — Where the real moat is built</div>
  <div class="tags">
    <div class="tag h">Proprietary workflows</div>
    <div class="tag h">Customer trust</div>
    <div class="tag h">Operational integration</div>
    <div class="tag h">Customer data &amp; context</div>
    <div class="tag h">Governance &amp; audit</div>
    <div class="tag h">Evaluation loops</div>
    <div class="tag h">Distribution</div>
    <div class="tag h">Switching cost</div>
  </div>
</div>

**"The moat is rarely the model."** Foundation models commoditise rapidly. *Workflow context compounds.*

---

### The New Scope

## The New Product Stack

PMs now own layers they never had to think about before.

<div class="stack" style="margin-top:16px">
  <div class="sl">Model selection &amp; inference cost</div>
  <div class="sl sl-new">Evaluation loops &amp; quality gates</div>
  <div class="sl sl-new">Failure modes, fallbacks &amp; orchestration</div>
  <div class="sl sl-new">Trust, governance &amp; compliance posture</div>
  <div class="sl sl-new">Outcome definition &amp; pricing model</div>
  <div class="sl top">User experience, features &amp; distribution</div>
</div>

**Responsibilities that moved onto the PM's plate with AI.**

---

## The New UX

<div class="cols">
  <div class="col">
    <div class="col-hdr old">Old model</div>
    <div class="col-row">Menus &amp; forms</div>
    <div class="col-row">Explicit clicks</div>
    <div class="col-row">User initiates everything</div>
    <div class="col-row">Dashboards to interpret</div>
    <div class="col-row">Software waits</div>
  </div>
  <div class="col">
    <div class="col-hdr new">Emerging model</div>
    <div class="col-row hi">Intent → action loops</div>
    <div class="col-row hi">Proactive systems</div>
    <div class="col-row hi">AI coordinates &amp; initiates</div>
    <div class="col-row hi">Outcomes surfaced, not data</div>
    <div class="col-row hi">Software acts</div>
  </div>
</div>

<div class="callout"><p>"Interfaces become conversations. Then <em>disappear.</em>"</p></div>

---

### Section 4 — Practical Framework

## 5 Questions Every PM Should Ask

<div class="q-list">
  <div class="q-row"><div class="q-n">1</div><div class="q-t">What <strong>human labour</strong> are we augmenting?</div></div>
  <div class="q-row"><div class="q-n">2</div><div class="q-t">What becomes the <strong>monetisable unit</strong> — access, work, or results?</div></div>
  <div class="q-row"><div class="q-n">3</div><div class="q-t">Is the value <strong>recurring</strong> or episodic?</div></div>
  <div class="q-row"><div class="q-n">4</div><div class="q-t">Does this create <strong>switching costs</strong> that compound over time?</div></div>
  <div class="q-row"><div class="q-n">5</div><div class="q-t">If <strong>chat disappears</strong>, where is the value?</div></div>
</div>

---

### Anti-Patterns

## Common Failure Modes

<div class="w-list">
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">AI feature theatre — sparkles shipped with no workflow impact</div></div>
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">No workflow integration — assistant sits beside the real work, not inside it</div></div>
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">No evaluation loops — you cannot improve what you do not measure</div></div>
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">Unsustainable inference economics — "unlimited AI" silently destroys gross margin</div></div>
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">No trust or governance layer — blocks enterprise rollout every time</div></div>
  <div class="w-row"><div class="w-ico">✕</div><div class="w-t">Pricing disconnected from value — charging on compute the customer cannot map to business impact</div></div>
</div>

---

<!-- _class: close -->

<p>"The future will not belong to companies that merely <strong>add AI.</strong><br><br>It will belong to those that <strong>redesign value creation</strong> around intelligence."</p>

---

<!-- _class: final -->

# "What exactly are customers<br>willing to pay<br>*intelligence* for?"

<p>Product Tank Chandigarh &nbsp;·&nbsp; May 2026</p>
