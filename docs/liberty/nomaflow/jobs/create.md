---
title: Create a job
description: "The Nomaflow job editor, a tab per job: the Job section (id, name and its translations, category, timezone, tags, the applications it belongs to, environment, timeout, what the run log holds, position in the installation, keep on upgrade), the job's named schedules, presets folded to one line and edited in place, the retry policy, alerts, shared parameters, what the user may set when starting the job, the step pipeline — and how unsaved changes are kept."
keywords: [Nomaflow, create job, job editor, job name, category, environment, schedules, timezone, timeout, log level, checks before saving, install_step, override, presets, retry policy, alerts, shared params, user parameters, user_params, for_each, unsaved changes, steps, jobs.toml, Liberty Next]
---

# Create a job

**New job** on the Jobs page, or **Edit** on a job's line, opens the job editor in a tab of its own — *Job · &lt;id&gt;*, one per job edited. **The job is drawn as its flow** — **Start**, a card per step with its kind, its name and what it does, **End** — and what is picked is edited beside it: the job itself at the start, or a step. One **Save** at the top — active once something changed, with *unsaved changes* beside it — writes the whole job to `jobs.toml`, reloads the scheduler and goes back to the Jobs page. See [Checked before it is saved](#checks).

The edits stay in the tab while the user goes to another page and comes back: the tab then carries an orange dot. **Back to jobs**, closing the tab, closing every tab, switching the language or reloading the browser asks first — *Unsaved changes*, with **Lose the changes** or **Stay**. See [Unsaved changes](#unsaved).

Only the jobs that changed are rewritten: the other jobs of `jobs.toml` keep their text as it is — comments, `${…}` references, `step_defaults` —, and the saved job gets its `${…}` references back wherever its value still matches.

---

## At a glance

<svg viewBox="0 0 1320 788" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfed-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfed-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfed-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfed-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="880" height="744" rx="14" fill="url(#nfed-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <text x="240" y="46" fill="#4a9eff" fontSize="13" fontFamily="system-ui, sans-serif">⛓</text>
  <text x="262" y="44" fill="#e2e8f0" fontSize="13" fontWeight="700" fontFamily="system-ui, sans-serif">Job · nomasx1-collect-all</text>
  <text x="262" y="60" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Job-level settings + the step pipeline</text>
  <line x1="220" y1="74" x2="1100" y2="74" stroke="#1f2937" strokeWidth="1"/>
  <rect x="240" y="88" width="100" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="290.0" y="102.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">← Back to jobs</text>
  <rect x="1028" y="88" width="52" height="22" rx="5" fill="url(#nfed-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="1054.0" y="102.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">Save</text>
  <text x="1018" y="103" fill="#64748b" fontSize="9" textAnchor="end" fontFamily="system-ui, sans-serif">unsaved changes</text>
  <rect x="240" y="124" width="380" height="624" rx="10" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <rect x="254" y="148" width="70" height="26" rx="13" fill="rgba(74,158,255,0.15)" stroke="#4a9eff" strokeWidth="1.4"/>
  <text x="289" y="165" fill="#e2e8f0" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">▶ Start</text>
  <rect x="340" y="138" width="120" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="350" y="152" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="350" y="165" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">JDE_OBJECTS</text>
  <text x="350" y="177" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.security:j_jde_obj…</text>
  <rect x="476" y="138" width="130" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="486" y="152" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="486" y="165" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">JDE_SEC_OBJECTS</text>
  <text x="486" y="177" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.security:j_jde_sec…</text>
  <rect x="280" y="208" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="222" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="290" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SECURITY_USERS</text>
  <text x="290" y="247" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="208" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="222" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="456" y="235" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SECURITY_ROLES</text>
  <text x="456" y="247" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="274" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="288" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="290" y="301" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">SOD_CONFLICT_DETAILS</text>
  <text x="290" y="313" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="274" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="288" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="456" y="301" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">LICENSE_JDE_OUT</text>
  <text x="456" y="313" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="340" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="290" y="354" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="290" y="367" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">REFRESH_VIEWS</text>
  <text x="290" y="379" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">nomasx1.…</text>
  <rect x="446" y="340" width="150" height="46" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="456" y="354" fill="#c084fc" fontSize="7.5" fontWeight="700" fontFamily="system-ui, sans-serif">RUN A FUNCTION</text>
  <text x="456" y="367" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">KEEP_SOD_REVIEW</text>
  <text x="456" y="379" fill="#64748b" fontSize="7.5" fontFamily="ui-monospace, monospace">…</text>
  <rect x="280" y="416" width="60" height="26" rx="13" fill="rgba(50,215,75,0.10)" stroke="rgba(50,215,75,0.5)" strokeWidth="1"/>
  <text x="310" y="433" fill="#4ade80" fontSize="9.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⚑ End</text>
  <rect x="632" y="124" width="448" height="624" rx="10" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="146" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">⛓ Job</text>
  <text x="646" y="164" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ID</text>
  <rect x="646" y="169" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="183.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">nomasx1-collect-all</text>
  <text x="862" y="164" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="862" y="169" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="183.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Collect everything</text>
  <text x="646" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">CATEGORY</text>
  <rect x="646" y="209" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="223.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Daily work ▾</text>
  <text x="862" y="204" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="862" y="224" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">French</text>
  <rect x="912" y="209" width="154" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="922" y="223.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Tout collecter</text>
  <text x="646" y="244" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">DESCRIPTION</text>
  <rect x="646" y="249" width="420" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="263.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Collect everything nomasx1 needs for one application…</text>
  <text x="646" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEZONE</text>
  <rect x="646" y="289" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="303.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Europe/Paris ▾</text>
  <text x="862" y="284" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TAGS</text>
  <rect x="862" y="291" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="892.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">nomasx1 ×</text>
  <rect x="926" y="291" width="60" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="956.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">collect ×</text>
  <rect x="990" y="291" width="46" height="18" rx="9.0" fill="rgba(74,158,255,0.18)" stroke="rgba(74,158,255,0.40)" strokeWidth="1"/>
  <text x="1013.0" y="303.2" fill="#4a9eff" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">main ×</text>
  <text x="646" y="324" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">APPLICATIONS</text>
  <rect x="646" y="329" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="343.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">nomasx1 ×</text>
  <text x="862" y="324" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">ENVIRONMENT</text>
  <rect x="862" y="329" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="343.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">the page's, else the main database</text>
  <text x="646" y="364" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">TIMEOUT (SECONDS)</text>
  <rect x="646" y="369" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="383.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif">14400</text>
  <text x="862" y="364" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">WHAT THE RUN LOG HOLDS</text>
  <rect x="862" y="369" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="872" y="383.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The steps and their figures (usual) ▾</text>
  <text x="646" y="404" fill="#64748b" fontSize="9" letterSpacing="0.04em" fontFamily="system-ui, sans-serif">RUN AT INSTALLATION, IN POSITION</text>
  <rect x="646" y="409" width="204" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="423.5" fill="#475569" fontSize="9" fontFamily="system-ui, sans-serif"></text>
  <rect x="862" y="415" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="879" y="424" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">Keep this job as it is on upgrade</text>
  <line x1="646" y1="442" x2="1066" y2="442" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="460" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▦ Schedules</text>
  <rect x="646" y="470" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="486" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Production nightly</text>
  <text x="786" y="486" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">every day at 02:00 · Security and SoD · jde_prod</text>
  <text x="1054" y="486" fill="#4ade80" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">Active</text>
  <rect x="646" y="498" width="420" height="24" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="656" y="514" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Test weekly</text>
  <text x="786" y="514" fill="#94a3b8" fontSize="8.5" fontFamily="system-ui, sans-serif">every Sunday at 04:00 · jde_test</text>
  <text x="1054" y="514" fill="#64748b" fontSize="8.5" textAnchor="end" fontFamily="system-ui, sans-serif">disabled</text>
  <rect x="646" y="528" width="102" height="20" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="697.0" y="541.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a schedule</text>
  <line x1="646" y1="562" x2="1066" y2="562" stroke="#1f2937" strokeWidth="1"/>
  <text x="646" y="580" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">▤ Presets</text>
  <rect x="646" y="590" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="604" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="604" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Security and SoD</text>
  <text x="760.672" y="604" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">6 steps skipped</text>
  <rect x="646" y="614" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="628" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="628" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Licences</text>
  <text x="718.336" y="628" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">21 steps skipped</text>
  <rect x="646" y="638" width="420" height="20" rx="5" fill="rgba(255,255,255,0.02)" stroke="#1f2937" strokeWidth="1"/>
  <text x="654" y="652" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">›</text>
  <text x="666" y="652" fill="#e2e8f0" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Everything</text>
  <text x="728.92" y="652" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">8 steps run</text>
  <text x="646" y="668" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Retry policy</text>
  <text x="646" y="684" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Alerts</text>
  <text x="646" y="700" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">Shared params</text>
  <text x="646" y="716" fill="#cbd5e1" fontSize="9" fontWeight="700" fontFamily="system-ui, sans-serif">What the user may set when starting it</text>
  <rect x="20" y="130" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="145" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Start = the job</text>
  <text x="30" y="158" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its settings open beside</text>
  <line x1="200" y1="147.0" x2="259" y2="161" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A step card</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">a click opens its fields</text>
  <line x1="200" y1="317.0" x2="280" y2="234" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="82" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="97" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One Save</text>
  <text x="1130" y="110" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">writes the job, back to the list</text>
  <line x1="1120" y1="99.0" x2="1084.0" y2="99" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="150" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="165" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name and category</text>
  <text x="1130" y="178" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">what the lists show</text>
  <line x1="1120" y1="167.0" x2="1066" y2="180" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Environment</text>
  <text x="1130" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the pool its steps work on</text>
  <line x1="1120" y1="267.0" x2="1066" y2="340" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Schedules</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name, when, preset, environment</text>
  <line x1="1120" y1="397.0" x2="1066" y2="482" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="536" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="551" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Add a schedule</text>
  <text x="1130" y="564" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">opens Schedule a job</text>
  <line x1="1120" y1="553.0" x2="806" y2="538" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
  <rect x="1120" y="610" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="625" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Presets, folded</text>
  <text x="1130" y="638" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">name and what each changes</text>
  <line x1="1120" y1="627.0" x2="1066" y2="626" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfed-arrow)"/>
