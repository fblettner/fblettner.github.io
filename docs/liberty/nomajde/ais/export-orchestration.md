---
title: Export as an orchestration
description: "Nomajde writes a JD Edwards endpoint of the AIS connector — a form filled, grid lines added, a button pressed, or a record added through its list — as an Orchestrator Studio orchestration: the service request and the orchestration that runs it, an input per variable, the grid as an array; downloaded as two XML files or one zip, imported into JD Edwards from Liberty (experimental), or made by the AI assistant from a card that also adds the endpoint that runs it."
keywords: [Nomajde, JD Edwards, JDE E1, Orchestrator Studio, orchestration, service request, AIS, export, Export…, import, AddSalesOrder, P4210, W4210A, AI assistant, experimental]
---

# Export as an orchestration

An endpoint of the AIS connector that **enters something** in JD Edwards — a form filled, grid lines added, a button pressed, or a record added through its list — can be written as a **JD Edwards orchestration**: the two files the Orchestrator Studio imports, the **service request** and the **orchestration** that runs it. JD Edwards then runs the same entry as its own orchestration, and Liberty calls it like any other.

The files follow the Studio's own export format (tools 9.2.26.2) and were tested against it: a generated orchestration, imported and run, created a sales order with two lines in one call.

Access: **Liberty Next → Data → Connectors**, connector `ais_connection`, tab **Endpoints**, the endpoint, **Export…** — or ask the [AI assistant](#assistant).

---

## At a glance

<svg viewBox="0 0 1200 462" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="njex-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="njex-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="njex-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="njex-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="408" rx="14" fill="url(#njex-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Export form_P4210_W4210A_add_row</text>
  <text x="240" y="66" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The endpoint as a service request and the orchestration that runs it, an input per variable.</text>
  <rect x="240" y="78" width="720" height="26" rx="6" fill="rgba(50,215,75,0.08)" stroke="rgba(50,215,75,0.40)" strokeWidth="1"/>
  <text x="252" y="95" fill="#4ade80" fontSize="9" fontFamily="system-ui, sans-serif">Import ServiceRequests/SREQ_AddSalesOrder.xml first, then Orchestrations/ORCH_AddSalesOrder.xml.</text>
  <text x="240" y="126" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">FILES</text>
  <rect x="240" y="134" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="152" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ServiceRequests/SREQ_AddSalesOrder.xml</text>
  <rect x="884" y="137" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="917.0" y="151.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Download</text>
  <rect x="240" y="166" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="184" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">Orchestrations/ORCH_AddSalesOrder.xml</text>
  <rect x="884" y="169" width="66" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="917.0" y="183.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Download</text>
  <text x="240" y="212" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IMPORT INTO THE ORCHESTRATOR STUDIO · EXPERIMENTAL</text>
  <text x="240" y="228" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Through the Studio's own import — a service Oracle does not document. Checked first.</text>
  <rect x="240" y="238" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="256" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">SREQ_AddSalesOrder</text>
  <rect x="480" y="243" width="33" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="496.5" y="255.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">new</text>
  <rect x="240" y="270" width="720" height="28" rx="6" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="252" y="288" fill="#cbd5e1" fontSize="9.5" fontFamily="ui-monospace, monospace">ORCH_AddSalesOrder</text>
  <rect x="480" y="275" width="33" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="496.5" y="287.2" fill="#4a9eff" fontSize="9" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">new</text>
  <rect x="240" y="306" width="720" height="26" rx="6" fill="rgba(74,158,255,0.08)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="252" y="323" fill="#4a9eff" fontSize="9" fontFamily="system-ui, sans-serif">Ready: imported as JDE_AIS, who will own them.</text>
  <rect x="240" y="342" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="265.0" y="356.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Check</text>
  <rect x="298" y="342" width="218" height="22" rx="5" fill="url(#njex-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="407.0" y="356.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Import into the Orchestrator Studio</text>
  <line x1="220" y1="382" x2="980" y2="382" stroke="#1f2937" strokeWidth="1"/>
  <rect x="871" y="394" width="89" height="22" rx="5" fill="url(#njex-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="915.5" y="408.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Download all</text>
  <rect x="813" y="394" width="50" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="838.0" y="408.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Close</text>
  <rect x="761" y="394" width="44" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="783.0" y="408.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Back</text>
  <rect x="20" y="76" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="91" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Import order</text>
  <text x="30" y="104" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the service request first</text>
  <line x1="200" y1="93.0" x2="240" y2="91" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Two files</text>
  <text x="30" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">or one zip, as chosen</text>
  <line x1="200" y1="157.0" x2="240" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="290" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="305" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Checked first</text>
  <text x="30" y="318" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">nothing created</text>
  <line x1="200" y1="307.0" x2="240" y2="270" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="20" y="400" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="415" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Check</text>
  <text x="30" y="428" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">how the Studio reads each file</text>
  <line x1="200" y1="417.0" x2="240" y2="353" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="140" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="155" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Download</text>
  <text x="1010" y="168" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one file, or all of them</text>
  <line x1="1000" y1="157.0" x2="950" y2="148" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="210" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="225" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Experimental</text>
  <text x="1010" y="238" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the import, a switch</text>
  <line x1="1000" y1="227.0" x2="960" y2="224" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="280" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="295" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">State per object</text>
  <text x="1010" y="308" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">new · exists already · refused</text>
  <line x1="1000" y1="297.0" x2="520" y2="286" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
  <rect x="1000" y="358" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="373" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Import</text>
  <text x="1010" y="386" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">as the connector's account</text>
  <line x1="1000" y1="375.0" x2="516" y2="353" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#njex-arrow)"/>
</svg>

---

## What is written \{#what\}

| Part | Content |
|---|---|
| **The service request** `SREQ_<name>` | The forms the endpoint runs, in the order a user goes through them. An edit form is opened **through the list that opens it**, as a user does (P4210: W4210E, **Add**, then W4210A): opened on its own, a JD Edwards form may miss what its list gives it — dates, defaults. |
| **The orchestration** `ORCH_<name>` | Runs the service request: **one input per variable** of the endpoint, named in words from its label (`Branch_Plant`) and handed to the service request by name; the grid as **an array** the step loops over, so one call adds several lines; an input `<APP>_Version` per application — the version the forms run, the endpoint's when none is given. A date input is typed as a date. |

What no export of the Studio has shown yet is refused, saying so: grid filters, a row selected, values from a calling form, what a form returns, a record changed or deleted. An endpoint that only reads is not an orchestration.

---

## Export… \{#export\}

**Export…**, beside an endpoint in the connector's editor, writes the endpoint **as it is edited**. First the options:

| Option | Default | Meaning |
|---|---|---|
| **Name** | the endpoint's name | The orchestration is `ORCH_<name>`, its service request `SREQ_<name>`. |
| **Opened through** | the list and its **Add** button, when the endpoint's form is an edit form | The list that opens the form, or *On its own (the form opened directly)*. |
| **Object names end with** | the suffix found on the server | The end of the customer's own orchestrations' object names (`ORC_2612040001CUST`: `CUST`). |
| **System code** | `55` | A customer's system code, 55 to 59. |
| **Written as** | *Two XML files* | *Two XML files (import the service request first)*, or *One zip (for a Studio whose Import takes zips)*. |

**Write the files** lists them, each with **Download**, and **Download all**. In the Orchestrator Studio, **Import** the **service request first**, then the orchestration. The Studio's own Import refuses a zip on a Mac (it expects the type Windows gives a zip): import the two XML files, from Windows, or from Liberty.

---

## Import from Liberty \{#import\}

:::warning[Experimental]
The import goes through the Studio's own import page — a service Oracle does not document, which a tools release may change (read from the Studio, tools 9.2.26.2).
:::

When the export's switch **Also import into the other tool (experimental)** is on — in the connector's editor, with the exports — the files written are followed by **Import into the Orchestrator Studio**:

1. **Check** says how the Studio reads each object — *new*, *exists already*, *refused* — and creates nothing: *Ready: imported as …, who will own them*.
2. **Import into the Orchestrator Studio**, once every object is new, imports the service request then the orchestration, signed in with the **AIS connector's account**, who owns them.

From **Export…**, an object that exists already is never replaced: change the name and check again.

---

## With the AI assistant \{#assistant\}

The assistant follows the procedure **Turn an endpoint into an orchestration**. It finds the endpoint, proposes a **short business name** — `AddSalesOrder`, never the endpoint's technical name — and waits for the answer. Its tool then proposes a card that says what will be created in JD Edwards: the service request and the orchestration, their inputs, the account that will own them, and the endpoint `orch_<name>` added to the connector to run it. Nothing is created before the card is applied.

Applied, the card imports both objects, then adds the endpoint `orch_<name>`, written from what the export wrote — a variable per input, a date input typed as a date. When the endpoint cannot be added, *Create from… → An orchestration* builds it by hand.

**Exported again under the same name, it replaces** — that is how a change of the endpoint reaches JD Edwards. The card then says *Replace in JD Edwards: ORCH_… and SREQ_… (what is there now is overwritten)* and how the inputs change (added, removed, renamed); applied, both objects are imported again over the existing ones — their object names kept — and the endpoint `orch_<name>` is replaced, what was set on its variables (help, default, lookup) kept. Only an orchestration this tool wrote is replaced: read in JD Edwards' own tables, it must run one step, the service request `SREQ_<name>`; another one of that name — or tables that cannot be read — is refused, saying why. Replacing has not been seen live yet.

Asked for **the files only**, the assistant proposes a card that downloads the two XML files: nothing is created in JD Edwards.

---

## Access \{#access\}

**Export…** belongs to whoever edits the connectors: a developer (`liberty:develop`) or a superuser. The assistant's tool is offered to a developer who also holds `ai:write`, with the assistant's **Write tools** on — see [An application's tool that changes something](../../framework/ai-assistant.md#app-tool-writes). The import runs with the AIS connector's account: its JD Edwards rights decide what the Studio accepts.

---

## Tips & best practices \{#tips\}

- **Name the orchestration by what it does** — `AddSalesOrder`, `AddAddressBookEntry`: the name is what JD Edwards users will see in the Studio.
- **Build the endpoint first, then export it**: try it in the **Test** tab — what it enters there is what the orchestration will enter.
- **Change the endpoint, then export it again under the same name** with the assistant: the card says what is overwritten before anything is.
- **Download the files** where the import is not turned on, and import them by hand, the service request first.

---

## Related

- [Create from…](./create-from.md) — the endpoints exported here, and *An orchestration* for the endpoint that runs one.
- [AI assistant](../ai-assistant.md#playbooks) — the procedures it follows.
- [API endpoints](../../framework/build/api-endpoints.md) — the framework side of an export.
