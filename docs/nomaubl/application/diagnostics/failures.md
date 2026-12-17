---
title: Failures
description: "The Failures screen of NomaUBL's diagnostics lists every failure of the period with one shape — validation findings, platform rejections, send and import failures, processing failures per file, failed job runs — unresolved only by default, grouped by day, each opening its error detail and leading to the invoice, the file's processing log, the job's run or the rule's events."
keywords: [NomaUBL, failures, diagnostics, validation errors, PA rejection, send failure, import failure, processing failure, job failure, unresolved, troubleshooting, JD Edwards, SAP, NetSuite, custom ERP]
---

# Failures

The **Failures** screen of [Diagnostics](./overview.md) answers one question: *what failed, and is it still open?* It reads the stores where failures are recorded — validation findings, lifecycle events of the error statuses, the per-file rows of the processing log, the job runs — and shows them **in one list with the same columns**, newest first.

Access: **IT → Diagnostics → Failures**. The screen opens on the last 30 days.

---

## At a glance

<svg viewBox="0 0 1200 418" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="dgf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="dgf-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="dgf-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="dgf-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="378" rx="14" fill="url(#dgf-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="48" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Failures</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Every failure of the period in one list, whatever its source: validation, rejection, sending, processing, job.</text>
  <rect x="240" y="80" width="100" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="94.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Last 30 days ▾</text>
  <rect x="352" y="86" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M354.5,91.5 L356.8,93.8 L360.8,89" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="369" y="95" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Unresolved only</text>
  <rect x="240" y="114" width="48" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="264.0" y="126.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">All 50</text>
  <rect x="294" y="114" width="83" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="335.5" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validation 38</text>
  <rect x="383" y="114" width="68" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="417.0" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Failure 10</text>
  <rect x="457" y="114" width="73" height="18" rx="9.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="493.5" y="126.2" fill="#94a3b8" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejection 2</text>
  <rect x="240" y="142" width="300" height="236" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="160" fill="#94a3b8" fontSize="9.5" fontWeight="700" fontFamily="system-ui, sans-serif">Yesterday</text>
  <text x="528" y="160" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">13</text>
  <rect x="248" y="168" width="284" height="38" rx="7" fill="rgba(74,158,255,0.08)" stroke="#4a9eff" strokeWidth="1"/>
  <rect x="256" y="179" width="72" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="292.0" y="190.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejection</text>
  <text x="338" y="184" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <text x="338" y="198" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Yesterday, 10:21 · invoices</text>
  <rect x="248" y="212" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="223" width="72" height="16" rx="8.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="292.0" y="234.2" fill="#fb923c" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Failure</text>
  <text x="338" y="228" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00118</text>
  <text x="338" y="242" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Yesterday, 10:21 · invoices</text>
  <rect x="248" y="256" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="267" width="72" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="292.0" y="278.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Validation</text>
  <text x="338" y="272" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00117</text>
  <text x="338" y="286" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Yesterday, 10:20 · credit_notes</text>
  <rect x="248" y="300" width="284" height="38" rx="7" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <rect x="256" y="311" width="72" height="16" rx="8.0" fill="rgba(168,85,247,0.18)" stroke="rgba(168,85,247,0.40)" strokeWidth="1"/>
  <text x="292.0" y="322.2" fill="#c084fc" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Job</text>
  <text x="338" y="316" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="ui-monospace, monospace">Status retrieval</text>
  <text x="338" y="330" fill="#94a3b8" fontSize="8" fontFamily="system-ui, sans-serif">Yesterday, 06:00</text>
  <rect x="550" y="142" width="410" height="236" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="562" y="162" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="ui-monospace, monospace">FA-2026-00123</text>
  <rect x="562" y="170" width="58" height="16" rx="8.0" fill="rgba(255,69,58,0.18)" stroke="rgba(255,69,58,0.40)" strokeWidth="1"/>
  <text x="591.0" y="181.2" fill="#f87171" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejection</text>
  <rect x="624" y="170" width="53" height="16" rx="8.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="650.5" y="181.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Rejected</text>
  <rect x="562" y="194" width="102" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="613.0" y="208.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Open the invoice</text>
  <rect x="670" y="194" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="723.5" y="208.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">Ask the assistant</text>
  <rect x="562" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="570" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DOC</text>
  <text x="570" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">1042</text>
  <rect x="660.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="668.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">COMPANY</text>
  <text x="668.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">00001</text>
  <rect x="758.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="766.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TEMPLATE</text>
  <text x="766.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="856.0" y="226" width="92.0" height="38" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="864.0" y="240" fill="#64748b" fontSize="7.5" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LEVEL</text>
  <text x="864.0" y="256" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Error</text>
  <text x="562" y="284" fill="#4a9eff" fontSize="8" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">MESSAGE</text>
  <text x="562" y="298" fill="#cbd5e1" fontSize="8.5" fontFamily="system-ui, sans-serif">REJ_SEMAN — buyer electronic address unknown in the directory</text>
  <rect x="20" y="74" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="89" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Period, unresolved only</text>
  <text x="30" y="102" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">leaves out what moved on</text>
  <line x1="200" y1="91.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A chip per kind</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">with its count</text>
  <line x1="200" y1="147.0" x2="240" y2="123" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="20" y="190" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="205" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Grouped by day</text>
  <text x="30" y="218" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">newest first</text>
  <line x1="200" y1="207.0" x2="248" y2="160" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="1000" y="180" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="195" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">What follows</text>
  <text x="1010" y="208" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">invoice, file's log, job's run, rule</text>
  <line x1="1000" y1="197.0" x2="777" y2="205" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">The failure</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">message, level, rule</text>
  <line x1="1000" y1="297.0" x2="948" y2="294" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#dgf-arrow)"/>
