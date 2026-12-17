---
title: Watched folders
description: "NomaUBL's watched folders pick up JD Edwards PDF / XML outputs from mounted directories, convert PDFs to XML in parallel and run one batch per document template. Set up in Settings → Jobs & inbound → Watched folders, scheduled as a batch job, scanned now from Documents to process (including a catch-up for one day or one file) or from the command line."
keywords: [NomaUBL, watched folders, watch-folders, PDF pickup, pdf2xml, batch, scheduler, mounted share, overlap window, catch-up, missing PDF, reprocess, JD Edwards, SAP, NetSuite, custom ERP]
---

# Watched folders

The **watched folders** let NomaUBL fetch source documents straight from directories — typically the network share where JD Edwards drops its report outputs — instead of waiting for files to be pushed into the input folder. Each run lists the configured folders, keeps the new files, **converts PDFs to XML in parallel** (XML and UBL files are copied as is) into the document template's input folder, then runs **one batch per template** — the single-JVM batch for an XML or PDF template, the per-file loop for a UBL template.

Access: **Setup → Administration → Settings**, area **Jobs & inbound → Watched folders**. The folders are set up here; a batch job of [Scheduled jobs](../sync/scheduled-jobs/overview.md) scans them on a schedule, and [Sync → Documents to process](../sync/fetch-input.md#watched-folders) scans them now. The configuration ships empty: nothing runs until a folder is set up and a job is scheduled.

---

## At a glance

<svg viewBox="0 0 1200 396" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="wfs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="wfs-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="wfs-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="wfs-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="14" width="760" height="352" rx="14" fill="url(#wfs-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="78" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="279.0" y="44.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Settings</text>
  <text x="330" y="45" fill="#94a3b8" fontSize="10.5" fontFamily="system-ui, sans-serif">Jobs &amp; inbound</text>
  <text x="420.32" y="45" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">›  Watched folders</text>
  <text x="240" y="80" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conversions at once</text>
  <rect x="410" y="66" width="60" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="420" y="80.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">4</text>
  <rect x="240" y="98" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="273.0" y="112.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Scan now</text>
  <rect x="240" y="134" width="230" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="355.0" y="148.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">+ New</text>
  <rect x="240" y="166" width="230" height="46" rx="8" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="250" y="185" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">#1 /data/mnt/jde_outputs</text>
  <text x="250" y="201" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">R42565_?????.pdf → invoices</text>
  <rect x="420" y="194" width="40" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="440.0" y="204.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">AUTO</text>
  <rect x="240" y="218" width="230" height="46" rx="8" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="250" y="237" fill="#e2e8f0" fontSize="9.5" fontWeight="700" fontFamily="ui-monospace, monospace">#2 /data/in/credit_notes</text>
  <text x="250" y="253" fill="#94a3b8" fontSize="8.5" fontFamily="ui-monospace, monospace">CN_????.xml → credit_notes</text>
  <rect x="420" y="246" width="40" height="14" rx="7.0" fill="rgba(255,255,255,0.06)" stroke="#334155" strokeWidth="1"/>
  <text x="440.0" y="256.2" fill="#94a3b8" fontSize="8" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">AUTO</text>
  <rect x="486.0" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="502.0" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="515.0" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">FOLDER</text>
  <text x="496.0" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">/data/mnt/jde…</text>
  <rect x="606.5" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="622.5" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="635.5" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">DOCUMENT</text>
  <text x="616.5" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">invoices</text>
  <rect x="727.0" y="134" width="112.5" height="50" rx="9" fill="rgba(74,158,255,0.10)" stroke="#4a9eff" strokeWidth="1.3"/>
  <circle cx="743.0" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="756.0" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">SCAN</text>
  <text x="737.0" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">Since the last scan</text>
  <rect x="847.5" y="134" width="112.5" height="50" rx="9" fill="rgba(255,255,255,0.03)" stroke="#334155" strokeWidth="1"/>
  <circle cx="863.5" cy="151" r="7" fill="none" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="876.5" y="154" fill="#4a9eff" fontSize="8.5" fontWeight="700" letterSpacing="0.05em" fontFamily="system-ui, sans-serif">BATCH</text>
  <text x="857.5" y="172" fill="#e2e8f0" fontSize="9.5" fontFamily="system-ui, sans-serif">AUTO · As the tem…</text>
  <text x="486" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILES TAKEN</text>
  <rect x="486" y="218" width="474" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="496" y="232.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">Since the last scan</text>
  <text x="486" y="264" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">OVERLAP (HOURS)</text>
  <rect x="486" y="270" width="231.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="496" y="284.5" fill="#94a3b8" fontSize="10" fontFamily="system-ui, sans-serif">2</text>
  <text x="729.0" y="264" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">LAST SCAN</text>
  <rect x="729.0" y="270" width="231.0" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="739.0" y="284.5" fill="#94a3b8" fontSize="10" fontFamily="ui-monospace, monospace">2026-11-25T05:00:00Z</text>
  <rect x="486" y="311" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M488.5,316.5 L490.8,318.8 L494.8,314" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="503" y="320" fill="#cbd5e1" fontSize="10" fontFamily="system-ui, sans-serif">Must be mounted</text>
  <text x="486" y="340" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">An unmounted share is said, not read as empty.</text>
  <rect x="20" y="60" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="75" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Conversions at once</text>
  <text x="30" y="88" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">PDFs converted together</text>
  <line x1="200" y1="77.0" x2="236" y2="77" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="20" y="110" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="125" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Scan now</text>
  <text x="30" y="138" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens Documents to process</text>
  <line x1="200" y1="127.0" x2="240" y2="109" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One card per folder</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">directory, pattern → template</text>
  <line x1="200" y1="217.0" x2="240" y2="189" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="120" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="135" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Four stages</text>
  <text x="1010" y="148" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Folder · Document · Scan · Batch</text>
  <line x1="1000" y1="137.0" x2="960" y2="159" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="220" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="235" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Scan window</text>
  <text x="1010" y="248" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">overlap and last scan</text>
  <line x1="1000" y1="237.0" x2="960" y2="281" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
  <rect x="1000" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Must be mounted</text>
  <text x="1010" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">for network shares</text>
  <line x1="1000" y1="317.0" x2="606" y2="316" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#wfs-arrow)"/>
</svg>

---

## Folders \{#folders\}

The page starts with **Conversions at once** — how many PDFs are converted together (blank: NomaUBL's default, `4`); the batch itself keeps its own threads. Below, the folders are listed as cards: `#1` and the directory, then *pattern → template*, the batch mode as a badge. **+ New** adds a folder at the end, **Copy** and **Remove** act on the folder picked, **Scan now** opens [Documents to process](../sync/fetch-input.md#watched-folders).

The folder picked opens in four stages — **Folder**, **Document**, **Scan** and **Batch** —, each summed up in a few words (the directory, the template, the files taken, the mode and the platform choice). Each field carries its help line. The save goes through NomaUBL's own checks: a directory and a template on each folder.

### Folder

| Field | Description |
|---|---|
| **Directory** | The folder to scan — a mounted share or a local folder (e.g. `/data/mnt/jde_outputs`); `%APP_HOME%` / `%ENV%` accepted. When it **is** the template's own input folder, the folder is a plain trigger of its batch — see [Input folder mode](#input-folder-mode). |
| **Pattern** | File-name glob of the files to pick up (e.g. `R42565_*`). Defaults to `*.xml` on the template's input folder. |

### Document

| Field | Description |
|---|---|
| **Document template** | The document the files are processed with — XML, PDF and UBL templates are all supported. |
| **Manifest** | JD Edwards PDF only: optional pdf2xml manifest (a JD Edwards XML sample). Empty: data items read by alias. |

### Scan

| Field | Description |
|---|---|
| **Files taken** | **Since the last scan** *(default)*: files newer than the last scan minus the overlap. **Every file**: every matching file whatever its date, with no watermark — the check against already processed files alone prevents a second run. |
| **Overlap (hours)** | *Since the last scan* only — rescan window below the last scan (default `2`); a failed file is retried while it stays inside it. |
| **Last scan** | *Since the last scan* only — the watermark written by every run except a [catch-up run](#catch-up) (UTC instant). Clear it or type a date (`yyyy-MM-dd`, `yyyy-MM-ddTHH:mm:ss` in server time, or an ISO instant) to scan again from that point; a first scan without one takes only the overlap. |
| **Must be mounted** | When ticked, the directory must be a mounted share — an unmounted mount point is reported instead of being read as empty. |

### Batch

The options of the template's batch, as on a scheduled batch over *The template's folder*:

| Field | Description |
|---|---|
| **Mode** | Processing mode of an XML batch: `AUTO` *(default, resolved per document)*, `SINGLE`, `BURST` or `UBL`. |
| **Platform** | **As the template says** *(default)*, **Y — forced (UBL templates)** or **N — skipped**. |
| **Replace what exists** | A file already processed is taken again. Avoid it with *Every file* unless the files are removed after processing. A [scan run now](#run-now) can decide otherwise for one run. |

Folders feeding the **same template** must carry the same batch options: the first folder wins, and a mismatch is logged.

---

## How a run works \{#how-a-run-works\}

<svg viewBox="0 0 1000 300" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="wf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
  </defs>
  <rect x="20" y="70" width="200" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="120" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Watched folder</text>
  <text x="120" y="122" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">/data/mnt/jde_outputs</text>
  <text x="120" y="142" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">pattern R42565_&#42;</text>
  <text x="120" y="170" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">new since last scan − overlap</text>
  <text x="120" y="188" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">already processed → skipped</text>

  <line x1="222" y1="145" x2="300" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="304" y="70" width="200" height="150" rx="12" fill="#0d1220" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="404" y="98" fill="#4a9eff" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Conversion</text>
  <text x="404" y="124" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">PDF → XML (pdf2xml)</text>
  <text x="404" y="142" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">in parallel</text>
  <text x="404" y="170" fill="#64748b" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">XML copied as is</text>

  <line x1="506" y1="145" x2="584" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="588" y="70" width="180" height="150" rx="12" fill="#0d1220" stroke="#334155" strokeWidth="1.2"/>
  <text x="678" y="98" fill="#cbd5e1" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Template input</text>
  <text x="678" y="124" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="ui-monospace, monospace">dirInput/invoices</text>

  <line x1="770" y1="145" x2="828" y2="145" stroke="#94a3b8" strokeWidth="1.4" markerEnd="url(#wf-arrow)"/>

  <rect x="832" y="70" width="148" height="150" rx="12" fill="rgba(50,215,75,0.06)" stroke="rgba(50,215,75,0.45)" strokeWidth="1.2"/>
  <text x="906" y="98" fill="#4ade80" fontSize="12" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Batch</text>
  <text x="906" y="124" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">one per template</text>
  <text x="906" y="142" fill="#cbd5e1" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">UBL · PDF · PA</text>
</svg>

1. **List** — every folder is listed for files matching its pattern — newer than *last scan − overlap*, or all of them with *Every file*. A folder scanned for the first time, without a date, only takes the overlap window — use a backfill date for history.
2. **Filter** — files already processed (source file name found in the archive) or already waiting as XML in the template's input folder are dropped, unless replace applies — the folder's setting, or the **Replace** choice of the run.
3. **Convert** — PDFs are converted to XML in parallel into the template's input folder; XML and UBL files are copied as is. For a [PDF-source template](./documents.md#pdf-extraction), any text PDF goes through the template's PDF extraction settings instead of the JD Edwards converter.
4. **Process** — once every conversion is done, one batch runs per template: the single-JVM batch for an XML or PDF template, with the batch's own parallelism; the per-file loop for a UBL template, failed files being moved to the errors folder.

The last-scan date advances on every run, except a [catch-up run](#catch-up). A file that fails is **retried** while it stays inside the overlap window and reported **by name** — it never blocks the others: inside a batch, a file that fails is marked failed and moved to the errors folder while the other files finish.

**One batch at a time.** A template's batch locks its input folder for its whole duration, so a second batch cannot start on the same files. A manual or scheduled scan that finds the folder locked still converts the new files, leaves the batch to the running one and says so in its log.

### Input folder mode \{#input-folder-mode\}

A folder whose **Directory is the template's own input folder** is a plain batch trigger: no copy, no date, no check against processed files — the batch takes what the folder holds. It is the watched-folder form of a scheduled batch over *The template's folder*.

---

## Scan now \{#run-now\}

**Sync → Documents to process**, source **Watched folders**, scans the saved folders on demand — one folder or all, a date window, one file, replace or not, a dry run first. Its fields apply to that run only and are never saved: see [Watched folders](../sync/fetch-input.md#watched-folders) on that page. The run goes on in NomaUBL's background; its log says when the run's **Replace** differs from a folder's setting.

### Catch-up run \{#catch-up\}

A scan with an **Until** date or **One file** picks up what the regular scan missed — one day, a missing PDF — without waiting for the next scan and without moving the schedule:

- **The last-scan date is left unchanged**, so the next scheduled scan starts from where it was.
- **Files already processed are still skipped**, unless **Replace** applies. With a file name and **Replace**, a PDF converted wrongly is processed again even though it was already processed. An invoice already sent to the platform or processed by it keeps its usual protection — see [A new run of the source](../application/invoices.md#source-rerun).
- Dates and file apply to *Every file* folders too. A folder in [input folder mode](#input-folder-mode) ignores them: its batch takes the whole folder.
- An **Until** date earlier than **Since**, or a file name with a path, is refused.

---

## Scheduling and command line

- **Scheduled** — on **Sync → [Scheduled jobs](../sync/scheduled-jobs/overview.md)**, **New job → Batch**, source **The watched folders**, run **Every** *N* minutes or **Or every day at** a fixed time. The job targets one **Folder** or *Every folder*. The sources *BI Publisher (JD Edwards)* and *The template's folder* remain available. The scheduled job always runs with each folder's own settings.
- **Command line** — `nomaubl.sh watch-folders <env> [--folder N] [--since <date>] [--until <date>] [--file <name>] [--replace|--no-replace] [--dry-run] [--no-process]` — see [`watch-folders`](./command-line.md#watch-folders).
- **API** — `POST /api/watch-folders/run`.

---

## Tips & best practices

- **Keep the overlap larger than the copy time.** A file still being written when the scan passes is picked up on the next run as long as it stays inside the window.
- **Tick *Must be mounted* on network shares.** An unmounted share otherwise looks like an empty folder and nothing is processed, silently.
- **Start with a dry run.** It shows exactly which files a new folder would pick up before anything is converted.
- **Pick up a missing PDF by its name.** **One file** with **Since** and **Until** set to its drop day targets it without touching the schedule; add **Replace** to reprocess a PDF converted wrongly.
- **Give one template one set of batch options.** Two folders feeding the same template with different options are processed with the first folder's options.