</svg>

---

## The sections \{#sections\}

### Job

| Field | Notes |
|---|---|
| **Id** | Letters, digits, `-` and `_`. Fixed once the job exists — it keys the run history. To rename, **Clone** under the new id — the copy comes without schedules: add them again —, then delete the old job. |
| **Name** | *What the lists show in place of the id: a few words.* — on the Jobs page, the Schedule page, the dashboards' jobs card and the page a user runs the job from. Blank: the id. |
| **Category** | *The group the job is listed under in its application.* Picked among the framework's — *Daily work*, *Data loads*, *Analyses*, *Reports*, *Monitoring*, *Tools*, *Installation and maintenance*, *Demonstration* — and those other jobs already name, or typed for one of your own. Blank: *Other*. See [The Jobs page](./catalog.md#groups). |
| **In the other languages** | The name per language — left blank, the name above is shown. |
| **Description** | Shown on the job's line and on its page. |
| **Timezone** | Picked in the list of time zones (`Europe/Paris`, `America/New_York`): the time zone of the job's schedules that name none. |
| **Tags** | Free labels, used by the filter of the Jobs page. |
| **Applications** | The licensed applications the job belongs to, picked among the connectors or typed: the job is listed, scheduled and run when the licence covers one of them, and the Jobs page lists it under the first one. Empty: always offered. See [What a key covers](../../framework/build/secure/license-key.md#jobs). |
| **Environment** | Shown when a connector runs on several databases or servers: the pool the job works on — see [below](#environment). Blank: *the page's, else the main database*. |
| **Timeout (seconds)** | A run still going after this is stopped. Blank: 4 hours. |
| **What the run log holds** | *Problems only*, *The steps and their figures (usual)* or *Everything, with each statement* — the level of the scheduled runs. A run started by hand can ask for more or less in **Run with parameters**. |
| **Run at installation, in position** | Blank: the job is not part of the installation. With a number, installing the application runs this job once, the lowest number first — the databases, then the schema, then the reference data. |
| **Keep this job as it is on upgrade** | An upgrade of the application leaves the whole job as saved here. Unticked, its steps are refreshed from the product and only the installation's own settings are kept (schedules, presets, alerts…). |

#### Environment \{#environment\}

A job's **Environment** is the pool its steps work on — the database of a connector that runs on several, one per environment, or the server of an API connector with one per environment: the connectors a *Run a function* or *Produce a report* step calls, the connector of a *Run a query* step, and each side of a *Copy a table* step, when that connector runs on this environment (otherwise it keeps its main database). A step that names its own **Environment** keeps it ([Steps → Common fields](../steps.md#common)). Left blank, a run started from a page works on the pool picked on that page, and a scheduled run on each connector's main database. A job is thus copied for a second environment by changing this one field. A [schedule](./schedules.md#schedule-a-job) can name another environment for its runs, and [Run with parameters](./catalog.md#run-with-parameters) another one for a single run. An [interface](../../framework/interfaces.md#environment) that writes `#ENVIRONMENT.<connector>#` follows it too: one job syncs each environment. The run history says which environment each run was for.

### Schedules \{#schedules\}

*When the job runs: each schedule has its name, the preset and the parameters it runs with, its environment.* One line per schedule — its name, when it runs in words, its preset and its environment, *Active* or *disabled*; a click opens it in [Schedule a job](./schedules.md#schedule-a-job). **Add a schedule** opens the same dialog on a new one. Here the dialog's button reads **Apply**: the schedules are saved with the job by **Save**, which refuses an active schedule that leaves a [required parameter](./schedules.md#required) empty. A job without any schedule runs only when someone starts it.

### Presets \{#presets\}

*A preset is a set of values and steps, picked by its name when the job is run by hand, from a menu entry or by a schedule.* Presets are created from **Run with parameters → Save as preset…**. Each one is folded to one line — its name and what it changes: *3 values given*, *6 steps skipped*, *8 steps run*, *values for 2 steps*, the log level, or *changes nothing yet* —; a click opens it, where it is renamed, changed or deleted:

| Field | Notes |
|---|---|
| **Name of the preset** | The name it is picked by — in **Run with parameters**, in a menu entry, in a schedule's **Run it with**. Two presets of a job cannot share a name. |
| **Delete this preset** | Asks first. The schedules that run with it are deleted with it, and the confirmation names them: *Delete the preset "Licences"? The schedules that run with it are deleted with it: Every Sunday.* Nothing is written before **Save**. |
| **What the run log holds** | The level of a run started with the preset; *as the job says* by default. |
| **Values it gives** | The values a run started with this preset uses in place of the job's own (the shared params). |
| **Steps it runs** | Only the steps the preset decides are listed, each *runs* or *is skipped* — every other step runs or not as the job is set up. **Decide for another step…** adds one. A step the preset still names but the job no longer has is marked *no longer a step of this job*, so that it can be removed. |

### Retry policy

**Retry failed steps**, then **Attempts** (tries in all), **Backoff** (`fixed` or `exponential`) and **Base seconds** between tries. The policy applies to each step. A field the job leaves blank shows the value the server applies — 1 attempt, `fixed`, 60 seconds — and is written into the job only when changed.

### Alerts \{#alerts\}

**Send alerts** with **On failure** sends a notification to the **Recipients** when a run fails, in the bell and by e-mail. A recipient is picked: **Role**, **User** or **Address** beside the field, then the role or the user from the list, or an address typed — each becomes a chip removed with its ✕. A line saved without its kind (an old `ops` instead of `role:ops`) is shown in orange with *These would receive nothing — say whether each is a role, a user or an address*. **Warn if a run exceeds (minutes)** sends them a second notification when a run lasts at least that long, whatever its outcome. **Must have succeeded by** sets a deadline (`07:00`, in the job's timezone): on a day the job is scheduled, if no run has succeeded by then, the recipients get *Job &lt;id&gt; is late* — still running, failed, or never started. For several jobs at once or other events, use a notification rule: see [Notifications](../notifications.md#job-alerts).

### Shared params

Name / value pairs merged into the arguments of every `python` step (a step's own value wins). They also appear, editable, in **Run with parameters**.

### What the user may set when starting it \{#user-params\}

The parameters the job's page asks for when a user starts it [from an application's menu](./run-from-menu.md) — and the choices shown for them in **Run with parameters**. A user can set nothing else. **Add a parameter** adds a card:

<svg viewBox="0 0 1320 626" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfup-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfup-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfup-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfup-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="60" width="880" height="538" rx="14" fill="url(#nfup-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="220" y="20" width="104" height="34" rx="8" fill="rgba(255,255,255,0.03)" stroke="#1f2937" strokeWidth="1"/>
  <text x="234" y="34" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Nomaflow</text>
  <text x="234" y="46" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Jobs</text>
  <text x="312" y="42" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="332" y="20" width="162" height="34" rx="8" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="346" y="41" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">▤</text>
  <text x="362" y="41" fill="#e2e8f0" fontSize="10" fontFamily="system-ui, sans-serif">Job · sales-report</text>
  <circle cx="470.8" cy="37" r="3.5" fill="#fb923c"/>
  <text x="484.8" y="41" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <text x="240" y="92" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">What the user may set when starting it</text>
  <text x="240" y="110" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">The parameters the job's page asks for when a user starts it from the menu — and the choices shown for them in Run with parameters. A user can set nothing else.</text>
  <rect x="240" y="138" width="840" height="268" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="158" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">company</text>
  <rect x="1046" y="146" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1056.0" y="160" fill="#f87171" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <text x="254" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">NAME</text>
  <rect x="254" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <text x="528" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LABEL</text>
  <rect x="528" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Company</text>
  <text x="802" y="180" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">GOES TO</text>
  <rect x="802" y="185" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="812" y="199.5" fill="#94a3b8" fontSize="9.5" fontFamily="system-ui, sans-serif">Every step</text>
  <text x="1052" y="199.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <rect x="254" y="220" width="812" height="52" rx="6" fill="none" stroke="#334155" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="264" y="235" fill="#94a3b8" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">IN THE OTHER LANGUAGES</text>
  <text x="393.5" y="235" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Left blank, the text above is shown.</text>
  <text x="264" y="258" fill="#cbd5e1" fontSize="9" fontFamily="system-ui, sans-serif">French</text>
  <text x="364" y="244" fill="#64748b" fontSize="7.5" fontFamily="system-ui, sans-serif">Label</text>
  <rect x="364" y="246" width="688" height="20" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="374" y="259.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">Société</text>
  <text x="254" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CHOICES</text>
  <rect x="254" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">The rows of a query</text>
  <text x="504" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="528" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CONNECTOR</text>
  <rect x="528" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">sales</text>
  <text x="778" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="802" y="286" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">QUERY</text>
  <rect x="802" y="291" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="812" y="305.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">companies_get</text>
  <text x="1052" y="305.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="254" y="326" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VALUE COLUMN</text>
  <rect x="254" y="331" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="345.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COMPANY_CODE</text>
  <text x="528" y="326" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">LABEL COLUMN</text>
  <rect x="528" y="331" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="345.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">COMPANY_NAME</text>
  <text x="254" y="366" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">DEFAULT</text>
  <rect x="254" y="371" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="385.5" fill="#475569" fontSize="9.5" fontFamily="system-ui, sans-serif"></text>
  <rect x="528" y="377" width="11" height="11" rx="2" fill="#0a0e1a" stroke="#475569" strokeWidth="1"/>
  <text x="545" y="386" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Required</text>
  <rect x="802" y="377" width="11" height="11" rx="2" fill="rgba(74,158,255,0.25)" stroke="#4a9eff" strokeWidth="1"/>
  <path d="M804.5,382.5 L806.8,384.8 L810.8,380" fill="none" stroke="#4a9eff" strokeWidth="1.6"/>
  <text x="819" y="386" fill="#cbd5e1" fontSize="9.5" fontFamily="system-ui, sans-serif">Several values</text>
  <text x="802" y="400" fill="#64748b" fontSize="8" fontFamily="system-ui, sans-serif">Shown as checkboxes, with All.</text>
  <rect x="240" y="416" width="840" height="78" rx="8" fill="#0a0e1a" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="436" fill="#e2e8f0" fontSize="10" fontFamily="ui-monospace, monospace">lang</text>
  <text x="294" y="436" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">· Language — Langue</text>
  <rect x="1046" y="424" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="1056.0" y="438" fill="#f87171" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">🗑</text>
  <text x="254" y="458" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">CHOICES</text>
  <rect x="254" y="463" width="262" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="264" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">A fixed list</text>
  <text x="504" y="477.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="528" y="458" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">VALUES</text>
  <rect x="528" y="463" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="538" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">fr</text>
  <rect x="602" y="464" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="612.0" y="478" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="632" y="463" width="70" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="642" y="477.5" fill="#94a3b8" fontSize="9" fontFamily="ui-monospace, monospace">en</text>
  <rect x="706" y="464" width="20" height="20" rx="4" fill="transparent" stroke="#334155" strokeWidth="1"/>
  <text x="716.0" y="478" fill="#94a3b8" fontSize="9.5" textAnchor="middle" fontFamily="system-ui, sans-serif">✕</text>
  <rect x="736" y="465" width="45" height="18" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="758.5" y="477.5" fill="#94a3b8" fontSize="8.5" textAnchor="middle" fontFamily="system-ui, sans-serif">+ add</text>
  <rect x="240" y="506" width="107" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="293.5" y="520.5" fill="#94a3b8" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">+ Add a parameter</text>
  <text x="240" y="546" fill="#64748b" fontSize="7.5" fontWeight="700" letterSpacing="0.06em" fontFamily="system-ui, sans-serif">ONE RUN PER VALUE OF</text>
  <rect x="240" y="551" width="220" height="22" rx="5" fill="#0a0e1a" stroke="#334155" strokeWidth="1"/>
  <text x="250" y="565.5" fill="#94a3b8" fontSize="9.5" fontFamily="ui-monospace, monospace">company</text>
  <text x="448" y="565.5" fill="#64748b" fontSize="9" textAnchor="middle" fontFamily="system-ui, sans-serif">⌄</text>
  <text x="476" y="558" fill="#64748b" fontSize="8.5" fontFamily="system-ui, sans-serif">When that parameter holds several values (or "all"), the job runs once per value, one after another.</text>
  <rect x="20" y="66" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="81" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A tab per job edited</text>
  <text x="30" y="94" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">orange dot: changes not saved</text>
  <line x1="200" y1="83.0" x2="470.8" y2="41" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="160" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="175" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Name, label, step</text>
  <text x="30" y="188" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the argument and who receives it</text>
  <line x1="200" y1="177.0" x2="254" y2="196" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="250" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="265" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Label per language</text>
  <text x="30" y="278" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">blank: the label above</text>
  <line x1="200" y1="267.0" x2="254" y2="256" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="470" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="485" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A fixed list</text>
  <text x="30" y="498" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">the page refuses other values</text>
  <line x1="200" y1="487.0" x2="254" y2="474" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="20" y="560" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="575" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">One run per value</text>
  <text x="30" y="588" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">one after another</text>
  <line x1="200" y1="577.0" x2="240" y2="562" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="1120" y="260" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="275" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Where the choices come from</text>
  <text x="1130" y="288" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">typed · list · query · models · suites</text>
  <line x1="1120" y1="277.0" x2="1074" y2="302" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
  <rect x="1120" y="380" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1130" y="395" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Several values</text>
  <text x="1130" y="408" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">ticked on the page, with All</text>
  <line x1="1120" y1="397.0" x2="960" y2="382" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfup-arrow)"/>
</svg>

| Field | Notes |
|---|---|
| **Name** | The argument the value is given to (`company`, `apps_id`). |
| **Label**, then **In the other languages** | The label the page shows, then the same label per language — left blank, the label above is shown. Default: the name. |
| **Goes to** | The step that receives the value; **Every step** by default. |
| **Choices** | *A value typed freely*; *A fixed list* (**Values**, one per row: the page refuses any other value); *The rows of a query* (**Connector**, **Query** — a read query, or an API connector's endpoint that answers rows —, **Value column**, **Label column**); *The Explorer models of an application* (**Application**); *The test suites* (**Of the connector**, or **Every suite**); *The databases* (**Those the connector runs on** — its main database first —, or **Every database** of the installation); *The connectors* (**Of the type** *Databases (SQL)* or *Web services (API)*, or **Every connector**). |
| **Default** | The pre-filled value. |
| **Required** | The job does not start without a value. A switched-on schedule must give it one — itself, through its preset or from the job's value —, or it is refused: see [Schedules](./schedules.md#required). |
| **Several values** | Shown as checkboxes, with **All**. |
| **One run per value of** | Below the cards: a parameter that holds several values (or `all`) runs the job once per value, one after another. *None: one run* by default. |

The card's bin removes the parameter. Saving writes exactly what was loaded plus the change: a choices source the editor does not know is kept as written, and what is blank or unticked is left out of `jobs.toml`.

### Steps

The **+** on a link of the flow inserts a step at that place, among eleven kinds said in words — *Run an interface*, *Copy a table*, *Run a query*, *Run a function*, *Read a directory*, *Call an address*, *Start another job*, *Load a file*, *Export to a file*, *Produce a report*, *Send a message*. A click on a step's card opens it beside the flow: its **Step name**, the fields of its type, and its icons — **Up**, **Down**, **Clone step**, **Delete**. A step can be *Turned off for this install*: it never runs, even when a run or a preset selects every step. **More settings**, folded until one of them is set, holds what every step has: **Runs by default**, **Stopped after (seconds)** and **Environment** — see [Steps → Common fields](../steps.md#common). A long flow continues on the next row, and the zoom (− / % / +) is kept on the device. The fields of each type are on [Steps](../steps.md).

---

## Checked before it is saved \{#checks\}

**Save** checks the job first and sends nothing while something is wrong. What would be refused is listed at the top of the editor — *Not saved — 2 things to correct:* — one line per problem, naming where it is and what is wrong:

| Where | Checked |
|---|---|
| *The job* | It has an id (*needs an id*), made of letters, digits, `-` and `_`, not the id of another job. |
| *Step 2 "load-sales"* | It has a name, not the name of another step; it has what it acts on — *is missing its connector, its query* (a copy its source and target, a function step its function, a call its address, a message its recipients and subject…); a *Start another job* step names a job that exists; a report step has both fixed dates or neither. |
| *Preset 1* | It has a name, not the name of another preset. |
| *Schedule 1* | It has a name, not the name of another schedule; it says when it runs; it runs with a preset the job has. |

**Open** on a line opens the step it is on, or the job's own settings. What the server refuses in spite of these checks is listed the same way, in the editor's words — among them an active schedule that leaves a [required parameter](./schedules.md#required) empty, named with the parameter; a problem on another job of the file is named, without **Open**.

---

## Steps that reach the server: a superuser approves them \{#approval\}

Whoever edits jobs (`nomaflow:edit`) may save any step. Some steps, though, act on the server itself, and a job holding one runs only once a **superuser has approved** those steps:

| Step | Needs an approval when |
|---|---|
| **Run a function** (`python`) | Always: the function runs in the server's process. |
| **Load a file** (`file_load`) | It reads a **File on the server** or a **Folder** watched outside the jobs' work area (Nomaflow's files folder, see [Administration](../administration.md#settings)). A file given by the person who starts the job needs none. |
| **Run a query**, **Copy a table**, **Load a file**, **Export to a file**, **Run an interface**, **Read a directory** | It reads or writes one of Liberty's own pools — the databases holding the accounts and roles, the job runs, the change packages, the inbox… |

<svg viewBox="0 0 1200 450" xmlns="http://www.w3.org/2000/svg" style={{maxWidth: '100%', height: 'auto', margin: '24px 0', display: 'block'}}>
  <defs>
    <marker id="nfa-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/></marker>
    <linearGradient id="nfa-g-card" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#1e293b" stopOpacity="0.95"/><stop offset="100%" stopColor="#0f172a" stopOpacity="0.95"/></linearGradient>
    <linearGradient id="nfa-g-blue" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor="#4a9eff" stopOpacity="0.32"/><stop offset="100%" stopColor="#2b8cff" stopOpacity="0.12"/></linearGradient>
    <marker id="nfa-flow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 Z" fill="#64748b"/></marker>
  </defs>

  <rect x="220" y="20" width="760" height="420" rx="14" fill="url(#nfa-g-card)" stroke="#1f2937" strokeWidth="1.4"/>
  <rect x="240" y="30" width="720" height="50" rx="8" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="254" y="51" fill="#e2e8f0" fontSize="10.5" fontWeight="700" fontFamily="system-ui, sans-serif">Load the sales</text>
  <text x="254" y="66" fill="#64748b" fontSize="8.5" fontFamily="ui-monospace, monospace">sales-load</text>
  <rect x="380" y="44" width="108" height="18" rx="9.0" fill="rgba(255,159,10,0.18)" stroke="rgba(255,159,10,0.40)" strokeWidth="1"/>
  <text x="434.0" y="56.2" fill="#fb923c" fontSize="8.5" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨ Awaiting approval</text>
  <text x="620" y="59" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">every day at 02:30</text>
  <rect x="820" y="44" width="26" height="22" rx="5" fill="#111827" stroke="#334155" strokeWidth="1"/>
  <text x="833" y="59" fill="#334155" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">▶</text>
  <rect x="850" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="863" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨</text>
  <rect x="880" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="893" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">🗓</text>
  <rect x="910" y="44" width="26" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="923" y="59" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">✎</text>
  <rect x="280" y="100" width="640" height="320" rx="10" fill="rgba(74,158,255,0.06)" stroke="#4a9eff" strokeWidth="1.2"/>
  <text x="300" y="126" fill="#e2e8f0" fontSize="12" fontWeight="700" fontFamily="system-ui, sans-serif">Approve the job Load the sales</text>
  <text x="300" y="150" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">These steps reach the server. Once approved, the job runs as they are;</text>
  <text x="300" y="163" fill="#94a3b8" fontSize="9" fontFamily="system-ui, sans-serif">any later change to one of them asks for approval again.</text>
  <text x="300" y="182" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">changed by JSMITH</text>
  <rect x="300" y="194" width="600" height="84" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="312" y="212" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">refresh-totals</text>
  <text x="402" y="212" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">python</text>
  <text x="312" y="232" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Function: sales.loads:j_refresh_totals</text>
  <text x="312" y="248" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">period = 2026-10</text>
  <text x="312" y="264" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">target_connector = reporting</text>
  <rect x="300" y="286" width="600" height="58" rx="6" fill="#0d1220" stroke="#1f2937" strokeWidth="1"/>
  <text x="312" y="304" fill="#e2e8f0" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">load-sales</text>
  <text x="378" y="304" fill="#64748b" fontSize="9" fontFamily="system-ui, sans-serif">file_load</text>
  <text x="312" y="324" fill="#cbd5e1" fontSize="9" fontFamily="ui-monospace, monospace">Watched folder: /data/in/sales</text>
  <rect x="720" y="370" width="80" height="22" rx="5" fill="#1e293b" stroke="#334155" strokeWidth="1"/>
  <text x="760.0" y="384.5" fill="#94a3b8" fontSize="10" textAnchor="middle" fontFamily="system-ui, sans-serif">Cancel</text>
  <rect x="810" y="370" width="90" height="22" rx="5" fill="url(#nfa-g-blue)" stroke="#4a9eff" strokeWidth="1"/>
  <text x="855.0" y="384.5" fill="#e2e8f0" fontSize="10" fontWeight="700" textAnchor="middle" fontFamily="system-ui, sans-serif">⛨ Approve</text>
  <rect x="20" y="40" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="55" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Awaiting approval</text>
  <text x="30" y="68" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">list, editor, schedule</text>
  <line x1="200" y1="57.0" x2="380" y2="53" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="20" y="200" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="215" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A python step</text>
  <text x="30" y="228" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">its function and arguments</text>
  <line x1="200" y1="217.0" x2="300" y2="240" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="20" y="300" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="30" y="315" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">A server folder</text>
  <text x="30" y="328" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">outside the jobs' work area</text>
  <line x1="200" y1="317.0" x2="300" y2="320" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="1000" y="95" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="110" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Run off, Approve on</text>
  <text x="1010" y="123" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">Approve: superusers only</text>
  <line x1="1000" y1="112.0" x2="863" y2="66" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
  <rect x="1000" y="360" width="180" height="34" rx="8" fill="none" stroke="#94a3b8" strokeWidth="1" strokeDasharray="3 3"/>
  <text x="1010" y="375" fill="currentColor" fontSize="10" fontWeight="700" fontFamily="system-ui, sans-serif">Approve</text>
  <text x="1010" y="388" fill="currentColor" fontSize="9" fontFamily="system-ui, sans-serif" opacity="0.7">bound to the steps shown</text>
  <line x1="1000" y1="377.0" x2="900" y2="381" stroke="#94a3b8" strokeWidth="1.2" markerEnd="url(#nfa-arrow)"/>
</svg>

- **Saved by someone else than a superuser**, a job whose steps of that kind changed is *Awaiting approval*: the tag shows on its line in the Jobs list, in the job editor and in the Schedule view, with who changed it in its tooltip, and the superusers get a notification in their bell. The job does not run in any way — **Run now** is disabled (*Not run: its steps that reach the server await a superuser's approval.*), and neither a menu, the assistant, another job (*Start another job*), an application's installation nor a schedule starts it: a scheduled fire is recorded as a cancelled run that says why, and raises no missed or late alert.
- **A superuser approves** with the shield icon on the job's line, or **Approve** in the job editor: the dialog lists each step to approve — its function and the arguments it is called with, the file or the folder it reads — and **Approve** approves exactly what was shown. When the job changed in between, the approval is refused: *The job changed since it was shown: look at its steps again.*
- **The approval holds for those steps as they are.** A later change to one of them asks again; a change to the job's other steps — a SQL step, a message, a schedule — does not. Switching a step off or on changes nothing.
- **Saved by a superuser**, a job is approved at once. The jobs an application delivers, as delivered, and the framework's own jobs count as approved — until one of those steps is changed.

The status filter of the Jobs list has *Awaiting approval*. The approvals are kept in Nomaflow's database, never in `jobs.toml`: no edit of the file approves a job.

---

## In jobs.toml \{#toml-only\}

Every field of the editor is saved in `jobs.toml`. A job written by hand follows the same keys — the fields above, the steps' keys on [Steps](../steps.md):

```toml title="jobs.toml"
[[jobs]]
id = "sales-load"
label = "Load the sales"
l = { fr = "Charger les ventes" }
category = "load"
description = "Monthly sales files into the facts table"
timezone = "Europe/Paris"
tags = ["etl"]
log_level = "INFO"

[jobs.params]
period = "2026-10"

[jobs.retry]
attempts = 3
backoff = "exponential"
base_seconds = 60

[[jobs.schedules]]
name = "Every night"
schedule = "0 2 * * *"

[[jobs.steps]]
type = "file_load"
name = "load-sales"
# … see Steps → File load
```

The framework's categories are written by their key: `daily`, `load`, `analysis`, `report`, `monitoring`, `tool`, `maintenance`, `demo`; any other text is a category of the installation's own. A schedule takes `preset`, `pool`, `timezone`, `enabled` and its own `params` beside `name` and `schedule`.

---

## Unsaved changes \{#unsaved\}

The job editor follows the rule of every editor of Liberty Next — the Settings builders and their windows, a data grid in bulk edit, an open record form:

- **Moving to another page loses nothing**: the page keeps its tab, edits included — also in single-tab mode and when the tab limit is reached, where the oldest tab with nothing unsaved closes instead, and when switching application closes the tabs (see [Display settings](../../framework/build/settings-app.md#display)).
- **A tab that holds unsaved changes carries an orange dot** — *Changes not saved yet — kept while this tab stays open*.
- **What would lose them asks first**: closing that tab, **Close all tabs** (*N open pages hold changes that are not saved*), switching the language (every open page is drawn again); the browser itself asks before a reload or a closed window.
- Nothing is asked when nothing is unsaved.

---

## Tips \{#tips\}

- Give each step a short verb-noun name (`load-sales`, `refresh-totals`): it is what the run detail shows.
- Keep one job per business flow; chain jobs with a `call_job` step rather than copying steps.
- Save, then run once by hand with **Run with parameters** in `DEBUG` before adding a schedule.
- One schedule per environment or per cadence (*Production nightly*, *Test weekly*) rather than a copy of the job.