</svg>

---

## The kinds of failure

| Kind | Read from | *Concerning* shows |
|---|---|---|
| **Validation** | The validation findings of the invoice (XSD, Schematron, house rules). | Invoice number |
| **Rejection** | Lifecycle events in a status of the *errorBusiness* group — by default refused, disputed, suspended, partially approved, routing error. | Invoice number |
| **Failure** | Lifecycle events in a status of the *errorTech* group — by default rejected (`213`), send failed, validation failed, import failed. | Invoice number |
| **Processing** | The per-file rows of the processing log that ended in error. | File name |
| **Job** | The failed runs of a [scheduled job](../../sync/scheduled-jobs/overview.md). | Job name |

The status groups come from the [status catalogue](../../configuration/system/statuses.md), so a status added to *errorTech* or *errorBusiness* appears here without further setting.

---

## Reading the failures \{#reader\}

The screen opens in the **Reader** view: the failures grouped by **day**, newest first; chips count them per **kind** (and resolved, when *Unresolved only* is off). Each card gives what the failure concerns, when it happened and its document. A failure picked is read on the right — its kind, the invoice's status, its key facts and its message — with the row's actions above.

The **Table** view shows the same failures as a grid:

| Column | Description |
|---|---|
| **On** | Time of the finding or event. |
| **Kind** | One of the five kinds above. |
| **Concerning** | Invoice number, file name or job name. |
| **DOC** / **DCT** / **Company** / **Invoice number** | The invoice, for the invoice-linked kinds. |
| **File** | The file, for a processing failure. |
| **Job** | The job, for a job failure. |
| **Template** | The document the failure belongs to. |
| **Status** | Current status of the invoice. |
| **Level** | Severity of the finding or event. |
| **Rule** | Validation rule identifier, when there is one. |
| **Message** | The error message. |
| **Resolved** | Whether the failure has since been resolved. |

A failure opens its **Error detail** — every field above in one form. The row's menu leads on: *Open the invoice*, *This file's processing log*, *Its run in Scheduled jobs*, *This rule's events*, *Ask the assistant* — see [Following an error](./overview.md#diagnostics-menu).

---

## Unresolved only \{#unresolved\}

**Unresolved only**, at the top, is on by default. It leaves out the failures the invoice, file or job has since moved past: the invoice left the error statuses or moved on from the event's status, or a later successful run exists for the file or the job.

The failures are read page by page and stay newest first — see [Paged by NomaUBL](./overview.md#diagnostics-paging).

---

## Access

The e-invoicing reader, operator and administrator roles, and the developer role, read the failures. See [Roles](../../configuration/security/roles.md).

---

## Tips & best practices

- **Read it every morning with Unresolved only on.** What remains is what needs a person.
- **Turn Unresolved only off to audit a period.** Resolved failures show how often a rule or a platform fault came back.
- **Follow the row's menu.** The invoice window carries the fix (edit, fix buyer, resend, reprocess); the processing log shows why a file failed; the job's run shows what it wrote.
