---
title: Release Notes
description: "NomaUBL release notes — every user-visible change shipped in the platform, version by version, in reverse chronological order. Mirrors the in-app Release Notes page."
keywords: [NomaUBL, release notes, changelog, version, e-reporting, processing log, dashboard, AFNOR XP Z12-014, Schematron, RFE, Réforme de la Facturation Électronique]
toc_max_heading_level: 2
---

<head>
  <meta name="docsearch:noindex" content="true" />
</head>

# Release Notes

Every user-visible change to NomaUBL — UI, REST API, CLI, behaviour — is consigned here. The most recent release sits at the top. This page mirrors the **About this release** card and the dedicated *Release Notes* screen surfaced inside the application.

{/* versions:start */}
<div style={{padding: '14px 18px', margin: '24px 0', borderRadius: '12px', border: '1px solid rgba(148,163,184,0.25)', background: 'rgba(148,163,184,0.04)'}}>
  <div style={{display: 'flex', flexWrap: 'wrap', gap: '8px', alignItems: 'center'}}>
    <span style={{fontSize: '11px', textTransform: 'uppercase', letterSpacing: '0.07em', fontWeight: 700, opacity: 0.65, marginRight: '6px'}}>Versions</span>
    <a href="#v2026-12-16-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(74,158,255,0.45)', background: 'rgba(74,158,255,0.08)', color: '#4a9eff', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none'}}>2026.12.16.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-16</span></a>
    <a href="#v2026-12-15-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.15.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-15</span></a>
    <a href="#v2026-12-14-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.14.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-14</span></a>
    <a href="#v2026-12-13-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.13.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-13</span></a>
    <a href="#v2026-12-11-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.11.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-11</span></a>
    <a href="#v2026-12-09-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.09.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-09</span></a>
  </div>
  <details style={{marginTop: '12px'}}>
    <summary style={{cursor: 'pointer', fontSize: '12px', fontWeight: 600, opacity: 0.8}}>All versions (150)</summary>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-12</span>
      <a href="#v2026-12-08-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.08.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-08</span></a>
      <a href="#v2026-12-07-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.07.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-07</span></a>
      <a href="#v2026-12-02-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.02.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-02</span></a>
      <a href="#v2026-12-01-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.12.01.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-12-01</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-11</span>
      <a href="#v2026-11-30-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.30.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-30</span></a>
      <a href="#v2026-11-27-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.27.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-27</span></a>
      <a href="#v2026-11-26-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.26.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-26</span></a>
      <a href="#v2026-11-25-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.25.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-25</span></a>
      <a href="#v2026-11-23-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.23.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-23</span></a>
      <a href="#v2026-11-21-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.21.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-21</span></a>
      <a href="#v2026-11-20-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.20.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-20</span></a>
      <a href="#v2026-11-19-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.19.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-19</span></a>
      <a href="#v2026-11-18-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.18.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-18</span></a>
      <a href="#v2026-11-16-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.16.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-16</span></a>
      <a href="#v2026-11-13-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.13.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-13</span></a>
      <a href="#v2026-11-12-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.12.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-12</span></a>
      <a href="#v2026-11-11-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.11.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-11</span></a>
      <a href="#v2026-11-10-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.10.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-10</span></a>
      <a href="#v2026-11-08-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.08.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-08</span></a>
      <a href="#v2026-11-06-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.06.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-06</span></a>
      <a href="#v2026-11-05-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.05.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-05</span></a>
      <a href="#v2026-11-04-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.11.04.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-11-04</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-10</span>
      <a href="#v2026-10-30-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.30.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-30</span></a>
      <a href="#v2026-10-29-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.29.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-29</span></a>
      <a href="#v2026-10-27-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.27.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-27</span></a>
      <a href="#v2026-10-25-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.25.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-25</span></a>
      <a href="#v2026-10-24-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.24.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-24</span></a>
      <a href="#v2026-10-23-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.23.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-23</span></a>
      <a href="#v2026-10-22-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.22.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-22</span></a>
      <a href="#v2026-10-21-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.21.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-21</span></a>
      <a href="#v2026-10-20-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.20.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-20</span></a>
      <a href="#v2026-10-19-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.19.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-19</span></a>
      <a href="#v2026-10-18-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.18.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-18</span></a>
      <a href="#v2026-10-16-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.16.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-16</span></a>
      <a href="#v2026-10-14-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.14.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-14</span></a>
      <a href="#v2026-10-12-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.12.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-12</span></a>
      <a href="#v2026-10-11-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.11.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-11</span></a>
      <a href="#v2026-10-06-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.06.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-06</span></a>
      <a href="#v2026-10-05-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.05.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-05</span></a>
      <a href="#v2026-10-02-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.02.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-02</span></a>
      <a href="#v2026-10-01-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.10.01.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-10-01</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-09</span>
      <a href="#v2026-09-30-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.30.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-30</span></a>
      <a href="#v2026-09-28-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.28.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-28</span></a>
      <a href="#v2026-09-26-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.26.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-26</span></a>
      <a href="#v2026-09-25-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.25.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-25</span></a>
      <a href="#v2026-09-23-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.23.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-23</span></a>
      <a href="#v2026-09-22-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.22.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-22</span></a>
      <a href="#v2026-09-18-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.18.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-18</span></a>
      <a href="#v2026-09-17-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.17.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-17</span></a>
      <a href="#v2026-09-16-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.16.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-16</span></a>
      <a href="#v2026-09-15-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.15.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-15</span></a>
      <a href="#v2026-09-14-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.14.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-14</span></a>
      <a href="#v2026-09-13-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.13.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-13</span></a>
      <a href="#v2026-09-12-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.12.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-12</span></a>
      <a href="#v2026-09-11-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.11.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-11</span></a>
      <a href="#v2026-09-10-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.10.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-10</span></a>
      <a href="#v2026-09-09-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.09.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-09</span></a>
      <a href="#v2026-09-08-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.08.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-08</span></a>
      <a href="#v2026-09-07-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.07.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-07</span></a>
      <a href="#v2026-09-06-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.06.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-06</span></a>
      <a href="#v2026-09-05-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.05.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-05</span></a>
      <a href="#v2026-09-04-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.04.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-04</span></a>
      <a href="#v2026-09-03-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.03.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-03</span></a>
      <a href="#v2026-09-01-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.09.01.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-09-01</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-08</span>
      <a href="#v2026-08-31-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.31.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-31</span></a>
      <a href="#v2026-08-29-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.29.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-29</span></a>
      <a href="#v2026-08-28-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.28.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-28</span></a>
      <a href="#v2026-08-27-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.27.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-27</span></a>
      <a href="#v2026-08-26-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.26.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-26</span></a>
      <a href="#v2026-08-25-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.25.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-25</span></a>
      <a href="#v2026-08-19-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.19.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-19</span></a>
      <a href="#v2026-08-18-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.08.18.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-08-18</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-07</span>
      <a href="#v2026-07-24-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.24.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-24</span></a>
      <a href="#v2026-07-20-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.20.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-20</span></a>
      <a href="#v2026-07-17-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.17.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-17</span></a>
      <a href="#v2026-07-16-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.16.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-16</span></a>
      <a href="#v2026-07-15-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.15.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-15</span></a>
      <a href="#v2026-07-13-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.13.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-13</span></a>
      <a href="#v2026-07-12-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.12.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-12</span></a>
      <a href="#v2026-07-11-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.11.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-11</span></a>
      <a href="#v2026-07-09-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.09.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-09</span></a>
      <a href="#v2026-07-08-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.08.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-08</span></a>
      <a href="#v2026-07-05-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.05.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-05</span></a>
      <a href="#v2026-07-03-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.03.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-03</span></a>
      <a href="#v2026-07-02-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.07.02.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-07-02</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-06</span>
      <a href="#v2026-06-26-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.26.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-26</span></a>
      <a href="#v2026-06-25-4" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.25.4 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-25</span></a>
      <a href="#v2026-06-25-3" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.25.3 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-25</span></a>
      <a href="#v2026-06-25-2" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.25.2 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-25</span></a>
      <a href="#v2026-06-25-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.25.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-25</span></a>
      <a href="#v2026-06-23-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.23.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-23</span></a>
      <a href="#v2026-06-22-5" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.22.5 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-22</span></a>
      <a href="#v2026-06-21-5" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21.5 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-21-4" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21.4 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-21-3" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21.3 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-21-2" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21.2 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-21-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-21" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.21 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-21</span></a>
      <a href="#v2026-06-17" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.17 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-17</span></a>
      <a href="#v2026-06-16" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.16 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-16</span></a>
      <a href="#v2026-06-15" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.15 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-15</span></a>
      <a href="#v2026-06-14" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.14 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-14</span></a>
      <a href="#v2026-06-13" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.13 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-13</span></a>
      <a href="#v2026-06-12" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.12 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-12</span></a>
      <a href="#v2026-06-10" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.10 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-10</span></a>
      <a href="#v2026-06-03" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.03 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-03</span></a>
      <a href="#v2026-06-02" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.06.02 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-06-02</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-05</span>
      <a href="#v2026-05-26" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.26 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-26</span></a>
      <a href="#v2026-05-24" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.24 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-20</span></a>
      <a href="#v2026-05-23" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.23 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-20</span></a>
      <a href="#v2026-05-22" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.22 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-19</span></a>
      <a href="#v2026-05-21" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.21 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-19</span></a>
      <a href="#v2026-05-20" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.20 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-19</span></a>
      <a href="#v2026-05-19" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.19 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-19</span></a>
      <a href="#v2026-05-18" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.18 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-18</span></a>
      <a href="#v2026-05-17" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.17 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-18</span></a>
      <a href="#v2026-05-16" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.16 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-14</span></a>
      <a href="#v2026-05-15" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.15 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-14</span></a>
      <a href="#v2026-05-14" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.14 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-14</span></a>
      <a href="#v2026-05-13" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.13 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-14</span></a>
      <a href="#v2026-05-12" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.12 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-14</span></a>
      <a href="#v2026-05-11" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.11 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-13</span></a>
      <a href="#v2026-05-10" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.10 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-13</span></a>
      <a href="#v2026-05-9" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.9 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-12</span></a>
      <a href="#v2026-05-8" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.8 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-09</span></a>
      <a href="#v2026-05-7" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.7 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-09</span></a>
      <a href="#v2026-05-6" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.6 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-09</span></a>
      <a href="#v2026-05-5" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.5 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-08</span></a>
      <a href="#v2026-05-4" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.4 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-07</span></a>
      <a href="#v2026-05-3" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.3 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-06</span></a>
      <a href="#v2026-05-2" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.2 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-06</span></a>
      <a href="#v2026-05-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-05</span></a>
      <a href="#v2026-05-0" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.05.0 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-05</span></a>
      <a href="#v2026-04-10" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.10 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-05-04</span></a>
    </div>
    <div style={{display: 'flex', flexWrap: 'wrap', gap: '6px', alignItems: 'center', marginTop: '10px'}}>
      <span style={{fontSize: '11px', fontFamily: 'monospace', fontWeight: 700, opacity: 0.55, minWidth: '64px'}}>2026-04</span>
      <a href="#v2026-04-9" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.9 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-30</span></a>
      <a href="#v2026-04-8" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.8 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-7" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.7 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-6" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.6 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-5" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.5 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-4" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.4 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-3" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.3 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-2" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.2 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-1" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.1 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
      <a href="#v2026-04-0" style={{padding: '5px 12px', borderRadius: '999px', border: '1px solid rgba(148,163,184,0.35)', color: 'inherit', fontSize: '12px', fontFamily: 'monospace', fontWeight: 700, textDecoration: 'none', opacity: 0.85}}>2026.04.0 <span style={{opacity: 0.65, fontFamily: 'inherit', fontWeight: 500}}>· 2026-04-29</span></a>
    </div>
  </details>
</div>
{/* versions:end */}

---

## 2026.12.16.1 — 2026-12-16 \{#v2026-12-16-1\}

### Improvements

- **Invoice editor: custom extension fields editable.** An invoice whose UBL carries custom fields in its extension block (outside EN 16931, e.g. `DeliveryMethod`) now shows them in an Extensions section, after the notes. Their values can be changed and are saved with the invoice; names cannot be changed and fields cannot be added or removed. The section appears only on invoices that have such fields; an entry form can hide it or make it read-only (a custom form shows it once ticked in the entry form editor).

---

## 2026.12.15.1 — 2026-12-15 \{#v2026-12-15-1\}

### Fixes

- **Invoice window: received invoices recognised.** The window treated every invoice as issued unless the list showed its Direction column: Send by email and the seller actions were offered on received invoices. It now always knows the direction.
- **E-reporting: Resend uses the e-reporting settings.** Resending a declaration took the E-invoicing connector and wrote invoice statuses on the report. It now sends exactly as the e-reporting run does: the company's E-reporting settings, API or SFTP, and the e-reporting statuses.
- **Upgrade: database changes skipped after a starting release given with a "V".** When an earlier upgrade was run with `--from-version V2026.11.10`, later upgrades applied no database change and reported the schema up to date. The next upgrade now applies them.
- **E-reporting B2B international: the buyer is identified by its VAT number.** A buyer abroad whose electronic address is an email was left out of the declaration, which the platform's checks then refused for the whole company. The buyer is now identified from the invoice's VAT number or registration number, by country: France by its SIREN, another EU country by its VAT number, any other country (Monaco, United Kingdom, Switzerland…) by its identifier outside the EU. Every invoice still without a buyer is named in the log.
- **Monaco buyer: no SIREN taken from its VAT number.** A Monaco company has an FR VAT number that contains no SIREN. The invoice no longer carries a SIREN derived from it; the SIREN is derived only for a buyer in France. Takes effect for each document after the upgrade.
- **E-reporting B2B international: seller and buyer country.** Each declared invoice now gives the seller's and the buyer's country. Some platforms refuse a declaration without the seller's country.
- **Refusal reasons follow the AFNOR list of each status.** The reasons offered for a status are the ones the platforms accept for it: "Other" is no longer offered for a refusal, Unacceptable (501) and its file name check reason are added.
- **E-reporting of purchases: seller and buyer in the right place.** In a purchase declaration, the company was declared as the seller and the supplier as the buyer. The supplier is now the seller (identified from its VAT number or registration number, by country) and the company the buyer.

### Improvements

- **E-reporting: the platform's acknowledgement is followed.** A deposited declaration now moves to Deposited when the platform accepts it, or to PA import failed with the platform's reason when it refuses it. Until now it stayed at Sent.
  - New scheduled job "E-reporting acknowledgements" (Scheduled jobs page, interval in minutes, 0 = off), command `nomaubl.sh ereporting-status <env>`, and a Check status button on the E-reporting page and in the report window.
  - The platform's flow id is kept with the report and shown in the report window.
  - Declarations sent before this release have no flow id and keep their status.
- **E-reporting: B2C and B2B international in separate reports.** By default a declaration still carries both flows in one file. Some platforms refuse such a file; for them:
  - Settings › E-reporting › Reporting, "B2C and B2B international": One report per flow. Every run, scheduled or manual, then makes two declarations for the same period.
  - The Generate dialog has a Flows choice: both (default), B2C only or B2B international only. Compute period proposes the period still to declare for the chosen flow.
  - The flows of each declaration are shown in the list and in its window; Regenerate keeps them.

- **Payments received sent to the platform (status 212 Encaissée).** A new job reads the payments recorded in JD Edwards and sends one "Payment received" status per payment to the platform, as a lifecycle status flow (CDAR).
  - Settings › E-invoicing › Status, Payments received: the source (SQL connector, `jde-sql` comes with a "Payments received" query using the receipt date), which invoices (every B2B invoice, or only those whose VAT is due on payment) and how many days to read back (30 by default).
  - Each status is checked against the AFNOR rules before sending; a payment is never sent twice. A payment whose invoice is not yet at the platform waits for it.
  - The status is sent through a "Status (CDAR)" endpoint of the platform connector; without it, statuses are prepared and checked but not sent.
  - New scheduled job "Payments received (212)" (interval in minutes, 0 = off) and command `nomaubl.sh cdar-payments <env>`.
  - Voided receipts are not handled yet.
  - A status sent adds a line "Status sent to the platform" (9918) to the invoice history, with the payment and the flow id; the invoice's status is unchanged until the platform returns its own 212.
  - Payment received entered by hand: a "Payment received" button in the invoice window (issued B2B invoice already at the platform, right to send a status to the platform) asks for the date, the amount incl. VAT and an optional reference, then sends the 212 at once. Choosing 212 for the platform in the Set status window opens the same form.
  - New page "Statuses sent" (after E-reporting): every status prepared, with its state (ready, sent, waiting, invalid, failed) and counts per state, Send selected, Build again after fixing an invoice, and Read payments now. Its window shows the invoice, the payment, the split per VAT rate, the findings and the CDAR as built. Granted at the upgrade to every role that has E-reporting.
- **Buyer statuses on received invoices sent to the platform.** In the Set status window of a received invoice, the platform target offers the buyer's statuses: Prise en charge, Approuvée, Approuvée partiellement, En litige, Suspendue, Refusée and Paiement transmis. The reason is chosen from the status's own list (required for a partial approval, a dispute, a suspension or a refusal), with the action expected from the supplier and a comment; Paiement transmis asks for the date and the amount paid. Each status is checked against the AFNOR rules, listed on the Statuses sent page and sent at once.
- **Set status, platform target: only what can be sent.** An issued invoice offers Encaissée, a received invoice the buyer's statuses; every status is sent as a lifecycle status flow (CDAR). The Database target still offers every status.
- **Statuses sent: the platform's acknowledgement.** A status sent waits for the platform's acknowledgement, then becomes Accepted or Refused, with the platform's reason when refused. New scheduled job "Status acknowledgements (CDAR)" (interval in minutes, 0 = off), command `nomaubl.sh cdar-status <env>`, and a "Check with the platform" button on the Statuses sent page and in the message window. A refused status can be built again after correction and sent under a new identifier.
- **Supplier payments sent as Paiement transmis (211).** The payments job also reads the payments made to suppliers in JD Edwards (new "Supplier payments" query of `jde-sql`) and sends a Paiement transmis status on the received invoice they pay, found by the supplier's invoice number and SIREN. Opt-in: Settings › E-invoicing › Status, "Supplier payments query".
- **Buyer statuses from other applications.** An approval or payables application can send a buyer status on a received invoice through the API, naming the invoice by its number and its supplier's SIREN, SIRET or VAT number.
- **Schematrons page: lifecycle statuses (CDAR).** The AFNOR rules for lifecycle statuses are listed with the other rule packs.

### Action required

- Acknowledgement of statuses sent: add a `cdar-status` endpoint to the platform connector (the same flow lookup as `report-status`), install the new `nomaubl.sh`, then set the job's interval.
- Payments received: run the upgrade (new table, Statuses sent page granted, "Payments received" query of `jde-sql` corrected if it was never edited), install the new `nomaubl.sh`, pick the payments source in Settings › E-invoicing › Status, add a `cdar-import` endpoint to the platform connector, then set the job's interval.
- E-reporting acknowledgements: run the upgrade (new column on the e-reporting log), install the new `nomaubl.sh`, add a `report-status` endpoint to the platform connector used by E-reporting, then set the job's interval.
- Separate reports: run the upgrade (new column on the e-reporting log). On a platform that refuses a mixed declaration, set "B2C and B2B international" to One report per flow for the companies concerned.

---

## 2026.12.14.1 — 2026-12-14 \{#v2026-12-14-1\}

### Fixes

- **B2C e-reporting: goods or services from the invoice's business process type.** Taxed sales with a standard VAT category were all declared as goods. They now follow the business process type (BT-23): B (goods) as goods; S (services), M (mixed) or unknown as services. Hotel stays, meals or green fees are no longer declared as goods. Declarations already sent are unchanged.
- **Readable PDF on invoices saved from the invoice window.** A new, edited or copied invoice now gets its readable PDF when its document asks for one or, for a manual invoice, when E-invoicing › UBL Validation › Manual / template-less invoice defaults has LISIBLE set to Yes. Until now only processed invoices got it. On an edit or a copy, the new PDF replaces the old one. Fix buyer also renders it again, so the PDF shows the corrected identifiers.
- **XSL editor: the mapping check sees the invoice as a run does.** With a document selected, the check now takes the invoice at the document's burst key and applies its enrichment before the mapping. A full JD Edwards spool, whose invoice sits deep in the file, no longer fails the XSD while its processing passes. The result says which invoice was checked and what the enrichment added.

### Improvements

- **Invoices sent by email.** A new Email column in Settings › Document types sends the validated invoice to its buyer with its readable PDF, independently of the platform send. Typical use: B2C and B2B international invoices.
  - Recipient: the buyer contact email, else the buyer's electronic address with the EM scheme. An invoice with neither is not sent.
  - Subject and body in French and English with placeholders (number, dates, amount, issuer, customer), in E-invoicing › Email; a document can set its own.
  - Invoices not sent to the platform take the status "Envoyée par e-mail" (or "Echec d'envoi par e-mail") as their final status. Invoices also sent to the platform keep the platform's status; the email is recorded in their history.
  - An invoice already sent by email is never sent again by a new run. The invoice window has a Send by email button to send it again.
- **Test redirect for invoice emails.** Settings › Global › SMTP, "Redirect invoice emails to": on a test environment, every invoice email goes to that address, the buyer's address shown in the subject.

### Action required

- To send invoices by email, tick Email on the document types concerned and check the SMTP settings. Nothing is sent until a type is ticked.

---

## 2026.12.13.1 — 2026-12-13 \{#v2026-12-13-1\}

### Fixes

- **Readable PDF: SIREN no longer printed twice.** When the seller (or buyer) identifier repeats the SIREN already printed, it is shown once. Classic and modern styles.
- **Readable PDF: sign of charges, allowances and prepaid amounts.** Charges were always preceded by "+", giving "+-10,00" on a negative invoice; they now show their own sign. Allowances and prepaid amounts show the subtracted amount ("-10,00" for 10, "10,00" for -10).
- **Identifier scheme 0002 labelled SIREN.** The scheme list said "SIRENE". The upgrade corrects the label when it was never changed.

---

## 2026.12.11.1 — 2026-12-11 \{#v2026-12-11-1\}

### Fixes

- **Specification identifier (BT-24) of the EXTENDED-CTC-FR profile.** The identifier list offered values that no specification defines; it now offers `urn:cen.eu:en16931:2017` (EN 16931) and `urn:cen.eu:en16931:2017#conformant#urn.cpro.gouv.fr:1p0:extended-ctc-fr` (EXTENDED-CTC-FR). The upgrade removes the old values from the list, except one still used by a stylesheet of the installation.
- **Invoices with an extended billing context (B3 to B8, S3 to S8, M3 to M8) carry the EXTENDED-CTC-FR identifier.** Without a specific identifier set in UBL Defaults, they carried the Factur-X Extended identifier. Validation is unchanged; only the identifier sent to the platform changes. An identifier set in UBL Defaults still wins.
- **A platform answer without an invoice identifier no longer overwrites the stored one.** When the platform answered with an empty identifier (for example while still processing a self-billed invoice), the word "null" was stored in its place, and the invoice could no longer be acted on at the platform. Empty values in platform answers are now treated as missing.

### Improvements

- **Faster status retrieval.** Each platform event is matched to its invoice through an index on the invoice number instead of a full read of the status table. The upgrade creates the index (once, a few moments on a large table).
- **Platform identifier check.** On the Statuses page (Checks), a new check lists the sent invoices without a platform identifier, looks each one up on the platform by its number (the self-billing search when the platform has one) and saves the identifiers found for the selected invoices. An existing identifier is never replaced.
- **Platform identifier of a document.** In the E-Documents window, an Update button next to the platform identifier looks it up on the platform or lets you enter it, to correct a missing or wrong one. Status and history are unchanged.
- **Status integrity check: one endpoint, replace existing status.** The check can ask a single lifecycle endpoint (for example self-billing only). The "Replace existing status" option rewrites a status already in the history with the platform's event, for example a deposit that never received its "not transmitted" reason. Both apply to the manual check only; the scheduled check is unchanged.

### Action required

- If UBL Defaults sets the identifier to `…urn.cpro.gouv.fr:CTC-CIUS-EXTENDED-FR:1.0` or `…urn:fnfe-mpe.fr:…`, pick the EXTENDED-CTC-FR value in the list and save: the old value is not rejected by validation but is not the official one.

---

## 2026.12.09.1 — 2026-12-09 \{#v2026-12-09-1\}

### Fixes

- **JD Edwards PDFs: an invoice ending on a page that shows only its header no longer swallows the next one.** When JD Edwards printed a last page holding only the page header after an invoice's totals, the following invoice was read under the previous number: its lines and totals were processed as that invoice and it was never created itself. Each invoice now stands on its own; the files concerned can be converted and processed again.

### Improvements

- **Supplier invoices entered by hand through the API.** The invoice creation route accepts a direction: a supplier invoice that did not come through the platform (a paper invoice) is stored as received, with the supplier as counterparty, and appears in the received lists, the purchase e-reporting and the statistics like an imported one. It is never sent to the platform. Saving such an invoice again keeps its direction. A user whose data scope leaves out that direction is refused.
- **Watched folders: replace for one run.** "Run now" takes a Replace choice (folder setting, Replace, No replace) that applies to that run only, over each folder's own setting. With a file name, it reprocesses a PDF that was converted wrongly although it was already processed; invoices protected by their status keep their usual rules. Command line: `--replace` / `--no-replace`.
- **Activity and type of an invoice created through the API.** The invoice creation route accepts an optional activity and type, so an application creating invoices (for example from invoice templates) records each one under its own activity and type without relying on a single installation default. A value given replaces the stored one when the invoice is saved again; without it, nothing changes. A value too long for its column is refused before anything is saved.

---

## 2026.12.08.1 — 2026-12-08 \{#v2026-12-08-1\}

### Fixes

- **XML and PDF spools are processed again (regression of 2026.12.02.1).** Every invoice failed with "Fin prématurée du fichier" (premature end of file): the invoice was written out empty before the UBL step. The same fault emptied the archived source, the readable PDF added to the UBL, spool enrichment, notes edited in the invoice window and the e-reporting file. Invoices that failed since the upgrade can be processed again.
- **Lines turned into a document charge keep their sign on documents with negative amounts.** On a credit note issued with negative amounts (no sign inversion), freight carried as a document charge was written as a positive charge, so the lines total no longer matched the sum of the lines. The charge now keeps the sign of the lines it replaces; invoices and inverted credit notes are unchanged. Run the upgrade so document stylesheets take the fix.

### Improvements

- **Watched folders: catch-up for one day or one file.** "Run now" takes a folder, a From and a To date (same date = one day) and a file name or pattern, to pick up a missing PDF without waiting for the next scan. Such a run leaves the last-scan mark unchanged and still skips files already processed. Command line: `--until` and `--file`.

---

## 2026.12.07.1 — 2026-12-07 \{#v2026-12-07-1\}

### Fixes

- **Notification rules on "Pending at the platform" receive the platform's identifier.** The identifier returned by the platform is now stored before the invoice moves to this status, so an action reading `{logPaUuid}` gets it on the first send and the new one on a resend (it was empty, or the previous send's).

---

## 2026.12.02.1 — 2026-12-02 \{#v2026-12-02-1\}

### Security

- **Set `publicBaseUrl` (Settings › Global › Authentication) to keep password-reset e-mails.** The link in the e-mail is now built from this setting only; an installation without it no longer sends reset e-mails.
- **Everyone signs in again once after the upgrade**: sessions are now stored as hashes, never as the token itself.
- **Fixes from a security review**: stylesheets can no longer read or write files outside the environment, call Java or reach the network; XML documents no longer load external files; invoice PDFs require sign-in; mapping values that could alter a stylesheet are refused; processing, extraction, connector and import routes check the user's rights and keep to the environment's folders; a role limited to some pages can no longer create a connector holding another template's credentials; an application acting for a user can no longer act as an administrator; the VAT declaration and XML extract follow the user's companies; the user list is reserved to Settings; repeated failed sign-ins are slowed down; unexpected errors no longer show internal details.

### Fixes

- **User accounts through the API.** Updating a user keeps the fields the call does not send (a missing role no longer becomes viewer, a missing name or e-mail is no longer blanked), and `active: false` sent as a JSON boolean now disables the account. A role created with page or action identifiers that do not exist is refused with the list of unknown ones. No password-reset link is sent any more to an account that signs in through single sign-on only. A user without a right is refused before the invoice is looked up, so the answer no longer tells whether the invoice exists.
- **"Send all waiting" sends only the invoices held for review.** The IT dashboard button resent every invoice created or validated but not yet sent, not only those held for review; it now sends only the held ones. A selection filter given in an unreadable form is refused instead of widening the selection.

### Improvements

- **API: acting for a signed-in user, with that user's rights.** An application account allowed to act for users (Liberty) can name the user on any call; NomaUBL then applies that user's companies, filters and actions, and logs the change with both names. `GET /api/auth/me` returns a user's effective rights; a refused action names the missing right. Saving an invoice now checks the edit right (an existing invoice) or the create right (a new one), and downloading the converted file the download right. Accounts whose role has no action list (admin) are unchanged; roles limited to a list of actions must include those they use; a read-only account can no longer save an invoice.
- **Mapping check reproduces the document's processing.** The XSL editor's check applies the document's pre-processing stylesheet to the sample before the mapping, and its own validation rules, as a run does; when a stylesheet maps several documents, a selector next to "Check mapping" picks which one. A sample taken straight from a PDF no longer reports errors that processing never produces. Through the API: `usePreTransformOf` on `POST /api/xsl/check`.

---

## 2026.12.01.1 — 2026-12-01 \{#v2026-12-01-1\}

### Security

- **A stored secret can no longer be read through a settings save.** The option that lets a secret follow its entry when a list is renumbered (`move`) could be pointed at an ordinary key, where the secret then showed in clear. It now only applies between two secret keys, which stay masked.

### Fixes

- **Document number filters use the index again.** Since the previous build, a document number typed in the invoice, document or integration-error lists searched the whole table; it now starts on "equals" and is found through the index. "Contains" stays in the operator menu.
- **Interface language.** Access refusals, the PDF designer's sections and options, and the duplicate-document and processing-error messages follow the interface language; wording fixes (hub counts, diagnostics views, base amount).
- **Environment creation** no longer offers SQL Server, which NomaUBL's own tables do not support (still available for SQL connectors).
- **UBL defaults: special characters saved correctly.** A company name, street, note or rule value containing `&`, `<`, a quote or an apostrophe could produce a stylesheet that no longer compiled; they are now written and read back correctly. Two notes of the same type get distinct names instead of breaking the stylesheet, and an incomplete row (rule without field, mapping without target, company without code…) is listed after the save instead of being dropped silently.
- **JD Edwards PDFs without an invoice key.** A report printing totals or lines before its first header (e.g. R5803B505A) now converts to a well-formed XML; it used to fail processing.
- **Mapping values joined with ` + ` are read part by part.** A value starting with `//` or `sum(`, or starting and ending with the same quote (`` `Ref-` + DocNumber + ` EUR` ``), was read as a single piece and gave a wrong or empty result. Values that already worked are unchanged. Takes effect once the environment is upgraded.
- **UBL spools no longer leave a working folder per file.** With the readable PDF (or a generated attachment) on a UBL-source document, every processed file left a folder holding its PDF under the process directory. The PDF and its folder are now removed once embedded. Folders left by earlier runs can be deleted.
- **Invoice window, item classifications.** Every classification of a line is shown and can be edited or removed, and "+ Classification" adds another even when the line already has one. Saving an edited invoice used to keep only the first classification of each line; all are now kept.
- **A self-billed invoice is resent through the self-billing import.** When the platform connector has a separate import for self-billed invoices, the resend (invoice window and bulk resend) now uses it, as the first send does; it used to go through the ordinary import.
- **An invoice made only of freight keeps its lines.** With a rule carrying lines as a document charge or allowance (UBL defaults › Allowances / charges, e.g. freight → charge FC), an invoice whose every line matches the rule kept no invoice line and was refused by the UBL schema. Its lines now stay invoice lines and no document charge is made; an invoice that also has other lines is unchanged. Takes effect once the environment is upgraded.
- **Copying an invoice keeps its seller and its notes.** Depending on loading order, the copy sometimes took the installation's first seller and default notes instead of the copied invoice's.
- **XSL editor, new transform.** The new stylesheet is selected as soon as it is created; the selector used to stay blank until the page was reopened.
- **XSL editor, line allowances.** The line allowance / charge fields are shown only when the stylesheet declares them; on an older stylesheet a value could be typed there and reported as saved while nothing was written.

### Improvements

- **PDF templates: texts with values.** A block's text may hold `{BT-xx}` or a path, printed with the template's date and number formats ("Delivered on \{BT-72\}"). New routes give the fields a block may show per context, the preview's sample invoice and four ready-made blocks (bank details, payment terms, delivery, item attributes).
- **Invoice window, summary tab.** Document allowances and charges show their base and percentage when the invoice gives them.
- **Scheduled jobs: each run's log.** The run history shows each run's number; clicking a row opens the lines that run wrote.
- **Several servers and proxies.** `nomaubl.sh fetch-import` and `fetch-status` accept `--every-server`; behind a proxy or the hub, the IT dashboard shows the caller's address instead of the proxy's.
- **Windows launcher (`nomaubl.cmd`), now shipped.** Offers the same commands as `nomaubl.sh` (hub, watched folders, received and waiting invoices, reports, purge…), runs the shipped jar, reads its site settings from `nomaubl.conf.cmd` and passes arguments correctly to the processing commands.
- **Roles: each page says what it gives.** The page list of the roles editor shows a one-line description of every page, in English and French, also served to other clients.
- **UBL defaults: rule operators and date formats follow the interface language** (they were French only).
- **Editors served to other clients.** The UBL defaults module now carries the page's lists, starting values and pre-save checks; the document editor module carries a document's value and processing rules.
- **Mapping check through the API returns the UBL.** `POST /api/xsl/check` with `"returnUbl": true` also returns the UBL the sample gave. The XSL editor module served to other clients now also reads a mapping value as the stylesheet does (its parts, what it gives on a sample, the path a click means).
- **Follow one run of a job, with its log.** Running a job now returns the run's number, and each run keeps the lines it wrote (the same as the server log for that run, a batch's documents included), readable while it runs and afterwards, for as long as the job runs are kept. Through the API: `POST /api/scheduler/run` → `runId`, `GET /api/scheduler/runs/{runId}`.
- **Document list filters through the API.** The document number takes every operator (equals, not equals, lower / greater, contains, starts with, ends with), any column of the list can be filtered (the customer name for instance), and a date takes a from / to pair or a comparison. The invoice list's document number takes the same operators.
- **Editors for an application built on NomaUBL (Liberty), checked screen against API.** Each editor was compared, case by case, with what an application obtains through the API; the rules that only the screens knew are now served with the rest: PDF template builder and block editor, batch job parameters, enrichment rules, mapping slots and sample paths, new notes and companies of the UBL defaults, the JD Edwards invoice key of a PDF document. The roles catalogue states how a restriction of actions is stored, and the published description of the settings gained the conditions and fields it lacked.

---

## 2026.11.30.1 — 2026-11-30 \{#v2026-11-30-1\}

### Security

- **Secrets no longer leave the server.** Passwords, tokens, API keys, client secrets and the licence key are shown as `********` wherever settings are read, Settings included: to change one, type the new value over it; saving without touching it keeps the stored value. A company override created from the default settings still takes the default's credentials.
- **Settings changes are checked by the server.** Changing settings now needs the Settings access, or the page that edits that kind of settings: Documents or Process Document (documents), PDF templates (PDF templates and the default PDF template), Notification rules, Scheduled jobs (digests, retries, checks and batch entries), Watched folders, Actions (action bindings). Until now only the screens enforced it.
- **Accounts, roles and tests checked by the server.** Creating, changing or deleting an account or a role, and initialising the database, now need the Settings access (each user still saves their own name and email from their profile); testing a notification rule or a digest, which really sends, needs its page or the Settings access. The database initialisation no longer answers without sign-in when sign-in is on.
- **Server files limited to the environment's folders.** Reading, downloading, writing and copying files from the screens now only reach the environment's own folders and the folders its settings name; hidden files (the master key, the hub's secret) and anything with `..` are refused everywhere. Writing only takes stylesheets and data files (xml, xsl, xslt, sch, json, txt, csv), never a script or a launcher setting. Writing, copying, installing the XSL framework, uploading a file to process, and the File versions page's upload, restore, export and import now need the Settings access or the page that does it (XSL editor, XML viewer, UBL defaults, Process document, UBL validation, File versions); until now any signed-in user could. With Settings access, any folder can still be browsed to pick one. The SFTP download and the mapping check also keep to the environment's folders.

### Fixes

- **AI usage view for the Administrator role.** The built-in admin role now includes the AI usage view of Diagnostics on new installations; on an existing one, tick it in the role, or run Initialize in Settings › NomaUBL database, which adds what the admin role lacks.
- **Removing a promotion target keeps the other targets' passwords.** The targets after the one removed kept their own password only if it was typed again; otherwise the next target got the removed one's. A save through the API can say where a stored secret moved (`move`), for an application that renumbers a list too.
- **No second send of an invoice already sent.** A new run of a source (a JD Edwards job run again, a file dropped twice, a fetch that picks the same document up) skips an invoice sent and still awaiting the platform (Sent to PA, Pending) instead of sending it again: the platform would have received it twice. The run log and the invoice say why it was skipped. A real resend stays possible from the invoice window (Resend to PA); invoices whose send failed are reprocessed as before.
- **Two-step platform sends (Esker).** When the platform takes an invoice in two calls (upload the file, then submit it), a failure of the second call now leaves the invoice in send error with the cause, instead of counting as sent with the uploaded file's id.
- **Trying a notification rule through the API.** The invoice number is read whether it is sent as a number or as text; sent as a number, it was ignored and the test ran without the invoice.

### Improvements

- **Reference documentation through the API.** Statuses, reason codes, the UBL field matrix and the business rules are served by `/api/reference/…`, for an application built on NomaUBL's API.
- **Settings saves refuse values that would fail later.** A save is refused, with the reason, when a value it changes would break processing or be silently ignored: a regular expression that does not compile (PDF reading rules, invoice number pattern), JSON that does not parse (processing and activity rules, PDF templates, entry forms, list views), a batch time that is not HH:mm or an interval that is not a number, an invalid watched-folder pattern, an endpoint, action or custom action without a name or with the name of another, a default PDF template that does not exist. Values already stored are not re-checked. Every screen now shows a refused save instead of reporting it as saved.
- **Several environments behind one address (hub).** `nomaubl.sh hub start [port]` serves an environment picker (`hub stop`, `hub restart`, `hub status`, `hub token`, `hub log`); each environment keeps its own process, users, licence and log, and opens under its own path (`/<environment>/`). Environments are created, started, stopped, restarted and upgraded to the release installed on the server (report shown) from the Administration screen or its API, which also sets how each one starts (with the hub or by hand, memory, extra Java options, its own port so an address used before the hub keeps working) and reads its log (token from `nomaubl.sh hub token`): creating one installs it, writes its database connection and licence, prepares its database (tables, first admin account, to change at first sign-in) and starts it. Sign-ins and preferences stay apart per environment in the browser. Existing installations started with `nomaubl.sh start` are unchanged. Links sent by an environment (password reset, Claude's sign-in) carry its path without any setting; promotion between environments uses the environment's address (`https://server/<environment>`).
- **Several servers from one hub.** In Administration › Servers, a hub adds the hubs of the customer's other servers (address and that server's administrator token, from `nomaubl.sh hub token` there): their environments appear under each server's name with their release, and are created, started, stopped, upgraded and read from the same page. A server that does not answer is shown with the reason; each server stays administrable on its own.
- **Same settings on every server.** An environment marked primary in its hub settings gets a Sync button: it shows, server by server, what the environment of the same name would receive (changed, new, items found only there, field by field), then applies it. Each server keeps its passwords and keys, its paths, its name and licence, its progress marks and which jobs run on it; an item new on a server arrives switched off there; nothing is removed. A server whose environment of that name uses another database refuses the sync (it is not the same environment). The environment must have been started by the hub.
- **Scheduled jobs on one server only.** With several servers on the same database, Settings › Global › Job defaults › Several servers runs the scheduled jobs and the polling command lines (`-fetch-import`, `-fetch-status`, `-fetch-received`, `-ereporting`, `-watch-folders`, `-send-waiting`, `-fetch-all`) on one server only: the others wait, and one of them takes over within two minutes if it stops, starting from where the jobs had got to. The same cron line can therefore be set on every server; `--every-server` runs one anyway, and a batch can be set to run on every server (folders local to each one). The Scheduled jobs page says which server runs them, and the hub's Administration moves them to another server (Run the jobs here). With this on, a sync also carries which jobs run and how often. Off by default: nothing changes until it is set.
- **Notifications for an application built on NomaUBL (Liberty).** The inbox can be filtered (status, rule, invoice, company, since a date) and read page by page; each notification lists its actions with their outcome; a rule can be tried on an invoice without sending anything (who would receive it, subject and message, each action with its parameters), and so can a digest; the rules come with when they last fired, how often and their last error, and the names a subject or a message may use come as a list. An application signed in with a role allowed to act for a user can open that user's inbox with a short-lived token signed with a secret shared with NomaUBL (Settings › Global, Authentication: Acting user secret; role right Act for a user).
- **A shared notification read or dismissed for yourself only.** With sign-in on, reading or dismissing a notification addressed to everyone no longer does it for the other users.
- **Percentage on a document-level discount or charge.** The invoice editor's Allowances / Charges section takes a base amount and a percentage next to the amount, as a line's discount already did; they are written in the UBL and kept through an edit. The amount remains what counts in the totals.
- **Settings search finds a setting by its help text.** The search of the Settings page also looks in the explanation under each field; the field descriptions published for applications built on NomaUBL now carry everything the screen shows (help, placeholder, default value, choices, when a field appears), lists of entries included (integrity checks, connector endpoints and queries, enrichment rules, batch jobs, watched folders, BIP reports), and the starting points of an integrity check are served to them, as is what the roles editor and the entry-form editor offer (pages, actions, row filters; sections and fields of a form), and the logic of the invoice editor and of the PDF to XML page as modules such an application loads.
- **Settings by kind and partial saves through the API.** The settings list can be filtered by kind, and a save can change only the keys it names (`PATCH`), leaving the rest as stored.
- **Install and upgrade check the database.** The schema step does not run when the database type set in the database connection differs from the database reached (a PostgreSQL database left on the default Oracle type would have received the Oracle script); the report says what to set. Each report now also lists the tables and columns missing from the database and the columns of another type than expected.
- **Sign-in failure explained in the log.** When a sign-in is accepted but its session cannot be used, the log says why (session not found, or read back as already expired because the column keeps only the date).
- **PDF template builder in French.** The PDF templates page and its visual builder now follow the interface language (section palette, inspector, labels panel, preview); they were shown in English only.
- **Saving a mapping keeps the stylesheet's layout.** Saving the variable mappings in the XSL editor now changes only the values: a stylesheet aligned by hand keeps its spacing, and a save with no change leaves the file as it was.
- **Core editors for an application built on NomaUBL (Liberty).** The reading and writing logic of the document editor, the XSL editor, UBL defaults and the PDF template builder is served by the API (`/api/ui/…`), so an application drawing its own screens stores exactly what NomaUBL stores. The published description of a document's settings follows the editor's seven steps, with when each field appears, the rule lists and the connector source.

---

## 2026.11.27.1 — 2026-11-27 \{#v2026-11-27-1\}

### Improvements

- **Readable PDF: modern style.** A PDF template can now be drawn in a modern style: seller and document number at the top, a strip with issue date, due date, period and the amount to pay, seller and buyer side by side with their identifiers aligned, lines kept whole across pages, with their details under the item across the full width and allowances and charges as tags, VAT and payment beside a totals card, notes on the full width, a footer with the page number on every page. Choose it per template with the Classic / Modern switch of the template builder, or take the new factory template `built-in-modern`; sections, options, accent colour and logo are the same, and the wording the modern style adds (seller, contact, email, payment rows, VAT breakdown, page…) is in the template's labels like the rest. With a pale accent colour the text on it is printed dark so it stays readable. Existing templates keep the classic layout, unchanged. A new installation starts on the modern one.

---

## 2026.11.26.1 — 2026-11-26 \{#v2026-11-26-1\}

### Improvements
- **Document window: change the transaction type, edit the UBL.** On the UBL tab, two actions for administrators. Change type sets another type (B2B, B2C…) on the invoice: only the type changes, in the UBL and in the lists, with no validation, status change or send. Edit UBL opens the UBL as text; saving validates it again as the invoice window does, and an invoice already processed by the platform is refused. Both need the new right "Edit UBL / change type" (role editor, Actions): a role with an action list does not have it until it is ticked.
- **Documents: activity and type by rule.** New Rules step on a document. A rule tests the document (JDE document type, company, amount, customer number, an element of the spool; on a UBL source, the seller, the buyer, the type code, the currency or any element of the UBL) and gives an activity, a type or both. Rules are read from top to bottom; with no match the document keeps the activity and type of its Identification step. "Try on the sample" shows which rule applies. Applied when the document is processed: a save from the invoice or document window never changes them. The processing rules (treat as another type, exclude) move to the same step.
- **PDF to XML: a page in steps.** The settings are grouped in steps shown as cards with their state (Source, Invoice, Company, Lines, VAT summary, Result); the selected step's settings sit beside the rows of the PDF and the XML. One "Save to document" button, with a mark when changes are pending. Settings and results are unchanged.
- **PDF to XML: result per invoice, PDF view.** The Result step lists each invoice of a text PDF (pages, lines, VAT rates, sum of the lines against the invoice total) and marks those with no lines or whose lines do not add up; a click shows the invoice in the XML. Beside the settings, the rows read from the PDF can be swapped for the PDF itself.
- **Connectors: editor in steps.** Connection, Authentication, Endpoints, Webhooks and Test are shown as cards with their state, and an endpoint is edited in four parts (what it is, inputs, the call, the answer). Same settings as before.
- **Documents: editor in steps.** A document is edited through cards in the order of a run (Source, Identification, Enrichment, Rules, UBL, Output, Advanced), each showing its state; steps that do not apply to the source are hidden. A PDF-source document has an "Open in PDF to XML" button. Same settings as before.
- **Notification rules, watched folders, action bindings, promotion: same look.** A notification rule and a watched folder are edited through cards showing their state; an action binding shows its button followed by its calls as a chain; Promotion opens on three cards (build a package, import a package, history). Same settings as before.
- **Settings: navigation as cards, sections as steps.** The entries of the Settings navigation are cards with an icon and a line saying what each holds. E-invoicing, e-reporting, directory lookup, SQL connectors and the two databases show their sections as cards across the top, like a connector. Same settings as before.
- **Fetch status, Extract and process, File versions: same look.** Fetch status opens on two cards (retrieve statuses, checks). Extract and process follows four steps (source, processing, extraction result, processing result) with one run button. In File versions, folders are headings and files are cards.
- **Text PDF: invoices printed with their business-term codes.** A layout that prints the code of each value ("Date d'échéance (BT-9)", "Total TVA (BT-110)") is now read by its labels: fields are named by the label, text values are kept (currency, invoice type, payment means), a code in parentheses at the end of a value also comes out on its own (380, EUR, 42, the scheme of an electronic address), and values printed on several rows are joined. A block heading such as "Vendeur" or "Client" is no longer taken as the party's name, and "CITY, FR" gives the city and the country. In a table, a text left-aligned under a centred header goes to its own column; a VAT summary whose header is on two rows is read.
- **Platforms with the AFNOR flow API.** A connector can now send the e-reporting file as a flow (`{{filePath}}` and `{{reportName}}` in a multipart body), and the list of received invoices reads the `flowId` of a flow search.
- **UBL Defaults, Documents and PDF templates: left navigation as cards.** The Documents and PDF templates lists show each entry as a card with its icon and description, as in Settings. In UBL Defaults, the left navigation shows each section as a card with its main values (defaults, number of rules, mappings, companies, notes), as in Settings; on a document's file, an overridden section says so.

### Fixes
- **Connector-source document: Identification step.** The editor now shows it, so the invoice number, type, company, activity and the other identification fields can be set from the connector's fields. They could not be set in the editor before. An identification field of any XML, PDF or connector document also accepts a path (`Header/customer/id`) when several elements share a name.
- **API reference.** The three document calls added this release (change the transaction type, save an edited UBL, try activity and type rules) are now listed.
- **API connector, Debug.** The help now says what is logged (headers with credentials masked, whole bodies), and the size kept per body can be set (Debug body limit).
- **UBL Defaults in English.** Allowance and charge reason codes and the VAT lists show their English labels.
- **Wording.** Activity and type rules say that their type is not the transaction type. In French: "Liaisons d'actions", and "Envoyer" for a file upload in File versions.
- **Document without an RTF template run with no processing type.** It now produces its UBL instead of failing on a PDF it cannot render ("PDF creation failed").
- **Invoice window: save refused after adding a reference.** On an invoice or credit note carrying a VAT point date code without invoicing period dates, adding a preceding invoice or an order reference no longer makes the save fail on the document structure (invoicing period out of place). A document already saved that way is corrected by opening it and saving again.
- **Text PDF: name printed on two rows.** In a table read by position, a value wrapped above and below its line (a long name) no longer makes the other stacked values of the invoice be read as section titles (session number and end date lost, wrong section).
- **Text PDF: table continued on the next page.** The footer of the page and the header of the next one are no longer read as invoice lines.
- **File versions: the editor stayed on the first file.** Choosing another file while one is open in the editor now shows the other file; unsaved changes are asked about first.
- **Text PDF: fields of the header printed again on the next page.** On an invoice of several pages, the header repeated on a following page no longer produces a second set of fields (ending in _2).

---

## 2026.11.25.1 — 2026-11-25 \{#v2026-11-25-1\}

### Improvements
- **List filters: include, exclude, empty, not empty.** In the Advanced Filters panel and in the table's column filters, a dropdown filter has an operator button: one of the selected values (as before), none of them, no value, any value. Exclude keeps the rows with no value. Saved views keep working.
- **Explorer: "not equals" on a coded field** (status, reason, type…) now also keeps the rows where the field is empty.
- **Buyer electronic address: SIREN by default, now optional.** UBL Defaults › Scheme IDs has a box "Use the SIREN when the buyer has no electronic address", ticked by default. Unticked, an invoice whose buyer has no address is produced without one and stops at validation (address mandatory).

### Fixes
- **Validation of very large invoices.** An invoice of several thousand lines no longer stays in validation without ending: a 10,000-line invoice is now validated in about 20 seconds. The findings are the same as before. E-reporting declarations get the same correction.
- **Processing rules: "XPath on the document".** The field now accepts a path (`Facture_Entete_S4/Type_document_ID80`); until now only a bare element name worked and a rule written with a path never matched. A path that finds nothing falls back on its last element name. An attachment path's `{…}` placeholders read a path the same way.

### Upgrade
- Run the upgrade so each environment receives the new stylesheets. Nothing changes until the box is unticked.

---

## 2026.11.23.1 — 2026-11-23 \{#v2026-11-23-1\}

### Improvements
- **Mapping: "different from" in a condition.** In the extension fields, item properties and notes (document and line), the `=` of a condition is a button that switches to `≠`: the row is emitted when the element matches none of the listed values. An absent or empty element counts as different; `≠` with no value means "element not empty".
- **Mapping: several conditions on a row.** `+` in the condition cell adds a condition, each with its own `=` / `≠`; the row is emitted when all of them hold. Two rows for the same element cover an "either case" rule.

### Upgrade
- Run the upgrade so each environment receives the new common stylesheet. Existing mappings are unchanged.

---

## 2026.11.21.1 — 2026-11-21 \{#v2026-11-21-1\}

### Improvements
- **Explorer: new page layout.** View, Period, Rows, Measures and Filters are one card each; the view is picked with icon buttons; the result is a panel whose heading says what the run returned. Save, Delete, Excel and PDF are in the page header.
- **Explorer: Definition button.** It hides the fields and the shelves so the result takes the whole page. A saved analysis opens on its result, a new one on its definition; with the definition hidden, the period stays on the View line.
- **Explorer: code or label.** A row on a coded field (status, reason, type…) chooses what it shows: code and label together as before, the label, the code, or two columns. The table, the pivot, the charts, the PDF and the Excel follow, and the choice is saved with the analysis; two columns applies to the table, the others then keep code and label together. Scheduled reports keep code and label.
- **Explorer: Excel of an analysis.** The header's Excel button exports the result as shown, the cross table for a pivot.
- **Explorer: fields list.** Expand all / collapse all next to the search, and each field shows the name used in calculated fields.
- **Explorer dashboards: layout by hand.** In Edit layout a tile is moved by dragging its grip and sized by its corner; the arrow keys do the same.

---

## 2026.11.20.1 — 2026-11-20 \{#v2026-11-20-1\}

### Improvements
- **UBL Defaults: invoice lines carried as a document charge or allowance.** Rules in Allowances / charges name the source lines that are not invoice lines for the standard, such as a freight line: conditions on the line's fields, charge or allowance, reason code from the list or read from a field of the line. A matching line leaves the invoice lines and is added up per reason code and VAT rate as a document-level charge or allowance; the totals follow. The source and the PDF are unchanged. General rules, overridable per document. Requires the upgrade; without a rule nothing changes.
- **UBL Defaults, companies: scheme of the electronic address (BT-34).** A company can carry its own scheme next to its electronic address, for example 9940 with the VAT number for a company in Monaco. Left on the general scheme, nothing changes. Also available in a document's company override. Code 9940 (Monaco VAT number) is added to the scheme list. Takes effect once the UBL Defaults are saved.

### Fixes
- **UBL Defaults, VAT tab: exemption code by source code.** Changes to this mapping in the general defaults were not written to the file although the page answered Saved. They are now saved; the other VAT mappings were not affected.

---

## 2026.11.19.1 — 2026-11-19 \{#v2026-11-19-1\}

### New
- **NomaUBL in Claude Desktop and Claude Code (MCP).** Claude can question the instance under the user's own account: invoices and their history, validation errors, e-reporting, dashboards and period figures, server log, settings, documentation. Read-only; the user's companies and data scope apply. Off by default: Settings › Global › AI › MCP server. Requires a valid licence.
- **Data Explorer and setup review from Claude.** Claude can also run any Explorer aggregation (grouping, measures, filters, period, Top N) and the saved analyses, and review the setup: configuration objects, configuration check, scheduled jobs, rule sets, licence state. The Explorer tools need the Explorer page, the setup tools the Settings access; secrets are never shown.
- **Sample files for Claude.** A customer's XML or PDF can be given to Claude to work on: added in Profile › Sample files, or sent from Claude Desktop, which reads only the samples folder chosen in the extension settings. Claude then reads the structure of an XML or converts a PDF with a document's settings, trying table anchors without saving. Samples are working copies, never processed or sent, removed after 7 days.
- **Attach a file in the assistant.** The paperclip of the AI assistant attaches an XML or a PDF to a question; the assistant reads it with the message, and can convert a PDF with a document's settings or check a document's mapping on it, as Claude Desktop does. The file is kept with the user's sample files for 7 days.
- **Mapping work from Claude.** Auto-mapping from a sample, as in the mapping editor: send an XML or a PDF of an invoice, Claude proposes the mapping (and, for a text PDF, the extraction rules), checks it and reports what is missing. Claude also reads a document's saved mapping and the variables its rule set requires, then checks a mapping on a sample and shows the UBL it gives, with other values tried on top of the saved ones. The sample follows the steps of a real run: a PDF converted as a text PDF or a JD Edwards PDF according to the document, the pre-processing stylesheet, the burst into invoices, the sign inversion. Nothing is saved: Claude gives the values to enter in the mapping editor. Requires Settings access.
- **Changes from Claude, when allowed.** A new setting, Settings › Global › AI › MCP server › Allow changes over MCP (off by default), lets Claude, when the user asks, save an Explorer analysis, save mapping values in a document's stylesheet, save a document's PDF to XML settings, and create a document (by source: XML, PDF, UBL or connector, with its own blank stylesheet, or from an existing one) or update its settings. Each source keeps its own rules: text PDF settings are refused on a JD Edwards document and the reverse, and a UBL document has no mapping. Apart from the analysis, these need Settings access; passwords, tokens and keys cannot be set this way. The previous version stays in the file or configuration history, and every change is written to the server log with the user's name.
- **AI usage.** A new view of the Diagnostics page shows what the in-app assistant, the mapping auto-map and Claude (MCP) were used for: turns, users, tokens read and written with the share served from the cache, tool calls and failures, by user, day, channel, model and tool, and each turn with its tools. Kept: who, when, the model, the counters and each tool's name and input summary; never the question, the answer or what a tool returned. Granted per role as the AI usage view; kept 90 days unless set otherwise in Settings › Global › AI.
- **Sign-in from Claude without a token.** A client given only the address of the MCP endpoint (Claude Code, a claude.ai connector when the instance is reachable from the internet) opens the browser on NomaUBL: the user signs in as usual, password or SSO, and allows the client for 30, 90 or 365 days. The access appears with the user's tokens in the profile window and is revoked there. Behind a proxy, set Settings › Global › Authentication › Public address, the address also used by password reset links. In the list of tokens, such an access shows the name of the client it was allowed for. The pasted token and the Claude Desktop extension keep working.
- **Several instances in Claude Desktop.** The extension downloaded from an instance now carries its environment and address in its name (NomaUBL – prod · host), so the extensions of several instances install side by side instead of replacing one another, each with its own token. An extension installed before under the plain name NomaUBL is to be removed and installed again.
- **Role feature "MCP access".** Only the roles that have it can connect Claude; no role has it by default.
- **Personal tokens.** Profile › Claude (MCP): create a token (30, 90 or 365 days, shown once), list and revoke them. A password change or a disabled account ends them.
- **Claude Desktop extension.** Profile › Claude (MCP) › Extension downloads a file to open in Claude Desktop: the server address is already filled in, only the token is asked. Nothing else to install.

### Improvements

- **Assistant and Claude: companies and data scope.** The invoice list, the e-reporting list and the invoice file given by the AI assistant now keep to the user's companies and data scope, as the lists of the application do. The server log, the technical dashboard and the implementation report are given only to a role that has the matching page or Settings access; PDF to XML follows the processing page.
- **Tokens ended by an administrator.** A password set by an administrator, or the deactivation of an account, removes the user's Claude tokens, as the user's own password change already did.
- **Sample files tab.** The profile window lists the user's sample files in their own tab, for every user: a file attached in the assistant is found and deleted there. Old samples are removed every day, whether the user comes back or not.
- **Settings wording.** The System Prompt help says it replaces the built-in prompt; Custom Tools says it concerns the in-app assistant only. The MCP access role feature and the Claude Desktop extension's settings are in French for a French interface.
- **Values longer than a column no longer stop a run.** A text of the invoice longer than its column in the NomaUBL tables (a customer name over 40 characters, a long reference or message) is shortened to the column's size when it is written, instead of failing the insert; the UBL keeps the whole value. The size is the table's own, read from the database, so a column that was widened is used at its real size. Codes and keys (document type, company, status) are never shortened. The server log reports each column concerned once.
- **Integrity reports: BIP jobs.** A check that integrates BI Publisher jobs has a new setting, Extract (input, output or both), so its action fetches the same files as the scheduled fetch of those jobs; until now it always took the input. The "BIP jobs not integrated" query template also lists a job whose run ended on a failed insert, since no invoice was created. Checks already saved keep their query and extract the input unless changed.

---

## 2026.11.18.1 — 2026-11-18 \{#v2026-11-18-1\}

### Improvements
- **JD Edwards print queue: reports running in subsystem.** A report running in subsystem keeps the same job number until it is restarted, and each trigger adds an entry to the print queue under that number. The scheduled fetch now picks up every trigger, each as its own batch, instead of the first one only. The first batch of a job number keeps its usual name (`report_version_job`); the following ones add the entry's number (`report_version_job-entry`). The "after generation" action (remove or update the JD Edwards entry) applies to the entry just processed, not to the whole job number. Fetching by job number alone (manual extraction, command line) takes every entry of that number; `job-entry` takes one. The host must be scanned by completion date, which is the case after its first scheduled batch. The command-line batch scan still goes by job number and does not see later triggers. Nothing changes for a report that does not run in subsystem.

---

## 2026.11.16.1 — 2026-11-16 \{#v2026-11-16-1\}

### Improvements
- **PDF to XML: tables in several sections.** A new setting of a PDF document, "Rows ignored", names the rows inside the table that are not invoice lines, such as the subtotal closing each section. The table is then read to its end, each line carrying the title of its section, with "Table end" set on the row after the last section. The setting is in the document editor (PDF extraction) and on the PDF to XML page, where it can be tried before saving. Left blank, nothing changes.
- **Processing rules: "Treat as document type" also sets the invoice's transaction type.** An invoice matched by such a rule now carries the rule's type in its UBL, instead of the type read from the source: the transaction type column of the lists, the statistics, the type and the archive-only flag given to the platform, the public-sector checks and e-reporting all follow the rule. Until now the rule only changed the send, validation and output settings applied. Invoices already processed keep their type until they are reprocessed; a rule that moves B2C or international B2B invoices to another type takes them out of the e-reporting declaration.

---

## 2026.11.13.1 — 2026-11-13 \{#v2026-11-13-1\}

### Improvements
- **Menu that follows the window width.** On a small laptop or a tablet (window of 1100 px or less) the menu folds to its icons by itself and its bottom button opens it over the page, which keeps its full width. On a phone-width window the menu is hidden and opens from a button at the top left; choosing a page closes it. On a wide window nothing changes.
- **Top bar that no longer overlaps.** The language, theme, notifications, account and AI buttons sit at the right of the title row: on a narrow window the title shortens and the subtitle is hidden, and the buttons no longer cover it.
- **Lists on a small screen: the grid always stays visible.** On the invoice, document, e-reporting, integration error and processing log lists, the Advanced Filters panel now scrolls inside itself when the window is short, and the page scrolls if needed, so open filters no longer push the grid out of the screen. The period and quick filters go to a second line when they do not fit.
- **Dashboards on a narrow window.** Tiles and charts of the Synthèse, Statistics, Operations and Technical dashboards go down to one column without a horizontal scroll bar, with smaller margins.
- **Lists shown as cards on a phone-width screen.** Each row of a list becomes a card with one line per visible column, its title on the left and its value on the right; no more sideways scrolling. Columns, saved views, search and filters work as before; sorting by a column header remains a wide-window gesture.
- **Windows on a phone-width screen.** The invoice, document and e-reporting windows take the whole screen, with the title on one line and values that wrap between words; the other windows take the full width.
- **AI assistant and notifications on a narrow window.** The assistant opens over the page when there is no room beside it, and the notifications panel stays inside the window.
- **Upgrade: a database error no longer stops it.** A statement the database refuses (missing rights, a rule of the DBA) is now a warning: the configuration, the files and the stylesheets are upgraded all the same and the service starts. The console, the report and the Upgrade history page list each refused statement with the database's message, and a script `upgrade-<date>-schema-pending.sql`, in `upgrade-reports`, holds the statements to run with an account that has the rights. The next upgrade tries them again and skips what is already in place. Until then, the feature these statements serve is missing.
- **Upgrade: the service is started again in every case.** When the upgrade itself fails, `nomaubl.sh upgrade` now restarts the service that was running, shows the failure and still ends with the error code.
- **Database scripts without table and column comments.** The `COMMENT ON` statements are removed from the installation script and from the 2026.11.11 migration: they brought nothing to the application and could be refused on a JD Edwards database. An upgrade that stopped on them goes through on the next run.

---

## 2026.11.12.1 — 2026-11-12 \{#v2026-11-12-1\}

### Improvements
- **Launch script: environments in another folder.** `ENV_HOME` in `nomaubl.conf` names the folder that holds the environments, with their PID and log files; a relative path is taken from the script's folder. Unset, they stay next to the script, as before.
- **Launch script: one master key per environment.** In `JAVA_OPTS`, `%ENV%` stands for the environment given on the command line and `%ENV_HOME%` for the environments folder, e.g. `-Dnomaubl.master.key.file=%ENV_HOME%/%ENV%/.nomaubl/master.key`. A `JAVA_OPTS` without them behaves as before.
- **Licence expiry shown and announced.** Settings › Global › License shows what the saved key gives: customer, plan, expiry date and user limit, or why the key is refused. From 30 days before the expiry, a banner reminds the users who have the Settings page.
- **User limit of the licence.** A licence may set a maximum number of enabled accounts. Once it is reached, creating a user, enabling a disabled one and the automatic creation of an account at a first SSO sign-in are refused; accounts already enabled keep working. The users list shows the enabled accounts against the limit. A licence without a limit changes nothing.
- **Licence usage report as a scheduled job.** Once a day, the server sends the licence tool the number of invoices per month (issued and received), the number of enabled accounts, the environment name and the version, with the licence key; no invoice content and no user name. The send is the "Licence usage report" job of the Scheduled jobs page (kind System): its run history shows what each send carried and the answer received, a send that fails is shown as the run's error, and "Show data sent", in the job's window, displays the exact data. Run now and Pause work as for the other jobs. Without a licence key the job is off.

---

## 2026.11.11.1 — 2026-11-11 \{#v2026-11-11-1\}

### Improvements
- **Saved views on every list.** A view picker in the list toolbar saves the current display under a name and brings it back in one click: visible columns and their order, grouping, sort, rows per page, column filters and, on the lists that have them, the Advanced Filters and the period (with its date basis). "Standard" remains the layout set in Settings › List views.
- **A view to open the list on.** Each user can choose one of their views as the one a list opens on.
- **Relative periods in a view.** A view saved on "This month" or "Last month" follows the calendar; only a custom range keeps its dates.
- **Views follow the user.** They are kept in the database, so the same views are available from any browser and on every server of an environment.
- **Shared views.** A user whose role has the new "Share views" action can share one of their views with every user, and stop sharing it. The others find it under "Shared views" with its owner's name and can save their own copy; only the owner changes it. A role with a restricted action list does not have the action until it is ticked in the role editor.
- **Column widths on the lists.** Drag the right border of a column header to widen or narrow it. Widths are saved with the view; "Reset widths", in the Columns menu, returns to the widths set in Settings. Once a width is changed, the list scrolls sideways when its columns are wider than the screen.
- **Entry forms for the invoice editor.** In Settings, "Add entry form" defines a simpler editor (listed under Views & UI): for each section and field, shown, read-only or hidden, with an optional default value and a "required" tick; a Preview button opens the editor on the form. A hidden field keeps its value, so a simple form never loses data from a rich invoice.
- **Warning on a form that cannot produce a valid invoice.** The form editor lists the fields the default rule set requires that the form hides or locks without giving them a value.
- **Forms per role.** In the role editor (Actions tab), tick the forms a role may use and the one the editor opens on. With several forms, a picker appears in the editor's header. A role without any form keeps the complete editor: nothing changes until a form is granted.
- **Forms move by promotion.** Entry forms are a new kind on the Promotion page.
- **Upgrade.** Views need a new table, F564256: run `nomaubl.sh upgrade <env>`. Until then the lists work as before, without the picker.

### Fixes
- **Invoice editor: "+ Price" and "+ Delivery" on a line.** The two buttons now open their block; "+ Delivery" did nothing, and "+ Price" did nothing on a line without a unit price.
- **Invoice editor: labels without field codes.** The price, preceding invoice, buyer identifier and despatch advice labels no longer carry their BT / BG code.
- **Promotion to a target with a self-signed or internal certificate.** A promotion target has a new "Check the server certificate" option (Settings › Promotion targets), ticked by default; untick it when the push fails on the certificate. The error now says so.

---

## 2026.11.10.1 — 2026-11-10 \{#v2026-11-10-1\}

### Improvements
- **Buyer agent: every field.** In the XSL Editor, the buyer agent now has its legal name, SIREN, VAT number, electronic address, role code, identifiers, full address and contact. The legal name, required in this block, takes the trading name when left empty, so existing documents need no change. Other environments need `nomaubl.sh upgrade <env>`.
- **Electronic address scheme set automatically for the agent and the payer.** As for the seller and the buyer, it takes the default scheme (0225); the payer's scheme field is removed from the XSL Editor.
- **Customer contact in the PDF.** The customer box now shows the contact name, phone and email when the invoice carries them, each with its own option in the PDF template. On a self-billing invoice, this is where the issuing company's contact appears.

### Fixes
- **No resend after a failed validation.** An invoice in "Validation failed" is no longer sent to the platform: the Resend button is hidden, "Resend selected" counts only the invoices that can be sent, and an automatic retry leaves those invoices aside. Correct the invoice or reprocess it in full first.
- **Resend hidden once the platform has processed the invoice.** In the invoice window, the button no longer appears on a status the platform has returned, where the send was refused anyway.

---

## 2026.11.08.1 — 2026-11-08 \{#v2026-11-08-1\}

### Improvements
- **Seller legal information (BT-33) as free text.** In UBL Defaults › Suppliers, each company has a "Legal information" field written as is in the invoice (legal form, capital, RCS, registration number…). A document can set its own through a new XSL Editor variable. Without text, the capital and APE wording stays as before. Other environments need `nomaubl.sh upgrade <env>`.
- **Order line number and customer order reference shown separately.** In a PDF template's line table, each has its own option.
- **PDF template options in plain words.** Option labels no longer carry field codes.

### Fixes
- **No more "Capital Euros" without an amount.** A company with neither legal text nor capital no longer gets this mention.
- **Long contract reference.** An invoice whose contract reference exceeds 20 characters was missing from the invoice list; it is now listed, with the reference shortened in the list only (the invoice keeps it in full).
- **Text PDF: values next to another column.** A value no longer includes the text printed further right on the same line, such as an address in a second column; that address now gives its own address block.
- **Text PDF: values over several lines.** A value that wraps onto the next lines (a training title, for example) is read in full.
- **Delivery identifier labelled after its type.** In the PDF delivery block, the identifier now shows its type (SIRET, GLN…) instead of "ID".
- **Order reference taken from a line.** When only the lines carry an order reference, it no longer appears as the invoice's order reference in the PDF, the invoice window and the database.

---

## 2026.11.06.1 — 2026-11-06 \{#v2026-11-06-1\}

### Improvements
- **PDF to XML page (Processing menu).** Choose a text PDF and read the XML it produces, with or without a document's settings, then download it.
- **Set a PDF's table by clicking its rows.** On that page, click the first and last header rows, then the first row after the lines: the settings are worked out, tried at once and saved to the document on request.
- **Table headers printed on several rows.** A new "Header rows" setting (document, PDF extraction) merges the header per column and places cells stacked on a line in their own column. Documents that don't set it convert as before.
- **AI Auto-Map: review before applying.** Each proposal shows its path, the value it holds in the sample and your current value, checked against the file. New paths are ticked; changes to existing values and paths not in the sample are not.
- **AI Auto-Map: better proposals.** It now reads sample values and format hints, so it picks the element holding exactly the expected data, and lists required fields still empty.
- **AI Auto-Map: extraction rules for PDF sources.** For values merged or missing in the XML, it proposes rules showing what they extract; they can be saved on the document, then the PDF is converted and mapped again.
- **Document key from the PDF to XML page.** Pick the invoice number element: a number such as 36834.FU is split into number and type, and saving sets these on the document with the company and a blank burst key.
- **VAT summary of a PDF.** A second table can be read into a repeating group, one line per rate, even with another block printed beside it; set it by clicking its rows on the PDF to XML page.
- **Input PDF embedded in the invoice.** On a PDF-source document, LISIBLE and Attachment have a new "source" choice that embeds the input PDF itself, as LISIBLE or PJA, instead of a rendered one.
- **Legal notes per company.** In UBL Defaults › Notes, and in a document's override, a company can have its own set of notes in place of the general ones; a company without its own shows the general notes. Other environments need `nomaubl.sh upgrade <env>` for this to apply.
- **JD Edwards PDFs on the PDF to XML page.** A JD Edwards tagged PDF can be converted there too, with a manifest or a starter one, and its burst key, document ID, type and company saved on the document.
- **New document from the PDF to XML page.** Creates a document for the converter in use, ready to receive the settings tried on the page.
- **JD Edwards reports with other sections.** A new invoice key (document setting, or picked on the page) writes one invoice per document number with the sections as printed, for reports that don't follow the standard layout. Documents without it convert as before.
- **Find the company from the invoice.** A document can find its company by VAT number, SIRET or SIREN in the supplier companies: from an element for PDF and XML sources, from the seller or buyer for UBL. No match stops the invoice. The PDF to XML page shows the company found.
- **Several invoices in one text PDF.** A new setting gives one document per invoice number, and the embedded source PDF holds only that invoice's pages.
- **JD Edwards PDFs on Process Document.** XML-source documents accept a PDF there, converted with the document's invoice key and the watched folder's manifest.

### Fixes
- **PDF attachments on file names with spaces.** Any attachment failed when the input file name held a space; it now works.
- **Values printed together in a text PDF.** A value followed by labelled parts (SIRET - VAT - NAF) and an IBAN followed by its BIC now also give separate elements. The first element keeps only its own value.
- **Status polling no longer fetches the last event again.** With the watermark set to "Last event", the newest event came back on every run until a newer one existed. A poll with nothing new now returns nothing.
- **AI Auto-Map errors.** The real error is shown instead of "no JSON", and an answer can no longer be damaged in transit.
- **PDF totals printed larger than their label.** A value printed slightly lower than its label, such as Total TTC, is now paired with it.

---

## 2026.11.05.1 — 2026-11-05 \{#v2026-11-05-1\}

### Improvements
- **Import status for several invoices in one request.** A new "Import group size" setting (Settings › E-invoicing › Status) sends up to that many invoices per request, for platforms that accept a list of ids (TX2: 10, with `{{uuids}}` in the endpoint body). An invoice absent from the response stays pending. At 1, the default, nothing changes.
- **Request limits per platform.** Two new connector settings, off by default: a minimum interval between requests and an error limit over 120 seconds. They apply to everything calling that platform from the server, sends, status polls and processing runs included. After a 429, requests wait and the refused one is retried once. Suggested for TX2: 300 ms and 20, on every connector calling it.

### Fixes
- **A connector body with a syntax error no longer stops the server.** A body that is not valid JSON, such as a misplaced quote or a stray bracket in an endpoint saved from Settings, is now kept as typed and the configuration stays readable. Before, it could make whole sections of the configuration disappear and prevent the next start.
- **Brackets in configuration values.** A value containing `[`, `]`, `{` or `}` is read correctly.
- **Clear error on a damaged configuration file.** A file edited by hand with a syntax error is refused at startup and during an upgrade, with the file, line and column, instead of running on a partial configuration. An instance whose file has such an error must have it corrected to start.

---

## 2026.11.04.1 — 2026-11-04 \{#v2026-11-04-1\}

### Improvements
- **Document-level allowances and charges (BG-20 / BG-21).** The variable mapping of a document gains a "Document Allowances/Charges" section: repeating element, allowance or charge indicator, reason code and text, amount, base, percentage, VAT rate and category. Each occurrence becomes an allowance or a charge on the invoice, and the totals (sum of lines, total allowances, total charges) follow. Templates in place get the new fields on upgrade, empty: nothing changes until they are mapped.
- **Allowance and charge reason codes.** Two new lists: allowance reasons (UNTDID 5189) and charge reasons (UNTDID 7161), in French and English. In the UBL defaults, the default code is picked from the list and fills the reason text; a source code can be mapped to a code of the list, globally or per document. When the source gives no reason text, the label of the code is used.

### Fixes
- **UBL validation keeps the file.** Validating an XML source no longer deletes the file from the input folder, whether it was uploaded or picked from the server.
- **Process document: file picked from the input folder.** A file chosen in the template's own input folder was emptied before processing; it is now processed as is.
- **Document charges total.** A charges total mapped alone (without charge lines) is now taken into account in the sum of lines, as the EN 16931 totals rule requires.

---

## 2026.10.30.1 — 2026-10-30 \{#v2026-10-30-1\}

### Improvements
- **Server settings outside the control script.** `nomaubl.sh` reads an optional `nomaubl.conf` placed next to it, for the settings proper to a server (Java options such as the memory or the master key location, the default port). The script itself no longer needs to be edited, so replacing it on an update keeps these settings.

### Fixes
- **PDF templates: setting the default no longer erases the global settings.** Choosing a default PDF template (or going back to the factory default) cleared every other global setting — database connection, schema, paths, scheduled batches. Only the default template is now changed. On an instance where it happened, restore `config.properties` from its version history (snapshot taken just before the change).

---

## 2026.10.29.1 — 2026-10-29 \{#v2026-10-29-1\}

### Fixes
- **Invert sign: price discount kept on credit notes.** On a credit note printed with negative prices, the gross price and the price discount (BT-148, BT-147) were dropped when they had to be derived from the net price, which French validation can reject; prices are now read as absolute values and both are emitted. A gross price or discount written with a decimal comma is read as well.
- **Invert sign "All documents": discount lines on invoices.** On an invoice whose spool prints every amount negative, the normal lines were turned into document discounts and the discount lines kept as invoice lines; the sign is now read after inversion, so only the discount lines become document discounts. "Credit notes only" and "No" are unchanged.

---

## 2026.10.27.1 — 2026-10-27 \{#v2026-10-27-1\}

### Improvements
- **Reprocess from the command line: shorter output.** `reprocess` now prints the start, each batch and the result, plus only the errors and warnings of the processing; `--verbose` prints every line as before. The web Reprocess screen still shows the full live log. `nomaubl.sh reprocess <env>` now accepts `--full` and `--verbose`.
- **Command-line script: every command available.** `nomaubl.sh` gains `fetch-received`, `send-waiting`, `status-integrity`, `status-order-check`, `purge`, `audit`, `report`, `techreport`, `validate-ddl` and `demo`, with their options; its help lists them, and `watch-folders`. The upgrade does not replace the script: copy the new `nomaubl.sh` next to the jar.

### Fixes
- **Reprint no longer fails on a UBL that cannot be rebuilt.** A reprint delivers the readable PDF and XML and keeps the archived UBL as the reference; when the UBL can no longer be regenerated from the source, this is now a warning, the invoice counts as reprinted and gets its reprocess marker. Before, it was counted as failed and stayed eligible, so the next run delivered its PDF and XML again.
- **Processing summary reflects invoices in error.** When an invoice of a file hits an error while the file itself goes through, the end of the run says how many invoices are in error instead of "completed successfully", and the batch summary counts the file "with invoice errors" instead of OK.
- **Oracle: "character set mismatch" with Exclude reviewed errors.** On databases whose invoice columns use the national character set, the dashboards, Statistics and the invoice list failed with ORA-12704 since the previous update whenever Exclude reviewed errors was on; they load again, with the same result.
- **Readable separators in command-line output.** The run, batch and reprocess lines use plain dashes and arrows, which no longer turn into odd characters in cron mails and log viewers.

---

## 2026.10.25.1 — 2026-10-25 \{#v2026-10-25-1\}

### Improvements
- **Explorer PDF: readable pivots.** In a PDF, each row level of a pivot gets its own column, group rows and the total are in bold, and a single measure no longer repeats its name in every column header.
- **Explorer: build your own analyses.** A new Explorer page, next to Reports, replaces the Requêteur tab. On the left, the fields of seven entities around the invoice (invoices, archived documents, lifecycle events, validation findings, invoice lines, VAT breakdown, notifications); drag or click them onto the Rows, Measures and Filters shelves, pick a period on any date, then run the analysis as a table, a pivot with totals, or detail rows. Dates group by day, week, month, quarter or year; measures are count, distinct count, sum, average, min and max, in real units; a filter on events or lines selects the invoices that have such a row. A result row or pivot cell opens the rows behind it, and a detail row opens the invoice. Analyses are saved and shared, one file each, promotable; the saved reports of the former query tool are converted automatically. Granted per role with the new Explorer page. Works unchanged on every supported database.
- **Explorer: charts.** An analysis can now be drawn as bars (vertical or horizontal, grouped or stacked), a line or area, a pie or donut, or KPI cards. The second row field gives the series, with the ten largest and the rest grouped as Others; dates read in order, other categories by size. Hovering shows the values, clicking a bar, point or slice opens the rows behind it, and the chart downloads as PNG. Switching between table, pivot and charts does not run the query again; the chart options are saved with the analysis. The toolbar keeps the entity, the views, Top and Run on one fixed row, the options of the current view on a second row.
- **Explorer: dashboards.** The Explorer gains a Dashboards mode: saved analyses become tiles on a four-column grid, each with its width and height, its chart, table or pivot, and one period at the top applied to every tile. A tile drills like its analysis and opens it in the editor; dashboards are saved and shared like analyses. Analyses and dashboards can be promoted to another instance, a dashboard bringing its analyses, and the implementation report lists them. A daily digest can send a saved analysis: it runs over the digest's window and arrives as a spreadsheet.
- **Explorer: calculated fields, richer pivot, ready-made analyses.** An analysis can define calculated fields with a small expression language — arithmetic on amounts, the age of an invoice or the days between two dates, conditions and choices such as `age(dueDate) > 30 ? 'late' : 'on time'` — tested on a few rows before use and usable as rows, measures or filters; it runs the same on every supported database. The pivot nests its row fields with collapsible subtotals and shows each cell's share of its parent or of the total. Twelve analyses and three dashboards come ready for IT (Operations), accounting (Month end) and audit (Audit period); they are installed once and never overwritten, so they can be adapted. One of them reproduces the status statistics of the Reports page, whose tab stays as it is. Every analysis has an option to exclude reviewed errors. The cross table and a whole dashboard export to Excel, the dashboard one sheet per tile; the saved analyses and dashboards are listed by audience and name. Saving opens a window with the name in the interface's language, who can see it (everyone or only me), Save and Save as — Save as is how a provided analysis or dashboard is copied and adapted. A coded field shows the labels of the list chosen for that column in Settings › List views (Invoices, E-Documents, Integration errors), so a short list for the transaction types applies to the Explorer as well. An analysis or a dashboard exports to PDF in the audit report's layout — cover page with environment, period, date, author and version, contents for a dashboard, running headers — with each chart and all its data, filters noted. In a calculated field, the fields and the functions are picked from lists and inserted at the cursor. A daily digest can send a saved analysis or a whole dashboard, as Excel (one sheet per tile) or as a PDF in the same layout, built on the server over the digest's window; the lists show the names and audience groups of the Explorer. Picking a saved analysis runs it at once with its own period, as a dashboard tile does.
- **Settings: Custom data.** The custom lists leave Reference data for an area of their own, Custom data, right after it in the Settings navigation.
- **API connectors: platform endpoints folded.** The "Endpoints NomaUBL uses" block of an API connector is collapsed by default, with a count of the endpoints configured, since it only concerns platform connectors.
- **Invoice types: complete list, invoice or credit note.** The invoice types list now holds every UNTDID 1001 code accepted by EN 16931, each marked Invoice or Credit note in a new Type column. That type decides whether a document is produced as a CreditNote and whether it counts negatively in the e-reporting B2C totals. On upgrade, an existing list receives the missing codes and its codes get their type, labels unchanged.
- **Payment means: complete list.** The payment means list now holds every UNTDID 4461 code, with French and English labels; an existing list receives the missing codes on upgrade.
- **VAT categories: Canary Islands and Ceuta / Melilla.** The VAT categories list gains L (Canary Islands general indirect tax, IGIC) and M (IPSI, Ceuta and Melilla); an existing list receives them on upgrade.
- **Units of measure: more codes.** The units list gains 24 common UN/ECE Rec 20 codes — area, length, weight, volume, energy, time, hundred and thousand, lot and packaging (bag, bale, box, carton, drum, jerrican, pallet, package, roll); an existing list receives the missing ones on upgrade.
- **JDE SQL connector.** A ready-made `jde-sql` connector comes with prebuilt queries for the JDE database, `getUDC`, the values of a user-defined code (product code and code type) as code and labels, for example to fill a custom list, and `updateInvoiceStatus`, which puts an invoice's receivable lines on pay status H and stops their dunning letters unless already paid, for example from an invoice action, and `getCompanies`, the JDE companies with their names. Set its connection, schema and control schema once; queries write the schemas as `{{schema}}` and `{{ctlSchema}}`, so the same query runs on every JDE environment. Every SQL connector gains the control schema field and both placeholders.
- **Upgrade: new connector endpoints and queries.** On upgrade, a shipped API or SQL connector already present on the instance receives the endpoints or queries it lacks, matched by name; its connection settings and its existing endpoints and queries are kept. The upgrade report lists what was added.
- **List views: value lists by default.** On a new installation, the Invoices, E-Documents, Integration errors and E-Reporting lists show labels for document types, companies, activity codes, processing categories, review, invoice types, countries and reason codes, picked from lists in their filters, with the same column names across pages (Party Number, Party Name); E-Documents also gains the status, document type, reason, due date, UBL number and template columns, with their filters. An instance that has saved its list views keeps them.
- **Custom lists filled from NomaUBL's own tables.** A custom list's sync source can now be the NomaUBL database: Sync now adds the activity codes, sub-types, document types, companies, business units or send-to-PA flags found in the archived documents, or the levels found in the validation findings, and keeps the labels already entered. New lists come ready: sub-types (refreshed this way, like activity codes), send to PA, validation levels, validation sources and the e-reporting direction (inbound purchases, outbound sales), the E-Reporting list's former Flux column now named Direction; the company list syncs from the JDE SQL connector. Validation rules get a built-in list, kept in step with the Schematrons, that shows each rule with its description in the columns, filters and Explorer of Integration errors and Diagnostics › Failures. E-Documents, Integration errors and Failures use these lists, and the company filter of Failures becomes a list.
- **E-reporting: generate by direction and company.** The Generate dialog chooses the direction — outbound (sales), inbound (purchases) or both — instead of the 10.1 / 10.3 flux chips, which had no effect since each report carries both flows; the company is picked from the companies list, blank for all configured companies. The unused Flux setting of the e-reporting settings is removed.
- **Company pickers.** The VAT declaration, the audit report, the archive source of Extract and process and the integrity check of status retrieval choose their company, or companies for the audit report, from the companies list (code and name), like the list filters; with the list still empty, the text field remains.
- **Processing log: filter by status.** In the grouped view, the processing log filters the runs by status: OK, error, or partial (start or end missing).
- **Diagnostics: kinds and severities as lists.** Failures picks its kinds (with their counts) and the server log its severities from a multi-select list instead of a row of checkboxes; nothing selected means all.
- **Explorer: findings per day, validation or integration.** The ready-made analysis of the Operations dashboard now splits each day's findings into validation (the invoice data broke a Schematron or XSD rule, customer packs included) and integration (a technical step failed: platform, database, transformation, PDF, XML, UBL generation, validator, processing), instead of one colour per Schematron pack; a copy left untouched is updated on upgrade.
- **Billing overview (Synthèse).** A new page right after the Dashboard, for accounting, sales and the board, speaks in amounts and labels, never status codes, with a Sales / Purchases switch next to the period. It is the page NomaUBL opens on (the Operations dashboard under a restricted licence), first in the menu, on this month by default. Four headline figures, each compared with the matching earlier period — this month to date with the same days of last month, a whole month with the previous month, a quarter with the previous quarter, this year to date with the same dates last year: revenue excl. VAT, net of credit notes (invoices and credit notes shown under it), VAT, the number of invoices and credit notes, and the transmission rate — the share of the amount transmitted, with how many invoices were issued and how many not yet (acceptance rate for purchases). Below: twelve months of amount split into transmitted, in progress, to correct, and refused or disputed; "What needs a decision", all dates, in amounts incl. VAT — one line per business status (refused, disputed, suspended…), rejected by the platform, to correct before sending — each opening the invoices concerned; the split per company and per transaction type (national B2B, international B2B, B2C); and for sales, per company the last e-reporting declaration and the next period due. The period picker carries the date basis (document date by default), and "Exclude reviewed errors", on by default, also applies to what needs a decision. Visible with the Dashboard access.
- **Billing overview: PDF export.** A PDF button on the Billing overview downloads the page in the audit report's layout: cover page with the period and the direction, key figures with the previous period and the change, the twelve-month chart stacked and coloured as on screen with its table, what needs a decision, and the splits per company, per transaction type and, for sales, e-reporting. In every PDF chart, round axis steps; in PDF tables, amounts line up on the right in both languages.
- **Invoices: status by stage.** The row of status chips and its "+N more" menu give way to five stages, as on the dashboards: to correct, decision needed, processing, at the platform, completed, each with its count. A click on a stage shows all its statuses; its arrow lists them with their counts to tick one or several, across stages. The counts follow the period, the direction and Exclude reviewed errors, like the list.
- **Statistics dashboard.** A new Statistics page, the fourth dashboard after the Billing overview, Operations and IT, shows where the invoices of the period stand, sales or purchases, on this month by default. Four headline figures compared with the previous period: invoices and their amount, the share that reached the platform, the invoices to handle, those open for more than 7 days. A bar of the five stages (to correct, decision needed, processing, at the platform, completed) with their counts and change; the period day by day, week by week or month by month by stage; the open invoices by waiting time; every status with its share and change; the most frequent reasons; the split per transaction type and per activity code; and the detail by activity code, status and reason with one column per transaction type, in number of invoices or amount excl. VAT, each line compared with the previous period, with its own Excel export. Each stage, status or bar opens the invoices concerned. Excel export (one sheet per block, with the data) and PDF in the audit report's layout. Visible with the Dashboard access.
- **Status statistics move to the Statistics dashboard.** The Status statistics tab leaves Reports: its table by activity code, status and reason, per transaction type, is now on the Statistics dashboard, with the comparison to the previous period and Excel and PDF exports. Reports opens on Integrity.
- **Default periods.** Every page with a period now opens on this month, unless the user has picked another one there. Settings › Views & UI › Default periods sets the period for every view and, if needed, a different one per view (Billing overview, Operations, Statistics, Invoices, E-Documents, Diagnostics, Integration errors, Processing log, Reports). The Explorer's analyses and dashboards keep their own period.
- **List views settings grouped.** Settings › List views groups the lists by where they appear — e-invoicing, diagnostics, jobs, documentation and administration — sorted by name, and a list without an override is marked default. Opening it no longer highlights NomaUBL database in the settings menu.
- **Implementation and technical reports brought up to date.** The implementation report lists every page as it is today — Billing overview, Operations, IT dashboard, Statistics, Explorer, Schematrons — and gains a section on dashboards, lists and exports: sales or purchases, the comparison period, the five stages, Exclude reviewed errors, exports with labels, list views and the instance's default periods. The technical report describes the dashboard and analysis layer and the shared interface (lists, period picker, status stages).
- **Reports redesigned.** The Reports page opens on four cards — Integrity, Audit, Implementation, Technical — each saying what it is for. The audit, implementation and technical reports share one layout: settings on the left (the audit period with the shared period picker, last month by default, date basis inside it; direction, language and companies as switches), the contents on the right as tiles with a line on what each section holds, All / None, and a bar with PDF, Markdown, the progress and the result. Integrity lists its checks with their description, mode and connector, runs over a period and shows the outcome as a banner — no anomaly or the count, with source and target counts and duration — above the grid; the SQL folds away.
- **Diagnostics: views as cards.** The four views of Diagnostics — Integration errors, Processing log, Failures, Server log — are picked from a row of compact cards under the header, each saying what it shows, instead of the switch at the top right; only the views the role grants are shown.
- **Explorer: Analyses and Dashboards as tabs.** The switch at the top right gives way to two tabs on the first row of the Explorer, Analyses and Dashboards, each with the number saved; the picker of saved analyses or dashboards and Save sit on the same row, at the right.
- **VAT declaration redesigned.** Three headline figures open the page — VAT collected, VAT deductible and VAT due (or VAT credit), each with its base, its number of invoices and the change from the previous month or quarter. One filter bar as on the dashboards: Month / Quarter, year, month or quarter, company, the two exclusions as switches with their explanation on hover, Excel and PDF. The table reads by direction, then by country group, then by rate: Sales and Purchases carry their totals on their line, France, intra-EU and outside the EU appear once with their subtotal, each rate below them; amounts are in the normal colour and open the invoices on hover. The net VAT is no longer shown in red. The period labels are translated. In the CA3 PDF, amounts are written 125 315,78, rates 5,5 % and the period 01/09/2026 – 30/09/2026.
- **Synthèse and Statistics: permissions of their own.** The two business dashboards no longer follow the Operations dashboard permission: each has its own page in the roles (Synthèse, Statistics), also checked by the server and the AI assistant's tools. On upgrade, every role that had the Operations dashboard receives both, once, so nobody loses a page; removing them from a role afterwards is kept. A role without the Synthèse opens on the first page it grants.
- **Role row filters on document columns.** A role restricted on a column of the archived document — activity code, business unit, sub-type, source file, job, program, routing… — or on the direction saw empty dashboards, status counts and Synthèse, and could not open its own invoices from the list. These filters now apply everywhere as they do in the invoice list.
- **Role row filters across lists.** A row filter now applies to every list that has the field, under the name that list gives it (customer, activity code, job, UBL number, status…), and is ignored on a list that has no such field: a role restricted to FATAL severity keeps its invoices, documents and dashboards instead of seeing nothing. An E-Documents window opens under the same rules as its list.
- **Roles: row filters by table, dashboard cards removed.** The row-filter picker lists each field once, by scope: the keys doc, dct and kco, which secure every table that has them; the fields of the archived document (F564230), which secure every table linked to it; then the fields of each other table (invoice, validation findings, processing log, e-reporting), which secure that table. The per-card permissions of the Operations dashboard are gone: a role sees the dashboard or not; card grants already stored are ignored and dropped when the role is next saved. The "Contract" column of the integration errors is the customer's alpha key, as on the invoice list.
- **New invoice on E-Invoicing.** Creating an invoice moves to a New invoice button on the E-Invoicing list (with the invoice.create permission). The Quick actions block of the Operations dashboard is removed.
- **VAT declaration: no drill-down.** The amounts no longer open the invoice list, which could not reproduce the rate and the exclusions; each rate still unfolds into its transaction types and invoices. Amounts follow the interface language.
- **IT dashboard translated.** The title, the description and every card of the IT dashboard are translated.
- **Roles editor translated; wording aligned.** The roles editor — tabs, features, actions with their help, data scope, messages — is translated. The Explorer's switch reads "Exclude handled errors" in French like everywhere else, the English menu says IT dashboard, the VAT declaration's description no longer mentions opening the invoices, and the daily digest hides "Send even when the period has no errors" for the Synthèse and the Statistics, which are always sent.
- **Refresh on the business dashboards.** The Billing overview and the Statistics get a refresh button next to their filters, as on Operations.
- **Stylesheet errors explained.** When a UBL or post-transform stylesheet does not compile, the error recorded on the invoice now gives Saxon's reasons — file, line and message — instead of only "Errors were reported during stylesheet compilation".
- **Notifications fired again.** Since the Explorer's "Reviewed error" field, every status change logged "NOTIFY : maybeFire" and no notification rule fired; rules are evaluated again.
- **Upgrade: customised UBL defaults kept compiling.** When an instance's ubl-defaults.xsl holds its own version of a framework template (the seller party, for example), the upgrade now adds the parameters the new framework passes to it — with their shipped defaults, the template's body untouched — as it already did for the per-document stylesheets; the upgrade report still lists the template, whose customised body ignores the new values until it is updated from ubl-defaults.xsl.upstream. Until now such an instance stopped producing UBL after the upgrade ("Parameter … is not declared in the called template").
- **Daily digest: the business dashboards.** A digest can send the Synthèse or the Statistics, as PDF (the page's figures, charts and tables) or Excel, over last month, the month to date or the digest window, for sales or purchases. It can be built as a role sees it — its companies and row filters — so each recipient group receives only its scope. Any digest can be sent on one day of the month only (for example on the 1st, last month's overview); Send now ignores it.
- **Invoice types: enable or disable.** In Settings › Invoice types, each code has an Active box. An unticked code stays in the list — its labels still show on existing invoices and its invoice / credit note kind still applies — but it is no longer offered in the pickers (UBL defaults, invoice form, list and Explorer filters). A new installation offers the 16 codes of French e-invoicing (380, 381, 384, 386, 389, 393, 396, 261, 262, 471, 472, 473, 500 to 503); an upgrade leaves the existing list as it is.
- **Exclude reviewed errors: invoices without a review mark kept.** An invoice in error whose review mark was empty (an invoice written without it) disappeared from the error counts and lists as if reviewed; only an invoice marked reviewed is left out now.
- **API: form creation route removed.** POST /api/invoices answered success without creating anything; it is removed. Invoices are created with POST /api/invoices/create-ubl (a UBL document) or POST /api/process (a source file through a document's mapping).
- **Desktop app.** NomaUBL can be installed as a desktop application on Windows and macOS from Chrome or Edge (Install button in the address bar) or Safari (File › Add to Dock): its own window and icon, no browser bars, always the server's version. Each environment installs as its own app, named after it ("NomaUBL · TEST"). Requires the server to be reached over HTTPS. The application icon shows the full NomaUBL logo.
- **List views: Reset to defaults in one click.** The button now shows the shipped columns at once; saving keeps them. It used to show the customised columns again until a second click.
- **Invoices: mark errors as reviewed.** Customer service can mark invoices in error as reviewed: from the invoice list (select them, then Mark reviewed) or from the invoice window, where a "Reviewed" chip at the right of the tabs sets or clears it; each time after a confirmation. A reviewed invoice keeps its status and is left out of the error counts while "Exclude reviewed errors" is on. New permission "Mark reviewed", given on upgrade to the roles that can edit invoices or push a status in the database.
- **Invoices: Send to PA column.** The default invoice list shows whether each invoice is meant for the platform (for the platform, not for the platform, held for review before sending), with its labels and a filter on the list, instead of the status note. A list view already customised keeps its columns.
- **Navigation: auto collapse.** Settings › Navigation & lists can fold the navigation to its icons: the pages get the width, and hovering the icons opens the menu over the page; picking a page folds it back.
- **Promotion: a document's files on their own.** Each file a document uses (transform, XSL, RTF, UBL stylesheet, customer Schematron, PDF layout) is listed among the files, with the documents using it, and can be promoted alone — a stylesheet shared by several documents no longer requires promoting a document.
- **Processing log: processing and scheduled jobs apart.** A switch Processing / Scheduled jobs / All sits next to Grouped / Flat; the log opens on Processing, so the runs of the status and import polls (every few minutes) no longer bury the file processing. A job run opened from Failures lands on Scheduled jobs. Their retention is already separate: Settings › Job defaults › Retention, "Job runs (days)".
- **Start page.** Settings › Navigation & lists chooses the page shown after sign-in (Billing overview unless set): a dashboard, Invoices, E-Documents, E-reporting, VAT declaration, Diagnostics, Reports or the Explorer. A user whose role does not grant it opens the Billing overview, else the first page the role grants.
- **Dashboards: cached figures.** The Billing overview, Statistics and Operations dashboards keep the figures they loaded, so coming back to them or changing page no longer queries again; an open dashboard reloads on its own after the delay, and Refresh reloads at once. On the IT dashboard, only documents processed per day is kept, on the server for every user. Each shows when its figures were loaded; signing out or an expired session empties the cache. Delay in Settings › Navigation & lists (60 minutes unless set, 0 = always reload).
- **Reviewed errors left out by default.** The Operations dashboard and the invoice list open with "Exclude reviewed errors" on, like the Billing overview and Statistics; a link from a dashboard keeps its own choice.
- **Billing overview: transmission rate over the invoices to send.** The transmission rate, its issued / not issued split and the per-company share count only the invoices meant for the platform (sent, or held for review); invoices of document types not sent to the platform no longer lower it. The "Reached the platform" rate of the Statistics dashboard follows the same rule, and so does the daily digest.
- **Portal notifications without a recipient go to everyone.** With sign-in enabled, a rule on the portal channel with no user or role recorded nothing; it now writes one entry visible in every inbox, as without sign-in. The rule editor names this choice "Everyone".
- **Notifications from the status poll.** A scheduled status poll waits for the notifications it triggered before exiting (they were cut after two seconds), and a settings change on a running server lets the queued ones finish.
- **Lists: rows per page and rows loaded by default.** Settings › Navigation & lists sets, for every list, the rows per page (50 unless set) and the rows loaded per refresh (100 000 unless set, instead of 5 000); a list view of Settings › List views can still set its own. The E-reporting list is no longer limited to 200 declarations.
- **List filters: pick or type.** The filters on a coded column — advanced filters, column filters and the Explorer — still offer the list's values, and also accept codes typed in the search box (Enter, comma-separated for several), so a list that is incomplete or still empty (for example a custom list of document types or sub-types) still filters.
- **Mapping check: invoice type code.** A blank BT-3 mapping is no longer reported as missing: the code comes from the UBL defaults (invoice-type rules, then the default code), like the other fields filled by the defaults.
- **Diagnostics › Failures: fast with "Unresolved only".** Whether a failed file was processed successfully later is now worked out in one pass over the processing log instead of one pass per failure.
- **Statistics: fast on large archives.** The page no longer reads the whole document archive: the activity code is fetched for the invoices of the period only, so it loads quickly where the archive holds millions of documents.
- **PDF: wide tables.** Columns size to their content without crushing the text: a column never gets narrower than its header's longest word or its longest word, a number or a percentage never splits (a value with its share breaks only at the dot), and a table too wide for the page switches to a smaller font instead of breaking words.
- **PDF: euro sign in italic notes.** In the notes under a section title, the euro sign no longer runs into the following word.
- **AI assistant: new pages and two tools.** The assistant knows the Billing overview, Statistics, Explorer and the invoice stages, and reads the figures of the two business dashboards: billing_overview (revenue, VAT, credit notes, transmission rate, decisions, per company and per transaction type, compared with the previous period) and status_statistics (invoices by stage, statuses, reasons, waiting time, activity × status × reason with the previous period). Since it reads the implementation report, it also knows the default periods and the dashboard rules of the instance.
- **List exports carry the labels.** In every list, the CSV and Excel exports of a column backed by a value list (company, document type, activity code, reason…) now write the code with its label, as on screen, instead of the code alone.
- **Operations dashboard reorganised, IT dashboard reorganised.** The former Dashboard is now named Operations, opens on this month and is organised around what the team has to handle, with the same header as the other pages and the same Sales / Purchases switch as the Synthèse, which every widget follows. Under a one-line summary of the period, three work queues — in progress (followed automatically), to correct and send again (IT), a new invoice to issue (customer service) — each show their total and their breakdown by status, label first with the code as a small tag; every number opens the invoices concerned. Then one activity chart whose legend carries the period's counts (replacing the separate pipeline bar), grouped by week beyond two months and by month beyond a year; the invoices blocked the longest and the latest events side by side, in plain words; and a row with the most-failing rules, the platform delay and e-reporting. The per-company chart moves to the Synthèse. The IT dashboard is reorganised the same way: a health strip of six tiles (application, database, scheduler, disk, memory, configuration — green, orange or red, each opening its detail), the four action cards (send failures, held for review, to reprocess, to reprocess in full) in one row, their figures aligned, one card for the last 14 days with tabs — documents processed per day with those now in a technical error (a bar opens that day's invoices), errors, retries, time per document — what is running right now (processes, live events, scheduler, sessions), the recent errors, and the technical details (system, filesystem, JVM, configuration check, database tables, links) folded at the bottom; nothing is removed.
- **New period picker.** Every page's period is now one button showing the range itself ("1 – 30 Sep 2026"). It opens a panel with the presets as a list — today, yesterday, last 7 and 30 days, this month, last month, this quarter, this year, last 12 months, all — a two-month calendar to pick any range, and, where the page has one, the date it applies to (activity, document or archive date), which used to sit in separate buttons on the dashboard, invoices, e-documents and status statistics. Next to it, "Exclude reviewed errors" is the same on every page — a switch framed like the period button, lit when on — on the dashboard, invoices, status statistics and the Explorer. "Yesterday" still covers yesterday and today, so a night batch running across midnight shows whole, and "Last year" is named "Last 12 months", which is what it covers.
- **Lighter web interface.** Each page is now loaded when it is first opened instead of with the application, and the large libraries and the translations are separate files the browser keeps between releases: the first load is lighter and the build reports no warning.
- **Schematrons page.** A new Schematrons page, under Documentation after Business Rules, shows the rules of one Schematron at a time: those shipped with NomaUBL (EN 16931, CIUS-FR flux 2, extended CTC, Chorus Pro, NomaUBL, e-reporting flux 10) with their version, and the customer packs named by the document templates, with the templates using them. Each rule is a row — code, severity, description, context — that can be searched, filtered and exported, and opens on its test and message. Visible with the Business Rules access.
- **Integration errors: activity code.** The integration errors list shows and filters the activity code, with its labels.
- **Promotion: promote from the selection.** Promote to an instance moves under Export, next to the package download: pick the target and press Promote…; the selection is checked on the target and a window shows what would change there (new, changed, identical, each with its field diff), with the policy and the comment; Promote writes and the same window shows the result. The separate Promote tab is gone.
- **Shared checkboxes everywhere.** Notification rules, actions, users, enrichment, the PDF designer, file versions, status retrieval, integration errors, the buyer fix and the row selection of every table use the application's checkbox instead of the browser's.

### Fixes
- **Grouped tables: checkbox stays first.** When a table is grouped, the selection checkbox stays in the first column instead of moving after the grouped column, and a group's label and count are no longer cut by the column width.
- **Explorer: New clears the page.** Choosing New analysis or New dashboard while one is open now starts from an empty one instead of keeping the previous content.
- **Transaction types in English.** The document-types list carries only French labels; English screens, PDFs and spreadsheets showed its send flag (1, 0) instead. The French label now serves both languages.
- **E-reporting: consolidated credit notes.** A 262 credit note (consolidated credit note) now counts negatively in the B2C totals, like the other credit notes.
- **Line amount warning (BR-NOMAUBL-02) reworded.** The warning now opens with the rule itself — the line net amount must equal the unit price divided by the base quantity, times the quantity, less line allowances plus line charges — then gives the line, the declared and the computed amounts; its description in the integration errors and the Schematrons page is that rule instead of a raw piece of the Schematron.
- **Explorer charts: legend for a single series.** A chart split by a field (Series) now shows its legend even when the period holds only one value of that field, so a single bar still says what it counts.
- **Clicking outside a dropdown only closes it.** Closing the period picker or a dropdown by clicking elsewhere no longer also triggers what was clicked, such as opening the invoice of a table row.
- **Chart tooltips on one line.** A chart's tooltip keeps each label and value on one line and opens on the side of the pointer with room, instead of wrapping against the chart's edge.
- **Explorer pivot: aligned values with shares.** When a pivot shows each value with its share, the values now line up down the column whatever the width of the percentage ("6.2 %" or "100.0 %").
- **Custom lists: wider code column.** The code column of a custom list is wide enough for longer codes.
- **Dropdowns show "All".** A dropdown left on its "all" choice (All sources, All templates, All companies…) now shows it instead of an empty field.

---

## 2026.10.24.1 — 2026-10-24 \{#v2026-10-24-1\}

### Improvements

- **Diagnostics: one page for errors and logs.** Integration Errors, Processing Log and Server Log leave the menu and become views of a single Diagnostics page, next to a new Failures view. The switcher reads Integration errors, Processing log, Failures, Server log; each view appears only when the role grants its former page, and the dashboard links that opened the old pages land on the right view with the same filters. Integration errors opens by rule by default, and every dated view starts on yesterday. The by-rule grid no longer flickers on scroll or hover with many rules: the cards dropped their background blur and off-screen cards are skipped by the browser; the cards also stay in place while a new period loads, and the first load no longer races the period filter.
- **Failures: every failure in one list.** The Failures view lists, with one shape, the validation findings, the PA rejections, the send and import failures, the processing failures per file and the failed job runs: when, kind, source (invoice number, file or job), template, company, current status, level, rule, message. Unresolved only by default, which hides failures the invoice, file or job has moved past (status left the error statuses, a later successful run). Filters on period, kinds with their counts, template and company; the message search runs on the server across every page. A row opens the invoice window, the processing log narrowed to the file, or the scheduled jobs. Export as on every grid.
- **Every job run is recorded.** Each run of a scheduled job, fired by the schedule or by Run now, writes a start row and an end or error row in the runtime processing log, with its duration and a one-line outcome; the same for the command-line job switches. The Scheduled jobs page shows the last runs of a job behind a History action, and keeps its last-run column across restarts. The run id appears in the server log lines of that run, so the two can be joined.
- **Retention purge.** A daily job can bound the stores that nothing bounded: processing rows, step timings and job runs of the runtime log, validation errors of invoices in a terminal status, notifications. Days per store are set in Settings → Job defaults → Retention or in the job's editor; the job is off by default except the notifications, which keep their 90 days, so an upgrade deletes nothing by itself. A "Count only" button in the job editor and `nomaubl.sh purge --dry-run` report what each store would lose before anything is deleted.
- **Developer reference: configuration, flows, impact.** The Data dictionary page becomes Developer, with four views. Tables is the dictionary. Configuration lists every configuration key with where it is edited (template, tab, group, label, hint), the flows that read it and its call sites, generated by a build-time join of the settings editors' fields with every property read in the Java code, helpers and constants included; two toggles isolate the keys read but not editable and the keys editable but never read, and a row opens the editor fields and the code. Flows gives one short page per flow — process a file, import poll, status poll, e-reporting, watched folders, reprocess — with trigger, command-line switch, log module, tables, statuses, settings and steps, bundled from the docs folder. Impact takes a column, a configuration key or a status and shows the flows, screens, API endpoints and command-line switches it reaches, the editor that exposes it, then the code; endpoints come from a scan of the server routes down to their handler class, status codes and labels from the catalogue of the instance. The build also renders the three parts as one Markdown file for the docs site, next to the API reference.
- **Developer: API view and guided impact picker.** A fifth view shows the API of the instance the way the other views are read: tag groups and tags with their counts on the left, one row per operation in the shared data table (method, path, summary, tag, access), and a window with the description, the parameters and request and response samples built from the schemas with their references resolved, as Redoc shows them. A Getting started button opens the introduction; the public Redoc page stays reachable from the view and for readers outside the application. The Impact picker is now in steps — the kind (column, configuration key, status), then the table or template, then the item in a wide list that reads the label first — instead of one mixed list.
- **Promotion: move items, not files.** A new Promotion page under Management, next to File Versions, promotes configuration items between instances with the ZIP as transport only. Export: tick document templates, PDF templates and reference or custom lists in a tree by kind; a template carries the files it references (pre-processing and indexation XSL, RTF, UBL XSLT and its PDF companion, custom Schematron) and the PDF template it names, shown under it and added automatically. The package holds a manifest (items, checksums, source instance and release, author, date), one fragment per item and the files with paths relative to the environment root, so the path placeholders stay valid on the target. Passwords, secrets, tokens, API keys, the license, the environment name and colour and the watermarks never travel. Import: a preview first, one row per item and per file — new, changed, identical, skipped — with the field diff of a changed template, target against package; then apply with a policy, replace or keep the target for changed ones, and a comment. Each template is upserted by name into its own configuration file, the other templates of that file untouched; each file is written after a version snapshot; instance keys already present keep their values; the import is one entry of the versioning log with its author. The package mode of File Versions stays for raw files. Other kinds (notification rules, digests, retries, checks, integrity checks, connectors, settings) come next.
- **Developer: Configuration view reorganised.** The templates are listed on the left with their key counts and gaps, grouped like the Settings navigation; the grid shows the keys of the selected template with their label, where they are edited, who reads them and their state. The build-time scan only keeps real configuration keys, so stray words from the code no longer appear.
- **Promotion: every kind.** The Promotion page now covers notification rules, daily digests, auto-retries, lifecycle checks, connectors (API, SQL, database, FTP), the settings templates (e-invoicing, e-reporting, e-directory, watched folders, integrity checks, reports, JDE print queue) and the shared UBL defaults file, next to the document templates, PDF templates and lists. Instance keys never travel and, when already present on the target, keep their values: passwords, secrets, tokens, API keys, the license, URLs, hosts, users, the database schema, the environment name and colour, the watermarks. Promoting the e-invoicing settings from test to production thus carries the behaviour, the document types and the actions, not the platform account. Global and single sign-on never travel.
- **Roles: grants that read like the menu.** The page grants of a role are shown as cards, one per sidebar group, in the menu's order and names, with a count and an all / none link; each page is a toggle chip, its id and description in the tooltip. Diagnostics appears once with its four view grants under it, each still granted on its own, so existing roles keep working. Dashboard cards and action groups use the same cards. The server's admin page list, which seeds the admin role on a fresh install, gains VAT declaration, Reports and Upgrade history, and the sidebar shows Diagnostics to a role that holds any of its view grants.
- **Implementation report.** Reports gains an Implementation report tab that generates the technical and functional documentation of the instance from its configuration files and database, in French or English, as Markdown or PDF; a copy is kept under the environment's reports folder, and the command line has the same with `report <env>`. Sections: context, architecture (the flows enabled, polls, batches, connectors), a functional guide (what every page is for, the invoice lifecycle, the protection of deposited invoices, edit / fix / resend rules with their permissions, reprocess, status poll with the integrity and ordering checks, review and notifications, a light reference of the platform statuses and of the internal stages), the documents with their files, index fields, pre-transform and UBL sheet references and the PDF templates, the UBL transform (shared defaults, issuing companies, mapping tables and rules, validation packs with their rule counts, coverage per document, one subsection per pre-transform and per UBL sheet with the source field to BT mapping and the overrides), platform settings and document types, operations (scheduled jobs, watched folders, notification rules and invoice actions in detail, integrity checks, connectors), security (roles and users), reference data (status catalogue and every list), and optional appendices (configuration keys, API reference). Secrets and instance keys are masked; technical keys are an option. The PDF has a cover, a clickable table of contents and outline, running header and footer, placeholder chips in paths, and section links.
- **Wording.** Document templates are now called documents throughout, and the French interface and notes say « modèle » rather than « gabarit ».
- **Audit report.** Reports gains an Audit report tab: the electronic invoicing of a period, from the NomaUBL tables only, as Markdown or PDF with the same cover, contents and layout as the implementation report; the command line has `audit <env>`. Period (previous month by default), date basis (issue date or last update), companies, direction and sections are chosen on the tab; the signed-in user's company visibility applies. Sections: scope; executive summary with the previous period of the same length and the variation (processed, deposited, approved, refused, rejected, in error, pending, excluded, received, deposited amounts, first-pass validation rate, terminal share, delays from creation to deposit and from deposit to the first buyer status) followed by the findings in words; volumes per month, company, document, transaction type and VAT category; the situation at generation time by status and family with the stale pending and unreviewed errors; the errors and their handling (findings per rule and source, rejections and refusals per reason, send and import failures, resolved / reviewed / open by age, resends and reprocesses). No invoice lists, so the report stays short whatever the volume. The report runs as a background job with a progress bar naming the current step; each step's duration is written to the server log.
- **Implementation report wording.** The French text says « règles spécifiques » for the NomaUBL rule pack.
- **Audit report: lifecycle and consistency checks.** Two sections join the audit report. Lifecycle and delays: the invoices reaching each milestone per month (created, validated, failed, sent, deposited, received, approved, refused, rejected, paid) and the delays from creation to first send, first send to deposit, creation to deposit and deposit to first buyer status, as median and 90th percentile. Consistency checks: invoices in a platform status without a platform identifier, sent invoices without an archived UBL, stale pending, duplicate invoice numbers within a company, VAT total against the stored breakdown, net total against the stored lines, refusals and rejections without follow-up; an option adds the configured SQL integrity checks against JDE with their discrepancy counts. The executive summary and the status section count the invoices deposited but not transmitted (200 with reason NON_TRANSMISE) and explain that the recipient is not registered with any platform. The status table is sorted by code.
- **Audit report: operations, activity, evolution and charts.** An Operations section lists the scheduled job runs with errors and durations, the files processed per mode and document, the portal notifications per rule and the e-reporting envelopes per status. Volumes open with the evolution inside the period, per day, week or month according to its length, with the invoices deposited and in error per bucket; a table per activity gives invoices, deposits, errors and amounts per line of business; the company, document and transaction-type tables carry the previous period and the variation. The PDF draws charts: invoices per period bucket, per activity, the status family donut, the milestones per bucket and the most frequent rules. A whole calendar month, quarter or year compares to the preceding months instead of the same number of days; the tab offers a calendar-month picker next to custom dates. Rejections, refusals and error events are sorted by code; e-reporting envelopes covering a period that ends in the audit period are included.
- **Audit report: consistent, readable and complete.** The executive summary gains a breakdown of the processed invoices where every level adds up: not to send to the platform (transaction types configured not to be sent, such as B2C or international), to send, deposited, in progress, approved, rejected, not deposited and why. Deposit rates are taken over the invoices to send, in the summary, per day and per activity. Send attempts, resends (automatic retries included) and the send failure rate measure the platform's availability. Buyer-identifier fixes are reported as actions. The follow-up check covers every status awaiting an action, in two families: to fix and resend (rejected, validation failed, import failed) and answer to the buyer expected (disputed, suspended, refused). The backlog section lists the unreviewed invoices older than 30 days per status and shows net amounts; the Min invoice date setting bounds its all-periods figures. New checks: VAT lines with an amount but no rate; failed e-reporting envelopes are flagged. Per-activity tables are split in two, chart legends wrap, the per-mode table and the command-line hints are gone.
- **AI assistant: the instance, the period, offline documentation.** Two new tools: the implementation report of the instance, read by section or searched, so the assistant answers from the actual configuration (documents sent to the platform, rule packs, notification rules, roles and users, which action a status allows); and the period figures, the audit report's summary and backlog in seconds, for a monthly summary, rates, amounts or what awaits an action, within the user's company visibility. The playbooks follow the two action families (fix and resend; answer to the buyer, credit note mandatory only for a refusal) and a backlog playbook is added. The documentation index is per language: the French pages ground French answers (new URL setting, empty = English pages). The NomaUBL section of the documentation is bundled in the jar and used when the site is unreachable, with a note in the answer; the URL also accepts a local file. The starter questions become a domain picker (period, backlog, invoices, statuses and errors, configuration, documentation, technical, this invoice) with four questions each, the page choosing the starting domain; the domains stay available after an answer next to its follow-ups.
- **Technical report.** Reports gains a Technical report tab, with the API route and the command line, that generates the developer documentation of the release as Markdown or PDF from the scans bundled at build: scope, architecture, data model (every table with its columns, configuration keys, flows and call sites, and the name resolved in this instance when it differs), the flow documents each completed with the tables, statuses and keys their code touches, the configuration reference (every key with its settings field, where it is edited, flows, call sites and state, with a gaps summary), the status model (invoice and e-reporting tags with codes, labels, groups and setting flows), the impact matrix per flow with the most referenced columns and keys, the API reference with access per operation, the command line from the built-in help, the build steps with the generated artefacts and the jar layout, and an appendix of code references. Two options: detail every API operation, include the code snippets. Identical on every instance of a release.
- **Placeholder picker everywhere a token is resolved.** The insert-placeholder button now sits beside every field the server substitutes: the path constants on the Global directories and server log file, the document's UBL XSLT and custom Schematron, the E-invoicing XSLT directory, the watch-folder directory and manifest, and the image source of a PDF template block; the processing directories and the document XSLT also offer the run-time tokens of the document name and the input file name. API connector endpoints offer, per endpoint, the built-in credentials and token, the endpoint's own declared parameters and the values the callers pass; the authentication body and headers offer the authentication names; connector sources offer the single-brace tokens; SQL connector queries offer their declared parameters as :name tokens. The panel opens to whichever side has room and is no longer clipped by its row.
- **VAT declaration: refused, rejected and unsent invoices.** The declaration counted every invoice issued in the period whatever its status. Invoices refused by the buyer (210) or rejected by the platform (213) call for an internal credit note: a checkbox, on by default, leaves them all out; unchecked, only those customer service marked reviewed are left out. A second checkbox, off by default, also leaves out the invoices flagged to be sent that never reached the platform (validation, send or import failure, not yet sent). Both apply to the matrix, the drill-down, the Excel export and the PDF, whose footer states the rules applied; the API takes excludeMode and excludeUnsent.
- **Directory check: warn or block.** The E-directory settings gain a "Recipient not found" mode. Warn and send, the default, keeps today's behaviour: the miss is recorded as a warning and the invoice is sent. Block: on an invoice meant for the platform, a definitive answer from the directory (not registered, found but not reachable) or a missing EndpointID is a fatal finding; the invoice stops at validation failed and is not sent. A connector or network error only warns in both modes, and invoices configured not to be sent are never blocked. The UBL-file pipeline now records the lookup result like the JDE pipeline.
- **Demo instance: a sample corpus in one command.** A Global setting marks an instance as a demo instance; on such an instance only, the `-demo` command line fills the database with fictitious invoices: five issuing companies and thirty buyers with valid identifiers, invoices and credit notes of every type, every VAT category, document and line allowances and charges, prepayments, payees, tax representatives, deliveries, every payment means, attachments and references, spread over the last six months. Every invoice passes the French rule packs, a few are deliberately invalid, and all go through the real processing pipeline; the invoices meant for the platform are then driven through realistic paths, sent, pending, deposited, refused, rejected, disputed, suspended, approved, paid, with send and import failures, dated over the period. The same seed gives the same corpus; a reset switch removes everything the command created. The corpus also comes as JDE-like XML spools and as text PDFs, through two more demo documents that use the real XML pipeline: the spool mapping, generated from the framework template, shows nested paths, a constant, a summed VAT total, a field reached anywhere in the block and a line break in the payment terms; the PDF document shows the PDF-to-XML conversion with two address blocks, labelled rows, one table and regex fields for the document key. One run produces the three sources (60 % UBL files, 30 % spool invoices, 10 % PDF invoices); `--sources` narrows it. The demo requires the global Update DB switch at Y and writes its processing-log rows like the Process page. It also covers the platform side: supplier invoices received as UBL through a fourth demo document and driven through the buyer path (made available, under processing, approved and paid, disputed, refused); e-reporting envelopes generated by the real handler for every completed month, blank issuer and sender filled from the first demo company, then driven to deposited, import failed or rejected; a portal-only notification rule for refusals, rejections and failures, with the dispatcher started only when no rule of the instance sends e-mail. When the Demo instance flag is Y, Settings › Global shows a Demo corpus block that fills or resets the corpus as a background job with the usual progress window. The reset removes everything the demo created.
- **Promotion: promote to another instance, and a history.** Target instances are defined once in Settings › Promotion targets (name, URL, account; the password is stored encoded and used on the server for the call only, never in a package). On the Promotion page, a Promote view sends the Export selection to the chosen target: a dry run first shows the target's own preview, new, changed, identical, skipped with the field diffs, then Promote applies it with the usual policy and comment. The ZIP export stays for sites that cannot reach each other. A History view lists every package exported, import applied and promotion applied on the instance, with who, when, the counterpart, the policy, the comment and the full plan; a source keeps its promotions, a target its imports.
- **Mapping tab: rule sets.** The Variable Mapping tab of the XSL editor now reads a rule set: EN 16931 basic, EN 16931, or France extended, preselected on the one the template produces today and switchable to preview another. Every tag shows whether the set requires it, requires it under a condition (with the note and the rule ids), leaves it optional, does not know it, or gets it from the UBL defaults. Filters narrow to the required and conditional tags or to the required ones still missing; tags outside the set are hidden unless asked for, so the French extension tags appear only under the extended set. A completeness line per group counts the required fields with a source, a constant or a default. "Check mapping" lists the required fields without a source, then transforms the loaded sample with the mapping as edited and validates it; the report groups the findings by field and the tags concerned are highlighted. The rule sets are generated from the UBL reference data at build and can be overridden per environment. A document template can now name its rule set on its UBL tab: the validator then runs the packs the set lists, in every pipeline and in the invoice window's validation; blank keeps today's choice from the customization id, and the two default sets list exactly today's chain. The invoice window names the set an invoice was produced under, and the UBL reference and Business rules pages take the same set filter, with the status of each field.
- **Mapping: more tag syntaxes.** Tag values in a document mapping accept three more forms: `sum(a, b, …)` adds the amounts found at several paths, `//Field` finds a field anywhere in the spool, and `"\n"` in a concatenation inserts a line break. Existing mappings produce the same output as before. The mapping panel lists the path syntaxes above the root fields.
- **UBL defaults: VAT rate by source code.** The VAT tab gains a grid mapping the line's VAT category source (a tax zone, a tax type or a composite code built in the mapping) to a rate, with a switch: keep the source rate and let the grid fill blank rates, the default, or let a matching entry win over the printed rate. The same rate applies to the VAT breakdown rows, and a document can override the grid like the rest of the VAT family. On the category and rate grids a source ending in `*` covers every code starting with it; exact codes are tried first. An exemption reason is never emitted on the taxed and zero-rated categories, whatever the source says. Nothing changes in the produced invoices until the grid is filled; the upgrade adds the grid to each existing defaults file.
- **Post-transform: the validated UBL in another syntax.** A document's UBL tab gains a Post-transform stylesheet and an output suffix. After a validation with no blocking finding, the UBL is run through the stylesheet and the result is written next to it; a failure is recorded as a warning and the UBL keeps its course. UBL remains the pivot everywhere. The invoice and document windows gain a download of the derived file, named after the post-transform's name set on the document, computed on demand from the archived UBL. The platform connector body can send the converted file instead of the UBL with two new placeholders, derived content and derived file path, on the initial send and on resend alike; the UBL keeps the routing. Shipped stylesheet: UBL to Cross Industry Invoice (CII D16B, EN 16931 core), checked on the demo corpus against the official EN 16931 CII rules; the demo UBL document is configured with it.
- **API connectors: platform endpoints folded.** The list of endpoints NomaUBL calls on a platform is collapsed by default in the connector editor, with the configured count on its header; expand it to add one.

### Fixes

- **E-reporting envelope: credit notes and EU buyers.** The detailed block of a credit note or a corrective invoice carried no reference to the preceding invoice, which the platform's rule G1.32 requires; the preceding invoices are now read from the archived UBL's billing references and written with their date. The buyer's legal identifier was omitted when the buyer's electronic address was a national VAT number under its national scheme (German, Dutch, Italian, Spanish…), which failed rule G6.28; those schemes are now folded to the VAT identifier the envelope expects.
- **Job progress window.** It drew its own backdrop, so the page showed through it; it now uses the shared modal shell, like the resend from the IT dashboard.
- **Audit report on a large instance.** The report ran the lifecycle ordering check over the whole lifecycle table and sorted every lifecycle row in the database; both froze the generation on a large instance. The ordering check is left to the daily lifecycle check, the rows are folded in memory, the previous period computes only its summary counts, the findings query no longer sorts every message, and the error analysis reuses the rows already read. The report runs as a background job with a progress bar naming the current step, and each step's duration is written to the server log. Two checks were wrong: the platform identifier test missed blank-padded values on Oracle, and the integrity discrepancies were counted as zero.
- **Developer → API crashed.** Three request examples added with the promotion endpoints were plain text inside the OpenAPI document, which made it invalid JSON for the API view and for Redoc. They are proper JSON objects now, and the view shows a message instead of failing when the document cannot be read.
- **"Contains" filters with an underscore.** The shared filter builder treated the underscore as an explicit wildcard, so a value such as a file name fragment was sent without surrounding wildcards and had to match the whole value. Only the percent sign is a wildcard now; this fixes the file filter of the processing log and every text filter on the other grids.
- **XSD card of the by-rule view.** The card without a rule id drilled into the events with an empty filter and showed everything. It now drills on "no rule id" plus its source; the source column of the integration errors view became a server filter.
- **Audit report figures.** The first-pass validation rate counted the platform send failures as validation findings and missed the invoices fixed since; it is now taken from the lifecycle. The deposited milestone, the delays and the summary used three definitions of a deposit; all use the first platform status. Buyer-identifier fix events were counted as import failures. The status family table did not add up to the total. The approved row included plain deposits. The failures table did not say it was capped.
- **Audit report on PostgreSQL.** The send-intent filter compared the flag column to a number; the column is a string on PostgreSQL, which rejected the query. It is now compared as text on both databases.

---

## 2026.10.23.1 — 2026-10-23 \{#v2026-10-23-1\}

### Improvements

- **Invert sign on a document template.** A new "Invert sign" setting in the Processing tab (UBL group) flips the sign of the amounts read from the source: line net amounts, document totals, prepaid and rounding amounts, total VAT and every VAT breakdown row. The unit price is always emitted as a positive value, allowance and charge amounts are read as absolute values, and the quantity takes the sign of its line amount. Three choices: No (default), Credit notes only (documents resolved as 381, 396, 261, 262, 502, 503) and All documents. A spool that prints a credit note with negative amounts thus yields the positive CreditNote the standard expects, with no change to the customer XSL. The value is passed to the transform at run time; a customer document XSL picks the behaviour up once the upgrade merge has refreshed its framework body.
- **Watched folders: own page, every template, new options.** The watched folders are now a page of the Synchronization group, with Save and Refresh in the header, and no longer appear in the Settings list. Each folder is a collapsible card with its fields in three groups: folder, scan and batch. New per-folder options: the scan window ("since last scan", the previous behaviour, or "all files", every matching file whatever its date, with no watermark) and the batch options of a scheduled Directory job (replace mode, send to PA, processing mode); replace mode takes a file already processed again. Every file-based template is supported: XML and PDF templates keep the single-JVM batch, a UBL template gets the per-file loop with failures moved to the errors folder. A folder that is the template's own input folder is a plain batch trigger, no copy, no date, no dedup, which is the watched-folder form of a scheduled Directory job. The run order is unchanged: all conversions first, then one batch per template. Folders feeding the same template must carry the same batch options; the first row wins and a mismatch is logged. Existing rows and scheduled jobs keep their behaviour, and the Directory and BIP scheduler sources remain available.
- **Environment badge and theme colour.** The global settings gain a "Theme colour" next to the environment name. The environment is shown as a badge right of the title and in the browser tab, and the colour replaces the accent blue of the whole interface: title, badge, primary buttons, links, focus rings. Both are served by a public endpoint, so the login page already carries them. Blank colour keeps the default blue.
- **Integrity checks: BIP placeholders, query templates, placeholder picker.** Three placeholders resolved from the fetch-invoices report list at each run, so a version added there is covered without editing the SQL: `{bipFilter:REPORTCOL,VERSIONCOL}` (the report/version predicate on the named columns), `{bipReports}` (quoted names for an IN list) and `{bipTemplate:REPORTCOL,VERSIONCOL}` (CASE giving each row's document template). A "Start from" selector pre-fills a check from four JDE comparisons: BIP jobs not integrated, customer ledger invoices absent from NomaUBL, sales-order invoices absent from NomaUBL, and an amount comparison between the customer ledger and NomaUBL headers (mismatch mode, HT, tax and TTC, tolerance 0.01). Both SQL fields carry the insert-placeholder button. The checks list opens collapsed and the hint is one line.
- **Scheduled batch failures named in the log.** After "Processed N/M document(s), K failed" the scheduler now lists each failed file with its first error message, so the cause is readable without opening the processing log. The single-JVM batch prints its failed file names at its end.
- **AI assistant rebuilt.** Answers are grounded on the documentation indexed from the site's `llms-full.txt`, downloaded and searched on the server (search, page reading, table of contents) instead of live page fetches by the model; the legacy sitemap mode stays selectable. The panel sends what you look at — current page and filter, open invoice — so "why is this invoice refused?" needs no reference typed, with a context chip you can dismiss and suggested questions per page. New read-only tools: one-call invoice dossier (header, lines, VAT, errors, lifecycle), dashboard counters, IT dashboard, server log tail, integrity checks (list or run), template settings with secrets masked and gated by the settings right, e-directory lookup, reason codes, and invoice search by number. Four built-in diagnostic playbooks the model loads on demand (refused invoice, missing invoice, e-reporting error, status not updated), extendable in the global settings. Default model Sonnet 5.5, selectable in settings and in the panel (Sonnet, Opus, Fable, Haiku), longer answers, more tool rounds, prompt caching on the fixed prompt. Each answer ends with clickable follow-ups; the conversation survives a reload; a New chat button; the panel stays usable while an invoice window is open. Strings in EN and FR.
- **File versions record who changed a file.** Each version and each action now carries the signed-in user when authentication is on, or "system" for an upgrade or a command-line run. The File Versions history shows a "By" column; versions recorded before this release show a dash. The versions database gains the column by itself on first use.
- **Assistant: a new invoice starts a new conversation.** Opening a different invoice drops the previous thread, which was about another document; closing the window keeps the current one.
- **Server log kept readable and bounded.** The status poll no longer prints one warning per event for a PA code missing from the statuses catalogue or for an invoice unknown to NomaUBL; the run ends with one line per code with its count and a sample invoice. Unmapped PA codes are listed by the IT dashboard configuration check with the number of events skipped, since the fix is a catalogue entry. A log policy, active in server mode only, caps the live log file (default 100 MB, 5 copies kept, copy-then-truncate so the launcher is untouched), collapses a WARN or ERROR line repeated within ten minutes into one summary line, and applies an optional minimum level per module. Four settings under Global → Processing: size cap, files kept, repeat window, levels. The Server log page is now the shared data table with its filters, sorting, paging and export, its view is listed in the List views editor, and the page uses the shared controls.
- **API reference reorganised.** A getting-started section opens the document: session and token, public routes, rights, the response envelope and HTTP codes, the invoice key, dates, paging, the background-run and polling pattern, the assistant's event stream, proxy behaviour. The menu is grouped by audience (Invoices & documents, Processing, Platforms, Operations, Administration, Developer) and the tags are described in user terms. Every operation now states its access, in the text and as `x-permission`: the action a role must grant, the settings feature, the template flags for a reprocess, "any signed-in user", or public. Descriptions render as paragraphs: the document's line breaks were never escaped, so Redoc folded every description into one block since the first release. Shared schemas describe the recurring shapes (error, invoice key, log entry, run start and progress). The build runs a documentation lint over the 158 operations (summary, usable description, response example, access marker; currently zero findings, report-only) and renders the same document to Markdown for the docs site.
- **Settings organised by intent.** The left list of the Settings page is no longer one entry per template file. It is grouped by what you want to do: Platform (directories and environment, processing, server log, PDF rendering, email, AI assistant, license, the two databases), Security (authentication, single sign-on, users, roles), E-invoicing (settings, document types, status catalogue, directory lookup), E-reporting, Jobs & inbound (JDE print queue, scheduled jobs, integrity checks), Views & UI (list views), API, SQL and FTP connectors, Reference data. Entries carry a human label and a one-line description, the technical template name stays visible in the editor header. Opening an entry such as "Server log" shows only that part of the global settings, without the row of tabs; the list views are edited on their own. The search box matches entry names and every field label, hint and key, and says under the entry which field matched. Rarely used groups (Ghostscript, the assistant's TLS proxy) are folded under Advanced. All areas start collapsed. Storage, template names, saving and file versioning are unchanged.
- **Scheduled jobs: one page for everything the server runs on a schedule.** A new page of the Synchronization group lists every background job in the shared data table: the PA import poll and status retrieval, the e-reporting cycle, the received-invoices fetch, the batch document jobs (BIP, directory, watched folders), the daily digests, the auto-retries, the lifecycle checks and the notifications purge. Each row shows its kind, trigger ("every 5 min", "daily 04:00"), state (On, Off, Paused, Running), last run, duration, result, next run. Disabled jobs are listed too, as Off, so they can be enabled from the page. Three actions per row: Run now (outside the schedule, ignoring the pause and the quiet window; a running job is not started twice), Pause / Resume for every job (the pause keeps the schedule and skips the fires until resumed or the server restarts; Run now ignores it), and the job name, which opens the editor. The editor is the same form as before for each kind, in a window: interval and quiet window for the polls, label, trigger and parameters for a batch job, the full digest, auto-retry and lifecycle check forms with Send test and Delete. New job creates a batch job, a digest, an auto-retry or a lifecycle check and opens it. Saving or deleting reloads the schedules at once, where a changed hour or interval used to wait for the next server restart; the pauses survive the reload. Filter by kind, auto-refresh, export. The IT dashboard scheduler card links to the page.
- **Navigation and settings follow.** The Daily Digest, Auto-Retry and Lifecycle checks pages are removed from Management, their forms now live in the Scheduled jobs editor; existing role grants for those pages are simply ignored. Watched folders returns to Management, next to File versions: it configures folders, its schedule is a batch job on the Scheduled jobs page. In Settings, the Scheduling tab becomes "Job defaults" and keeps only real settings: quiet window, bulk send throttle (parallel workers, delay per worker), BIP watermarks and lookback. The poll intervals, the notifications retention and the batch jobs list left Settings for the page. Three intervals that had no field (e-reporting cycle, received invoices, notifications retention) are now editable from their job. Storage, template names, the command line and the scheduler's behaviour are unchanged; the status endpoint gains the next run, a running flag, the pause flag and the batch source per job, and two operator endpoints (run now, reload) join the existing pause endpoint, which now accepts any job.
- **Data dictionary replaces the Cross-Reference page.** Same place in the Documentation menu, same page grant. The page is generated at build time from three sources that existed apart: the database DDL (table purpose and notes, primary key, indexes, column type, nullability, default, inline and COMMENT ON descriptions), the configurable names (table and column accessors with their configuration keys) and every Java call site of each accessor, classified as a write or a read and attributed to a flow (processing, import poll, status poll, received invoices, e-reporting, inbound, jobs, notifications, authentication, API, screens, database, CLI). The left list shows the sixteen tables by flow group with a search over names, columns, comments and BT codes. The table card gives the purpose, key, accessor, the current rename from the NomaUBL database settings, indexes, notes and the flows that write and read it; the invoice tables carry a clickable lifecycle strip from the archive to the processing log. The columns grid is the shared data table (listed in the List views editor): column, override, type, description, BT code, accessor, screens that show it, flows, write and read counts; a row opens the code references, writes first, by flow. Served by a new endpoint next to the cross-reference one, which remains. A side effect of the join: the Columns editor of the NomaUBL database settings still offered the e-reporting bar code column dropped in May 2026 and lacked the direction column that replaced it; fixed.

---

## 2026.10.22.1 — 2026-10-22 \{#v2026-10-22-1\}

### Improvements

- **Full reprocess of validation failures.** A new "Allow full reprocess" setting on the document template lets an invoice in *Validation failed* (9905) be reprocessed in full from its archived source once the data was corrected at the source: the enrichment is queried again, the UBL regenerated, validated and sent to the PA when the template and document type say so. The status history is kept and a reprocess marker opens a new cycle, so the statuses that follow are recorded as new. Available from the invoice window ("Reprocess" button on a 9905), from the invoice list selection, from a new "To reprocess in full" card on the IT dashboard, on the API (`kind: "full"`) and on the command line (`-reprocess --full`). The existing reprint of deposited-not-transmitted invoices is unchanged and keeps its own "Allow reprocess" setting. Both apply to XML and PDF sources.
- **Replay-safe pre-processing and enrichment.** A reprocess replays the archived source, which already went through the template's pre-processing XSL and enrichment. The enrichment now replaces the rows of a previous run instead of adding to them (single-row rules already overwrote their fields), and the pre-processing field of the document editor states the rule for customer transforms: every element the XSL adds must be guarded with `not(...)` so a second pass adds nothing. The IT dashboard shows the four counter cards on one row.
- **Bulk reprocess as a single batch.** "Reprocess all" and a selection of several invoices now stage the sources in a working folder and run one processing batch per template, in the background with its live log, instead of one JVM per invoice: the "Max threads" setting of the global settings bounds the parallelism and an invoice is never processed twice. A single invoice still runs on its own. The command line gains `--input-dir <folder>` on `-process` to run a batch on a folder other than the template's input.
- **Running processes on the IT dashboard.** A new card lists the processing JVMs alive on the host: those started by this server, with the last line each printed, and the detached ones left by a previous instance, a cron or a manual run. Each row shows the mode, the arguments, the elapsed time and a Stop button, which terminates that JVM and its own child processes only; it requires the integration-run grant. Nothing is stopped when the server restarts, so a batch can run through an upgrade; the launcher script is unchanged.
- **Server log page.** Under Management, after File versions: the end of the server log file, newest lines first, with the amount read (128 KB to 8 MB), severity checkboxes, a module list built from the lines seen, a text search and an auto-refresh. Stack traces stay attached to the line that threw them. The file is found on its own (the launcher's `nomaubl-<env>.log`, or the server's redirected output on Linux); a "Server log file" setting in the global settings covers another launcher.

### Fixes

- **Spurious "PDF creation" error on templates without an RTF.** Forcing the readable PDF ("Keep PDF" on a document type, or a reprint) on a template that has no RTF template, PDF-source templates among them, logged a PDF creation error. The forced render is now skipped when there is nothing to render with.

---

## 2026.10.21.1 — 2026-10-21 \{#v2026-10-21-1\}

### Improvements

- **E-reporting: per-company setups.** The e-reporting settings gain the same scope bar as e-invoicing: pick the default or a company setup, create a company setup (`e-reporting-{kco}`) seeded from the default, delete it. Each company can thus carry its own issuer, frequency and PA connection. The companies to run are detected from these setups; the "Companies" list on the default only names companies to run with the default settings.
- **E-reporting: generation runs in the background.** Generate returns at once and the dialog shows the run's log as it goes, then refreshes the list when done. A large period no longer ends in a proxy error while the run continues unseen on the server.
- **PDF: logo size.** Two new settings next to the logo path and offset, "Logo width" and "Logo height" in points: the logo is scaled to fit that box, ratio kept, enlarged when the image is smaller; one dimension alone lets the other follow the image. Left blank, the previous cap of 200 × 80 points applies without enlarging. The visual builder preview uses the same size as the produced PDF.
- **Ordering check runs in the background.** Check and Clean return at once, the page shows the run's log as it goes and then the findings. The status-drift scan reads the history once, in a single pass, and logs its progress every 50 000 rows, the result by "current → expected" pair, and a closing summary. A large base no longer ends in a proxy error.
- **Users: password change at first login is a choice, and SSO-only accounts.** Creating a user, or resetting a password, now shows a "Require a new password at the first local login" checkbox, ticked by default. With SSO enabled the password at creation is optional: left empty, the account signs in through the identity provider only, has no local password and is never asked to change one. A session opened through SSO is no longer sent to the change-password screen, which asked for an old password the user never had.
- **Watched folders: one batch at a time, scan in the background.** The processing batch of a template now takes a lock on its input folder for its duration, so a second batch cannot start on the same files: a manual or scheduled scan that finds the folder locked converts the new files but leaves the batch to the running one and says so in its log. The "Scan and process" button of the settings runs in the background with the live log, instead of a request that outlived the proxy timeout and invited a relaunch.

### Fixes

- **Invoice status realigned on a reprocess artefact.** Until 11 October a reprocess regenerated the document through the normal pipeline, leaving a "validation successful" event just before its reprocess marker. The header realignment then landed on that event, and Monday's Clean set 1 967 invoices to 9901 or 9902 instead of their deposited status. A generation event sitting directly under a reprocess marker is now ignored like the marker, as is a history row without a code, everywhere the status is realigned. The drift scan also no longer skips reprocessed invoices whose order is correct, which hid these from the list.
- **SSO: token exchange refused with invalid_client.** The client secret was passed through a Base64 decode on load although it is stored as typed. A secret made of letters and digits decodes without error into random bytes, which were sent to the identity provider; whether a secret survived depended on its length and characters. The decode is now kept only when it yields printable text, and with debug logging the token request prints a length and SHA-256 fingerprint of the secret actually sent, to compare with the provider's.
- **Batch processing: one failing file killed the whole batch.** A fatal error on a file, a missing input or a failed transformation, stopped the batch JVM with every other file in flight, which appeared as started-but-never-ended rows in the processing log and left their inputs to be processed again. The file is now marked failed and moved to the errors folder while the others finish. Two batches on the same folder, which this and a relaunch produced, were also the cause of "no such file" errors on inputs deleted by the other batch and of documents processed twice. Batch mode also no longer deletes the attachment PDFs of files still in flight after a successful file.
- **E-reporting: buyer identifier refused (G2.19).** The buyer block carried the buyer's electronic address (scheme 0225, the PPF routing address) instead of its legal identifier. A French address or a SIRET now yields the SIREN under scheme 0002 with the VAT number derived from it; 0002, 0223, 0227, 0228 and 0229 pass through. A buyer with no usable identifier (blank, "0", an email scheme) is left out of the report and the invoice is named in the log, so the customer record can be completed; the validation then reports the missing buyer on that invoice rather than a scheme error on the whole report.
- **E-reporting: "Compute period" ignored the settings and the previous reports.** The dialog always assumed a monthly frequency, and the lookup of the last report never matched, so the current month was proposed every time and then submitted as the period. The computation now follows the company's setup (monthly, decadal, weekly) and the last valid report of the company for the direction, exactly as the scheduled run does, and the dialog states which frequency it applied and which report it follows. A company must be entered to compute.

---

## 2026.10.20.1 — 2026-10-20 \{#v2026-10-20-1\}

### Improvements

- **PDF source: labelled segments inside a value.** A value printed as segments separated by " / " where some carry their own label, such as `VIREMENT / IBAN : FR76 … / BIC : CCBPFRPPBDX / Titulaire : ACME SA`, now keeps the unlabelled part in its element and yields one sibling element per labelled segment (`Paiement`, `Paiement_IBAN`, `Paiement_BIC`, `Paiement_Titulaire`), each mappable on its own. Grouping spaces inside the IBAN are removed as for other identifiers.
- **Peppol lookup on restricted networks.** Two new settings on the e-directory template. "Resolve platform via SMP" (default Y): set to N when the network does not allow HTTPS to the providers' SMP hosts; the lookup then stops at the DNS answer and the platform column shows the SMP host (`smp.pennylane.com`) instead of the provider name and seat read from its certificate, with no call to wait for. "Public DNS fallback" (default N): the lookup uses the server's resolver only; Y allows a retry through 8.8.8.8 / 1.1.1.1 when that resolver gives no answer. When the SMP cannot be read, the page now shows the host and the reason instead of a bare "unresolved", and the server log lists each unresolved participant with its reason.

### Fixes

- **Peppol lookup very slow when external resolvers are blocked.** An identifier not registered in Peppol was retried through the public resolvers on both DNS zones, which on a server without access to them cost over a minute per identifier. A "no such name" answer from the server's resolver is now final, and a failing public resolver is dropped for the rest of the lookup.
- **PPF directory lines not listed with an Esker connector.** The SIREN listing read the response array under a property name the connector editor does not write, so only a response whose array happened to be named `results` worked. The "Response field" of the endpoint is now honoured, `records` included.

---

## 2026.10.19.1 — 2026-10-19 \{#v2026-10-19-1\}

### Improvements

- **Integrity check: progress and logs on the page.** The run reports its progress as it goes: pages fetched from the platform, events compared every thousand with the running counts, and a final summary. From the Import Status page these lines now appear live under the Integrity check section while the run works, instead of being readable only in the server log. Events outside the requested window are dropped with a logged count (a connector bounding only the start date returns everything up to now), duplicates delivered twice are collapsed, and the invoice lookups are done once per invoice instead of once per event. The command line gains `--until <ISO>` and `--company <kco>` on `-status-integrity`.
- **Ordering check: invoice status drift.** The check now also reports an invoice whose status differs from the latest real state of its history, shown as "current → expected", and realigns it on apply. Until now a header carrying a stale value was fixed only when a row of the same invoice had to be removed or re-sequenced. The scheduled run and the command line pick the new finding up with no change.
- **E-Directory as an API.** `GET /api/e-directory/search?q=…` (or POST with `{q, peppol}`) returns in one call what the E-Directory page assembles: the INSEE companies matching a name, SIREN or SIRET with head office and establishments, the PPF directory lines of each company, and with `peppol=true` its Peppol participants. Documented in the API reference.
- **Peppol lookup without business card.** Publishing a business card in the Peppol Directory is optional, and some providers do not. The lookup now also probes the SML directly for the identifiers a French company can hold: the SIREN under schemes 0225 and 0002, every address registered in the PPF directory (bare, suffixed, SIRET, routed) under 0225, and the SIRETs of the establishments under 0009. A company registered on an SMP without a business card now lists all its addresses with the resolved platform, marked "no business card" in place of the registration date.

### Fixes

- **Peppol lookup failing intermittently.** OpenPeppol took over the Service Metadata Locator in 2026 and participant records moved to its DNS zone. The lookup still queried the former European Commission zone, so it only worked for participants not yet removed from it. It now queries the Peppol zone first, with the former zone as fallback, retries DNS and falls back to public resolvers when the system resolver answers nothing. A Peppol Directory outage no longer hides the DNS results.
- **E-Directory: Peppol not checked after a second search.** A company left open from a previous search came back open but its Peppol lookup never ran. It now runs for every open company whose lookup has not started.

- **Statuses of a resent invoice not recorded.** After a rejection and a resend, the statuses of the second cycle (deposited, received, transmitted…) were ignored by the status retrieval and by the integrity check, because the duplicate guard considered every code the invoice had ever carried as already recorded. The guard now works per submission cycle: a code counts as recorded only since the last send, pending or reprocess event, while the exact same platform event (same code and timestamp) is still recognised across cycles.
- **Integrity check limited to 500 missing events.** The result listed at most 500 rows, so the Apply button could only backfill the first 500 and the check had to be rerun. Missing and applied rows are no longer limited; only the informational not-found and unmapped rows stop being listed past two thousand, with a log line saying so. The scheduled run was not affected.
- **Invoice status overwritten by the reprocess or mail-sent marker.** When the history of an invoice ended with the reprocess marker (9912) or the mail-sent marker (9908), the ordering check, the integrity backfill, the status retrieval and the deletion of a history event copied that marker into the invoice status. All header realignments now take the latest real state of the history, looking past both markers in whatever order they appear, so a deposited 200 NON_TRANSMISE stays as such. The mail-sent marker is also treated as an application event: the status retrieval no longer drops it and the ordering check no longer reports it as misordered.

---

## 2026.10.18.1 — 2026-10-18 \{#v2026-10-18-1\}

### Improvements

- **PDF as a document source.** A document template can now take a text PDF from any system (not only JDE) as its source. The PDF is converted into a flat XML that the XSL editor maps like a spool: one element per labelled value on the page (amounts, percents and dates normalised, spaced identifiers such as VAT numbers compacted, a rate printed in a label like "TVA 20,00%" split into its own element, a period into its start and end), one table (columns named after its header, or inferred from the first row when the header is a single cell, wrapped labels merged, closed by a ruled line), the party boxes as address blocks (name, street lines, postal code, city, country, plus the labelled lines printed against them such as supplier code, SIRET, VAT, phone, e-mail), every printed row kept for anything else, and the path of the PDF so the original can be embedded as an attachment. Settings on the template: table start and end anchors, a layout match, a page match (a print holding a statement and the invoice keeps the invoice pages only), and regex fields with an optional rewrite (`Type_JDE|^FACTURE=>F9`). The Process document page, watched folders and the command line process PDF-source templates like XML ones; `-pdf2xml <in.pdf> <out.xml> --text` converts a file on its own; the document editor and the XSL editor load a sample straight from a PDF. Scanned PDFs are refused with an explicit error.
- **Force send from the Process document page.** The send option of XML and PDF sources now offers "Force send" next to "Use settings" and "Skip": every document of the run is sent to the PA as if its document type said F. Available on the command line as `--send`.
- **XSL mapping: constants and flat recaps.** A mapping variable can hold a constant between backticks (`TAG_COMPANY_CODE` = `` `00009` ``), so a single-company source still gets its company in the UBL number and the seller block. A repeating-group variable can point at the document itself with `.`, for a source whose single VAT recap is printed on the document rather than in a group.

### Fixes

- **UBL defaults: per-template payment default not saved.** With the payment override enabled on a document template, the default payment code was written to the global defaults and lost on save. The override now carries its own default.
- **UBL defaults: suppliers override no longer compiles.** A suppliers override saved recently produced a seller template missing the additional-identifiers parameter the framework now passes, and the transform failed with XTSE0680. Fixed for new saves; a template whose suppliers override was saved before this version needs one re-save from the UBL defaults page.

---

## 2026.10.16.1 — 2026-10-16 \{#v2026-10-16-1\}

### Improvements

- **Repair option on the Process document page.** A new "Repair" setting rebuilds the invoice tables of a document whose header, lines, VAT summary and validation rows were lost while its archived source and its status history survived (a case produced by an earlier replace that failed midway). The document is regenerated from its source with the chosen template, exactly as a normal run, but the archive row is kept untouched (PA transaction id, send flag, source), the status history is neither purged nor appended, the rebuilt header takes the status, reason and action of the latest history event that is a real state (the reprocess marker 9912 is looked past, so a reprinted 200 NON_TRANSMISE comes back as such), and nothing is sent to the PA. No notification rule fires during a repair, since the invoice does not change state. Also available on the command line as `-process … --repair`. A document with no history at all is processed normally.

### Fixes

- **Credit notes: project reference rejected by the schema.** UBL 2.1 has no project reference element on a credit note, so every RM document carrying one failed the XSD check (cvc-complex-type.2.4.a on ProjectReference). The XSL framework now emits the project reference (BT-11) of a credit note as an additional document reference of type 50, as the EN 16931 binding prescribes; invoices are unchanged. The invoice window builds and reads both forms, and the PDF prints the project reference from either. Operator templates pick the change up at their next upgrade.
- **API documentation page blank.** The embedded API documentation loaded the Redoc viewer from the CDN without a version. Redoc 3.0 was published on 14 October with a different entry point, and the page stopped rendering on every installation that day. The viewer is now pinned to the 2.x line.

---

## 2026.10.14.1 — 2026-10-14 \{#v2026-10-14-1\}

### Improvements

- **PDF labels per template.** Every text the PDF generator prints (46 labels: document header, parties, lines table, line details, VAT summary, totals, payment) can now be overridden per PDF template and per language, from a new "Labels" panel in the visual builder: the default wording shows as placeholder, a blank field keeps it, a search box and an "overridden only" filter help find them, each row can be reset, and the labels of another PDF template can be copied in. The live preview reflects the overrides. A customer asking for "N° de facture" instead of "N° facture UBL" gets it on their template only; other customers and existing templates are unchanged.
- **Processing rules per document template.** A new "Processing rules" group on the document template (Document tab) routes documents of the XML pipeline before anything is generated. Each rule combines conditions on the document (JDE document type, resolved document type, raw processing type, invoice amount, company, activity, type piece, customer number, document number, or any XPath / spool tag, with in-list, equality, zero, comparison, emptiness and regex operators) with one of two outcomes: "treat as document type X", which continues the document with that type's send / validate / mode / keep settings (for example a zero-amount gratuity routed to ARCHIVEONLY), or "exclude", which records the document only. An excluded document keeps its archived source and header, carries the new status "Excluded by rule" (9914, message = rule name) with a lifecycle event, is visible in the list and counted by the integrity checks, but is never validated, output nor sent. Rules are ordered, the first match wins, and apply to every XML ingestion path (scheduler, watched folders, process, fetch-single, Fetch Input). UBL documents are deliberately left out: their transaction type is already written in the document.
- **Sequence key mode for UBL documents.** A UBL-source document template can now number its documents itself instead of deriving the key from the invoice number: key mode "Sequence" on the Document tab, with a fixed document type (II, incoming invoice, by default), a fixed company and a sequence start. The next number is one above the highest stored for that type and company. Meant for received invoices, whose number follows each supplier's own format, and usable for emitted UBL when the format is not known. The invoice number itself stays stored as the UBL number (BT-1). A document processed twice gets two numbers. The regex pattern and the connector lookup modes are unchanged.
- **Release notes page: collapsible version list.** The version chips show the twelve most recent releases, with a "Show all" chip for the full list and "Show less" to fold it back; the choice is remembered per browser.
- **Despatch advice references.** The XSL framework, the XSL editor, the invoice window and the PDF now handle the despatch advice at document level (BT-16: reference and date) and at line level (EXT-FR-FE-BG-07: reference EXT-FR-FE-140, date EXT-FR-FE-201, optional despatch line number). New mapping slots TAG_DESPATCH_REF / TAG_DESPATCH_DATE and TAG_LINE_DESPATCH_REF / TAG_LINE_DESPATCH_DATE / TAG_LINE_DESPATCH_LINE_ID; the invoice window offers the fields in the header and per line; the PDF prints them in the invoice block and as a line detail, with their own toggles and an overridable label.

### Fixes

- **Invoice line identifiers unique per invoice.** With lines grouped by delivery, the line number (BT-126) restarted at 1 on every delivery, giving duplicated identifiers inside one invoice and, on the database side, line rows lost on the key collision. Numbering is now continuous across the delivery groups; the fallback line numbers of the order and despatch line references follow it.
- **Invoice window: line reference buttons.** The "Customer Order Reference", "Order number", "Customer line no." and "Despatch advice" buttons on a line did not open their field.

---

## 2026.10.12.1 — 2026-10-12 \{#v2026-10-12-1\}

### Improvements

- **Integrity reports.** A new "Integrity" tab on the Reports page runs SQL checks that list what is missing or wrong in NomaUBL compared with a source system: JDE print jobs never integrated, accounting records whose amounts differ, … The checks are defined in the new "Integrity reports" settings template: name, description, database connector, SQL (SELECT only, read-only, row cap and timeout), key columns, and date placeholders filled from the page's period (\{from\}/\{to\}, \{fromJde\}/\{toJde\}, \{fromDMY\}/\{toDMY\}). Results show in the standard grid (search, filters, columns, export), every row being one anomaly. A check can carry an action: "Integrate BIP jobs" maps the job, template and host columns of the result and, on the selected rows, runs the same extraction and processing as `fetch-single <template> bip <job>` through the fetch-invoices batch, with confirmation; the check is re-run afterwards and the summary lists any failed job. Other action types (API or SQL connector calls) will follow.
- **Integrity reports across two databases.** A check can now compare a source query and a target query running on different connectors (JDE on MSSQL, NomaUBL on Postgres…), matched in memory on key columns: "Missing" lists source rows absent from the target, "Extra" the reverse, "Mismatch" the keys present on both sides whose compared columns differ (amounts within a tolerance, 0.01 by default), with the target value and the differing columns added to the result. Keys are normalised before matching (trailing spaces, leading zeros, decimal scale, dates). The single-query "Direct" mode is unchanged.
- **Confirmation before resending to the PA from the invoice window.** The "Resend to PA" button now asks for confirmation, since the document is transmitted immediately and its status moves to Pending (9906). The resend from the invoice list already had one.

### Fixes

- **VAT declaration on Oracle.** The declaration queries placed the table alias in front of the TRIM call, which Oracle rejects (ORA-00904 "UH"."TRIM"); the page then showed "No invoices in this period" instead of the error. Both are fixed: the queries are valid on every dialect, and a server-side failure is now displayed on the page and logged.

---

## 2026.10.11.1 — 2026-10-11 \{#v2026-10-11-1\}

### Improvements

- **SSO (OIDC): token endpoint authentication mode and debug logging.** A new "Token endpoint authentication" setting on the oidc template selects how the authorization code is exchanged: PKCE with the secret in the request body (default, unchanged) or HTTP Basic (Authorization header, no PKCE), for identity providers that accept only the latter. A "Debug logging" switch writes the discovery result, the authorize URL, the token exchange and the ID-token claims to the server log, with tokens and secrets redacted. Sign-ins and refusals (IdP error, expired state, token exchange failure, domain refusal, unknown account) are now always logged.
- **Status statistics by amount.** The status statistics report gets a "Measure" switch: invoice count (as before) or net amount (sum of the tax-exclusive amount, BT-109). Cells, subtotals and percentages follow the selected measure, since a few invoices can weigh most of the money. The Excel export follows the view and its data sheet carries both figures. The API returns an `amount` per grouped row.
- **Reprocess is a reprint.** Reprocessing a non-transmitted invoice regenerates the readable PDF/XML and the UBL file from the archived source into the output and burst folders, without any database change and without re-validating: the stored e-invoice (including a later Fix buyer correction) and its validation results stay as they are, no error status is written. A `--no-validate` option is available on the process command.

### Fixes

- **Integrity check: disputed and suspended statuses.** Disputed (207) and suspended (208) are interim statuses that may be followed by a lower code such as approved (205) or refused (210). The ordering check sorted them by code and pushed them after the final status, which then became the header status. They now keep their chronological position among the other statuses of their cycle, and never count as an inversion. Histories already mangled this way are repaired by the next run.

---

## 2026.10.06.1 — 2026-10-06 \{#v2026-10-06-1\}

### Improvements

- **Invoice deletion follows the PA protection and removes the document entirely.** Deleting an invoice (invoice window button or API) is now refused once the PA has processed it (any standard lifecycle status, 9911, 9913), with the same exception as Fix buyer: a 213 rejection for an addressing reason can still be deleted. The deletion also removes the F564230 log row (source XML, PA transaction reference, source file name), so a later run of the same document starts fresh and the watched folders can pick its source file up again. The button is hidden on protected statuses and the confirmation lists the log among the removed records.

### Fixes

- **Business unit and routing code kept on edit / Fix buyer.** Saving an invoice from the invoice window or correcting the buyer blanked F564230.FEAC04 (business unit) and FEROUT (routing code), since the UBL path carries neither. Both now keep the values set when the document was first processed, as the alpha key already did.

---

## 2026.10.05.1 — 2026-10-05 \{#v2026-10-05-1\}

### Improvements

- **BI Publisher jobs in FX status are picked up when the source XML is extracted.** A job whose UBE ran but whose BI Publisher transformation failed (RJRPDJBSTS = FX) still stores its source XML, which is all the UBL flow needs. Batch scans and single extracts in input (or both) mode now accept FX jobs alongside D / FD. Output-only extracts keep D / FD and report an explicit error on an FX job instead of waiting for it.
- **Generated PDF: information lines.** A line whose billing reference carries the INFORMATION status (the sub-type marker of a zero-amount line) is shown as "Information line" instead of a preceding invoice reference. Real preceding references are unchanged.

### Fixes

- **Integrity check: lifecycle ordering on re-emitted invoices.** Invoices sent again after a correction (Fix buyer, edit window, reprocess keep the history) carry several PA cycles. The ordering check treated the whole history as one cycle: it merged the second run's statuses into the first, pushed the rejections to the end, and reported the second cycle's "Import validated" event as misordered. Each cycle, opened by a sent / pending / reprocess event, is now ordered on its own, membership being decided on event time. Histories already mangled by the previous rule are detected and put back in order by the next run; correctly ordered re-emitted invoices are no longer reported.

---

## 2026.10.02.1 — 2026-10-02 \{#v2026-10-02-1\}

### Improvements

- **"Exclude reviewed errors" on the Dashboard, the Reports and the invoice list.** A new toggle hides the invoices already reviewed by customer service (F564231.UHALRTPSD = Y) that still sit in an error status (the errorTech / errorBusiness groups of the statuses template), so the error KPIs show what is left to handle. Reviewed invoices in any other status stay counted, and the totals remain the true number of invoices. Available on the Dashboard filter bar (kept across navigation), on the Reports status statistics tab and on the invoice list; a dashboard tile click carries the toggle to the list so both agree. The APIs take `excludeReviewed=true` (invoice stats, dashboard overview, status statistics) and `excludeReviewedErrors=true` (invoice list), default off.
- **Line order references: customer order, order number and customer line number.** The invoice line carries three distinct references in the same UBL group (`cac:OrderLineReference`): the customer line number (BT-132, `cbc:LineID`), the customer order number (EXT-FR-FE-135, `cac:OrderReference/cbc:ID`) and the seller's order number (EXT-FR-FE-144, `cbc:SalesOrderID`). The XSL framework gets one mapping slot for each (TAG_LINE_ORDER_LINE_REF, TAG_LINE_ORDER_REF, TAG_LINE_SALES_ORDER_REF); when only the order number is mapped, the mandatory order id falls back to the header purchase order (BT-13). The invoice window offers the three fields per line. The generated PDF groups lines on the order band "Customer Order Reference: … Order number: …" and prints the customer line number under each line; with grouping off, the three references appear as detail rows under each line. Previously the customer line number was treated as the customer order, which printed a band before nearly every line.

### Fixes

- **Fix buyer / edit window: successful re-validation now recorded in the history.** When an invoice in "Echec de validation" (9905) was repaired and validated successfully, the status row was updated to 9901 but no lifecycle event was written, so the history still ended on 9905. The validation outcome (9901 / 9902) is now appended whenever it differs from the latest event; an identical re-save stays silent.
- **Fix buyer: no more spurious notification, electronic address scheme kept.** The audit line "Identifiants acheteur corrigés" is now a plain history entry; it no longer re-fires the notification rule of the current status (e.g. 9905) on every correction. The buyer electronic address (BT-49) keeps the scheme already on the document, or 0225 when none, instead of being inferred from the digit count (a 9-digit identifier used to get 0002).
- **Invoice window: removed elements no longer come back on save.** Deleting a line VAT exemption, a note, a delivery block, an order reference or an item detail in the invoice window is now kept after saving. Previously the save merged the original document back in and restored any element the form no longer emitted. Elements the window does not manage are still preserved unchanged.

---

## 2026.10.01.1 — 2026-10-01 \{#v2026-10-01-1\}

### Improvements

- **Hand-corrected invoices are marked reviewed.** Saving an invoice from the invoice window or repairing it with Fix buyer now sets the customer-service review flag (F564231.UHALRTPSD = Y), provided the validation that follows raises no error. The Review column of the invoice list shows "Reviewed" on every flagged row, whatever its status; the dash stays for untouched happy-path rows and "Pending" for error rows awaiting a look. The API keeps today's behaviour: the new `alertProcessed` field of the create-ubl and fix-buyer endpoints defaults to N.
- **Scheduler status lists the daily lifecycle checks** next to the digests and auto-retries, with their time and last run.
- **Cleaner build**: no compiler warning left with every lint category on, unused imports and code removed.

- **Watched folders: JDE PDF / XML pickup, conversion and batch inside the application.** New *Watched folders* system template: rows of directory, file-name pattern, document template, optional pdf2xml manifest, overlap window and a "must be a mounted share" guard. A run lists each folder for files matching the pattern and newer than the last scan minus the overlap, drops the ones already processed (source file name in F564230) or already waiting as XML in the template's input folder, converts the PDFs in parallel into that folder (XML files are copied as is), then runs one batch per template — the batch keeps its own parallelism. The last-scan date advances on every run, so a failed file is retried while it stays inside the overlap window and reported by name instead of blocking the others; an unmounted share is reported instead of read as empty. The page offers a dry run and a run with an optional backfill date. Available as the batch job source *Watched folders* under global → Scheduling, as `nomaubl.sh watch-folders <env> [--folder N] [--since d] [--dry-run] [--no-process]`, and as `POST /api/watch-folders/run`. The upgrade creates the template empty; nothing runs until a folder and a job are configured.
- **Batch jobs can fire once a day.** Each batch job under global → Scheduling gains a *Daily at (HH:mm)* field: when set, the job runs at that local time instead of its interval, like the auto-retry and the lifecycle checks. The job list, the technical dashboard and the scheduler health card show "daily at 06:30". When the source is Watched folders, the job picks a folder from a dropdown listing the configured directories, or all of them.

### Fixes

- **E-Documents detail shows the template again.** The archived-document modal took the template, type and UBL number from the list row, which only carried the columns of the current view layout; with those columns hidden the Summary showed dashes and Reprocess stayed disabled with "No template recorded". The list now sends them on every row whatever the layout.
- **Invoice window no longer invents a header delivery.** Opening an invoice whose deliveries are on the lines filled the header delivery form with the first line's delivery, and saving wrote it back as a document-level delivery (BG-13), which then showed a Delivery box on the PDF. The window now reads only the document-level delivery; line deliveries stay on the lines.
- **Fix buyer and the edit window no longer overwrite the customer keys.** Saving a corrected invoice replaced the alpha key (F564230.FEALKY) with the buyer SIREN read from the UBL and reset the customer number (F564231.UHAN8) to zero, because the replace rewrote both from the document instead of the stored row. The stored alpha key is now kept whenever it exists — the SIREN remains the fallback for invoices created directly from UBL — and the customer number is carried over when the caller has none. Applies to Fix buyer, the edit window and any replace-mode reprocess, with or without resend; batch processing from a JDE spool is unchanged.

---

## 2026.09.30.1 — 2026-09-30 \{#v2026-09-30-1\}

### Improvements

- **Customer Schematron rules per document template.** New *Custom Schematron* setting on the UBL tab of a document template: one or more precompiled Schematron stylesheets (.xsl, comma-separated, `%APP_HOME%` / `%ENV%` accepted) run after the standard packs on that template only. Customer-specific rules — a mandatory classification, a buyer reference pattern — no longer need to touch the shipped packs, which the upgrade refreshes, and apply only to the templates that opt in. Stylesheets are loaded once per file stamp and cached, so an edited file is picked up on the next validation without restart. Findings land in the validation errors under a short source derived from the file name (`BR-ACME-rules.xsl` → `ACME`); a missing or broken file is reported as an error on the invoice. Batch and single processing, the Validate button and the validate API all honour the setting.

### Fixes

- **Validation errors with a long source or rule identifier no longer fail to save.** The source and rule fields are cut to their column widths (10 and 30 characters) before insertion, so one oversized identifier cannot drop the whole validation result.

- **Price discount derived from net and gross prices.** When a document template maps both the net price (BT-146) and the gross price (BT-148) but no discount amount — the usual JDE spool: net price, list price and a discount factor — the price discount (BT-147) is now derived as gross − net and emitted with the gross as base. The gross price used to be silently dropped, although France makes it mandatory as soon as it differs from the net. A gross equal to or below the net emits no discount; the gross + discount and net + discount mappings are unchanged.

### Fixes

- **Readable PDF: price discount shown as a price.** The price discount and base price sub-row (BT-147 / BT-148) used the 2-decimal amount format; they are unit prices and now keep their decimals like the unit price (up to 6, or the template's price decimals). Line allowances and charges remain amounts.

- **Net unit price column off by default.** The *Net unit price* column added on 2026-09-28 no longer appears unless the template enables it: the built-in template and existing templates print the item price alone, as before. Enable it per template in the line-table columns.

- **Readable PDF: decimals per kind of number.** The PDF template gains three settings next to *Trim zeros*: decimals for amounts, for unit prices and for quantities, each *auto* or 0 to 6. Auto keeps the current display (amounts 2 decimals, prices and quantities as in the UBL), so existing templates render unchanged. A fixed count applies to every number of that kind — line amounts, allowances, VAT rows and totals; item price, net unit price and price discount; invoiced quantities — rounded half away from zero as AFNOR requires; *Trim zeros* still applies on top. Amounts used to round ties to even, which could differ from the AFNOR value by one cent in rare cases; fixed as a side effect.
- **BT-33 legal form without the SIREN.** The seller's additional legal information (CompanyLegalForm) generated by the defaults stylesheet now reads *Capital 5 000 Euros - APE 62.02A* (or *Capital 5 000 Euros* without APE): the SIREN already stands in BT-30 and was printed twice on the PDF. The invoice window builds the same text when the field is empty. Installed stylesheets that still carry the old concatenation are rewritten by the upgrade and by any save from the UBL defaults editor; a hand-customised line is left alone.

---

## 2026.09.28.1 — 2026-09-28 \{#v2026-09-28-1\}

### Improvements

- **Fix buyer on every addressing rejection.** A Rejected (213) invoice can be repaired and resent when its reason is any of the three addressing codes: `ADR_ERR` (already supported), `REJ_ADR` (the platform's addressing control) and `DEST_INC` (recipient unknown in the directory). In all three cases the invoice never reached the customer, which is what makes the resend safe. The *Fix buyer* button and the fix-buyer API follow the same rule; every other PA-processed status stays locked and the plain Resend is unchanged.

- **Readable PDF: net unit price per line.** The line table gains a *Net unit price* column (FR *PU net HT*) between the item price and the amount: line amount ÷ quantity, i.e. the price the customer multiplies by the quantity to get the amount once line allowances and charges are folded in. On an ordinary line it repeats the item price unchanged; otherwise it is rounded half away from zero to at most 6 decimals. The item price column is now labelled *Unit price* / *PU HT* (BT-146) and shows the price base quantity when it differs from 1 (`40,49 / 100`), which was silently ignored before. The line allowance and price discount sub-rows are kept, since they explain the gap between the two prices. New *Net unit price* toggle in the line-table columns of the PDF template, off by default — the item price alone stays the standard layout. Sub-rows now span the real column count, so hiding or adding columns no longer misaligns them. The embedded LISIBLE / PJA attachments use the same renderer and change accordingly.

- **One status watermark per source.** The lifecycle retrieval date (*Last retrieved at*, Status tab) is now kept per status source instead of once for all companies. A company override that polls through its own status connector or endpoint (Esker, Yooz per company) fetches from its own date and saves its own afterwards; overrides sharing the default connector keep following the default template's date. In last-event mode the cursor is the newest item of that company's own search page, so one company's burst can no longer move another company's cursor past events it has not seen. A failed page holds back only that source. On the first run after upgrade an override without a date of its own starts from the default's, then keeps its own — nothing to edit by hand.
- **Full page → continue from the newest event (AFNOR flow search, no offset).** The AFNOR flow search takes a `limit` and no offset, so a window holding more events than the page size was cut, in polls and in the integrity check alike. In last-event mode, when a page comes back full (items = page size) the search is now repeated from the newest `updatedAt` of that page until a page is short, the cursor reaches the end date or it stops advancing; events re-pulled at the boundary are kept once. A full page whose items all share the same date stops with a warning to raise the page size. PAs with real paging (`hasMore`) and the *Now* watermark mode are unchanged. The `{{pageSize}}` placeholder must be what the endpoint sends as the AFNOR `limit`.

### Fixes

- **Watermark save no longer touches other templates.** The date was written by replacing every occurrence of the property in the configuration file; it is now written only inside the properties of the template concerned.

---

## 2026.09.26.1 — 2026-09-26 \{#v2026-09-26-1\}

### Improvements

- **Lifecycle watermark on the last event (PAs without paging).** New *Watermark advance* setting on the Status tab: *Now* (default, unchanged) or *Last event*. In last-event mode the poll cursor becomes the greatest source `updatedAt` seen over the whole search page — every item of the page, chain-filtered ones included — so a PA that caps its search without paging (Yooz: 200 flows, `updatedBefore` ignored) is drained over successive polls instead of losing the tail of a burst. Needs the mapping `event.updatedAt = item.updatedAt` on the list endpoint; falls back to the events' own date on plain lists, and to "now" with a warning when nothing carries a date. Known limit while Yooz orders its page by submission date: on a full page a flow processed faster than its neighbours can slip under the cursor; accepted as a workaround until Yooz fixes the search.
- **Lifecycle mappings merged across the chain.** The `event.*` mappings are now read from both the list endpoint and its chained detail endpoint (list wins on conflict): CDAR XPaths stay on the detail endpoint where the Test tab evaluates them, list-item paths (`item.<field>`) on the list endpoint. Previously a single mapping on the list endpoint hid all the detail mappings.
- **Connector chain: item filter.** A chained list endpoint can now restrict which items are fetched: new *Item filter* field in the Chain block (`field=value`, several values with `|`, several conditions with `;`, on dot-notation fields of the list item). Non-matching items are skipped before the detail call, so they cost no request and can never leak into the results. Made for flow searches that return more than lifecycle messages — Yooz `flows/search` currently returns UBL invoices alongside CDAR statuses: `flowSyntax=CDAR` keeps only the statuses. Empty = no filter; existing chains are unchanged. The connector debug trace reports how many items the filter skipped.

---

## 2026.09.25.1 — 2026-09-25 \{#v2026-09-25-1\}

### Improvements

- **New *Business Rules* page (Documentation).** Two tabs. *Points of attention*: twelve topics written from chapter 4.4 of AFNOR XP Z12-012 (June 2026) and checked against the standard — line and total calculation, rounding, gross/discount/net price, allowances and charges, VAT categories and exemption codes, non-VAT taxes and WEEE, credit notes vs negative invoices, notes and mandatory mentions, profile and invoicing framework, data types, sub-lines, multi-seller invoices — each stating what the standard requires and how NomaUBL implements it, with the chapter cited. *Rule catalogue*: the 148 French CTC rules of the AFNOR matrix (BR-FR controls, consistency, flux 1/10.1 mapping, numeric formats, multi-seller, PPF rules) with full text, family filter, search and the terms each rule constrains. Granted with the other documentation pages.
- **UBL reference rebuilt from the AFNOR XP Z12-012 V1.4 matrix.** 455 UBL terms instead of 201 — every EXTENDED-CTC-FR block is now covered (buyer/seller agents, invoicee, invoicer, payer, line seller, line-level delivery and references, Incoterms, exchange rate, non-VAT taxes, scheme identifiers). Each term shows its official definition in French and English, its data type, code list and profile (BASIC WL / EN 16931 / EXTENDED), the NomaUBL usage hint as a separate note, and the business rules that apply to it — click a rule to read it in place. CII-only terms are deliberately absent. Long identifiers no longer overlap the label, and terms follow the matrix order.
- **AFNOR line amount check before sending.** New validation rule BR-NOMAUBL-02 compares each line's net amount (BT-131) with the AFNOR formula — price ÷ base quantity × quantity, minus line allowances, plus line charges — and reports a *warning* (never an error) beyond 0.011. EN 16931 does not check this formula today; a net price left in BT-146 with the discount repeated as a line allowance is the typical case it catches.
- **Invoice window: price details (BG-29).** Lines gain a *Price (BG-29)* block with gross price (BT-148) and price discount (BT-147); the net price is derived and drives the line amount, the header price is locked while the block is active. The line amount now divides by the price base quantity (BT-149) — a price per 100 or 1,000 units is computed correctly.
- **Lifecycle statuses from a CDAR flow (Esker-style PAs), configuration only.** PAs that expose lifecycle statuses as a flow search followed by one CDAR message per flow (`flows/search` then `flows/{id}?docType=Original`) can now be wired without code: the connector chain carries each XML detail intact, and the lifecycle retrieval evaluates the `event.*` response mappings as XPaths on it — `event.item` names the repeating node (one event per referenced invoice), relative paths resolve inside it, absolute paths on the whole message; UN/CEFACT dates (format 204/102) are converted automatically. The CDAR prefixes `rsm`, `ram`, `udt`, `qdt` are pre-registered. A **Pre-map CDAR lifecycle** button in the connector editor fills the nine mappings (status = ProcessConditionCode, invoice = IssuerAssignedID, reason, action, note, dates); the mappings may sit on the list endpoint or on the chained detail endpoint. The Test tab evaluates item-relative XPaths the same way, and the connector debug trace now prints one `CHAIN` line per run and per fetched flow.
- **Per-company status connector.** A company override can now poll lifecycle statuses through a connector of its own while sending keeps the shared PA connector: new *Status connector* field on the Status tab (default template and every company override), blank meaning "same as the PA connector". Made for PAs that issue separate status credentials per company (Esker): one status connector per company, copied from the first with the *Copy* button, plugged into each override. Existing setups are unchanged.
- **Integrity check bounded by date and company.** The check now takes an end date ("from … until", empty = now) and an optional company; a scoped run only queries that company's status connector and only looks up that company's invoices, so a per-company backfill no longer pulls every company's events. The upper bound reaches the connector as `{{toDate}}` / `{{toDateRaw}}` placeholders (Esker `updatedBefore`); plain dates are widened to the full day. The daily scheduled check is unchanged.
- **Empty PA code = AFNOR code.** A status row with *Collect from PA API* ticked and no PA code is now matched on its own code, which is what a CDAR-based platform returns; the bundled statuses template works as shipped instead of requiring each code to be repeated in the PA code field. Rows with an explicit PA code (ATGP vocabulary, Chorus) behave as before, and such implicit codes are kept out of the `names[]` filter sent to PAs that filter server-side.
- **XSL editor: gross price and base quantity mapping.** New line variables `TAG_LINE_GROSS_PRICE` (BT-148) and `TAG_LINE_PRICE_BASE_QTY` (BT-149). A spool carrying gross + discount maps both and the net price is derived as gross − discount; a spool carrying net + discount still gets its gross emitted as net + discount. Line fields are reordered by theme (identification, quantities, prices, VAT, references, classification) and the hints shortened to one line.

### Fixes

- **Rounding now follows AFNOR (half away from zero).** The invoice window rounded ties toward positive infinity and was exposed to binary floating point: −13.455 came out as −13.45 and 13.455 could come out as 13.45. Every amount computation (price × quantity, line amount, VAT base and amount, document totals, unit prices to 6 decimals) now rounds half away from zero, as §4.4.6 of XP Z12-012 requires. Credit lines with negative quantities and .xx5 ties are the cases affected; the XSL path never computed amounts and is unchanged.
- **Item classification code (BT-158) keeps its internal spacing.** The mapped value was whitespace-normalised, which collapsed multiple spaces inside a classification code and broke matching on the buyer side. Only leading and trailing whitespace is trimmed now; every other line field is untouched.

---

## 2026.09.23.1 — 2026-09-23 \{#v2026-09-23-1\}

### Improvements

- **BIP extraction waits for JDE instead of failing on the race.** A `fetch-single … bip` triggered right after a report ends could find no row in the job control table (F9563110) because JDE commits it asynchronously — the whole file then went unprocessed. The extractor now polls the job with increasing backoff (~80 s window): a not-yet-committed row is retried, a still-running job is waited for, a job ended in error fails immediately with a clear message. A job already Done costs one probe and no wait; every caller (CLI, scheduler, web) is covered — the `sleep` workaround in launch scripts can be removed.
- **Ingestion cutoff: minimum invoice date.** New *Min invoice date* setting (E-Invoicing → Settings → Processing): XML-pipeline invoices dated before it are skipped at the door — no database write, no generation, no PA send. This guards re-runs of old BIP jobs and legacy archives (documents with an F564230 row but no header would otherwise be treated as "never reached the PA" and resent). Empty or unparseable dates are not blocked; empty setting = no cutoff.
- **Skipped invoices are now traced in the processing log.** Overnight runs whose invoices were all held back used to show only START/END SUCCESSFUL. Every skipped invoice now writes its own F564237 row — date cutoff ("dated … before minInvoiceDate"), PA-protected duplicate ("already processed by the PA — replace refused") or legacy duplicate — always, without debug mode.

---

## 2026.09.22.1 — 2026-09-22 \{#v2026-09-22-1\}

### Fixes

- **Blank bank details no longer abort invoice generation.** A supplier row saved in the XSL editor with an empty IBAN or BIC produced an empty-bodied entry in the per-company payment defaults, and every credit-transfer invoice of that company then failed at UBL creation with "An empty sequence is not allowed as the result of a call to ubl:supplier-iban#1". Blank values are now written as an explicit empty string (existing files are repaired by re-saving the Suppliers tab once). A transfer invoice genuinely missing its IBAN now surfaces as a normal validation error (BR-61) instead of a generation abort; non-transfer invoices were and remain unaffected.
- **Generator sequence fix in the base template.** `invoice.xsl` emitted the preceding-invoice reference (BG-3) before the order reference (BT-13), an order both UBL schemas reject when the two are present; the blocks now follow the schema sequence (OrderReference, then BillingReference), matching the main template.

---

## 2026.09.18.1 — 2026-09-18 \{#v2026-09-18-1\}

### Improvements

- **Preceding invoices editable in the invoice window.** The header section gains a *Preceding invoices* block (BG-3, 0..n): reference number (BT-25) and optional issue date (BT-26), with add/remove per row — emitted at their schema position for invoices and credit notes (where BG-3 is the reference to the corrected invoice). The invoice lines gain their own *Preceding invoice* references (EXT-FR-FE-136) in the References group: number, optional date, and the **DocumentStatusCode** picked from INFORMATION / DETAIL / GROUP. Document-level and line-level references stay strictly at their own level — existing line references are no longer read-only.
- **PA pollers ordered and loss-proof after the quiet window.** The import-status poll and the lifecycle status retrieval no longer run concurrently: on a shared wake-up (typically when the quiet window ends over a night's send backlog) the import poll always goes first — the status retrieval waits, and with staggered intervals it defers until one import poll has completed after the window. Lifecycle events therefore always resolve against confirmed invoice UUIDs instead of being dropped. And when an event fetch loses a page (throttling while the PA digests the backlog), the applied events are kept but the watermark no longer advances — the next tick re-pulls the same window (re-applied events are no-ops), so no status can slip behind the cutoff anymore; a warning line reports each incomplete run.
- **Customer: multiple buyer identifiers (BT-46).** Besides the SIREN and SIRET fields, the invoice window's customer section gains an *Other ids (BT-46)* block: any number of additional buyer identifiers, each with its scheme picked from the EAS list. Identifiers that existed on the document beyond the SIREN/SIRET (a routing code, a second SIRET…) are now visible, editable and deletable instead of being carried invisibly.

### Fixes

- **Editing a PA-processed invoice: no more silent no-op.** The *Edit* button is now hidden for invoices the PA has already processed (Rejected 213, Deposited 200, Refused 210…) — the processor was refusing the rewrite anyway but reported it as a successful save. *Copy* remains available on those statuses (creating a new invoice is the right action there) and *Set Status* stays the deliberate unlock. If the save path is still reached, the window now shows an explicit "not saved — already processed by the PA" warning instead of a green confirmation.

---

## 2026.09.17.1 — 2026-09-17 \{#v2026-09-17-1\}

### Improvements

- **PA pollers: pause without restart, and a daily quiet window.** The IT dashboard's Scheduler card gains a pause/resume button on the *PA import poll* and *PA status retrieve* jobs — effective on the next tick, deliberately runtime-only (a server restart always resumes, so a pause can't be forgotten). New `global` properties `fetchQuietFrom` / `fetchQuietTo` (HH:mm, may cross midnight, editable in Settings → Global) define a daily window during which both pollers skip their runs automatically — set it over the send campaigns so the per-invoice import polls don't pile up while the PA is integrating (PA feedback: a long send left invoices pending up to an hour, each accumulating polls that ended up blocking the imports). The window applies without restart and shows on the Scheduler card, highlighted while active. Also exposed as `POST /api/scheduler/pause`.

### Fixes

- **Editing keeps the invoice's original activity and sub-type — always.** Saving an edit (or a buyer fix) re-derived FEAA10 / FESUBTYP from today's template configuration, which could reject the save ("FEAA10 mandatory", or ORA-12899 when an XML template's spool tag name leaked in as a value). The F564230 update no longer touches those two columns: the values written when the document was first processed are the source of truth. Template resolution now only applies where it belongs — fresh inserts (manual creation uses the e-invoicing defaults, batch files their doc template).
- **Reprocess help texts corrected.** The CLI and shell usage still described eligibility as "Rejected 213 or Deposited 200"; the actual rule — unchanged — is Deposited 200 with reason NON_TRANSMISE and template opt-in. Descriptions now match the behaviour.

---

## 2026.09.16.1 — 2026-09-16 \{#v2026-09-16-1\}

### Improvements

- **Dashboard: per-status card rows.** Two new card rows under the hero metrics, organised by the action they call for. First row — invoices that can be **fixed and resent**: 213 (Rejected), 9905 (Validation failed), 9907 (PA import failed). Second row — statuses where the invoice is final and a **new invoice must be issued**: 207, 208, 210. Each card shows the count for the selected period with the status label, colours up when non-zero, and clicks through to the invoice list filtered on that status. The rows have their own visibility key (*Status cards*) in the role's dashboard-card whitelist.
- **Edited invoices can no longer disappear.** Saving an edit rewrites the invoice (purge then re-insert); a failure between the two used to leave the invoice deleted from F564231 with nothing in the log. The rewrite now runs in a single transaction — any failure rolls back and leaves the invoice exactly as it was — and every failure reason is written to the server log.
- **Editing works for credit notes.** The edit window read credit notes correctly but always saved them back as an Invoice document (wrong root, wrong line elements), producing invalid XML. A credit note now rebuilds with its own vocabulary — CreditNote root, CreditNoteLine, CreditedQuantity, CreditNoteTypeCode, payment due date in its schema-correct position — and the preserved elements (including the reference to the original invoice) merge cleanly.
- **Edit save keeps the invoice's context.** The save now passes the invoice's document template along: activity and sub-type resolve from that template's defaults (fixes the "FEAA10 mandatory" failure on edit), the template name is no longer blanked from the invoice, the archived source spool in F564230 is left untouched (reprocess-from-archive stays possible), and the send-to-PA flag reflects the configured intent instead of being forced to "not send" — so a sendable invoice shows its *Resend to PA* button right after an edit.
- **Delete a single lifecycle event.** The history tab gains a per-event delete button (with confirmation): the event is removed and the invoice status realigns on the last remaining event — the clean manual fix when a PA delivers a stray status (e.g. a Refusée it later superseded). Gated by a new dedicated action (*Delete lifecycle event*) in the roles, and available as `DELETE /api/invoices/{doc}/{dct}/{kco}/lifecycle/{seqn}`.

---

## 2026.09.15.1 — 2026-09-15 \{#v2026-09-15-1\}

### Improvements

- **Lifecycle checks on a schedule and from the command line.** The integrity check (backfill statuses the PA delivered but the poll missed) and the ordering check (re-sequence events recorded out of order) can now run without an operator. A new **Lifecycle checks** page in the Management group schedules them daily — pick the time, the checks to run, the integrity window (default: last day) and whether to repair automatically or report only; repairs are the same idempotent, chronologically-ordered operations as the Import Status page buttons. The CLI gains the matching modes for cron outside the web server: `-status-integrity` (with `--lookback`, `--since`, `--apply`, `--notify`) and `-status-order-check` (with `--apply`).
- **Invoice list: Updated column carries the time.** The *Updated* value now includes the update time of day, so a list-view column formatted as `datetime` shows `2026-09-15 15:23:45` instead of the bare date. (The issue date keeps date-only — JDE stores no time for it.)
- **Fix buyer identifiers without re-editing the invoice.** The most frequent PA rejections concern the buyer's SIREN (BT-47), SIRET (BT-46), intra-community VAT (BT-48) and electronic address (BT-49). A new **Fix buyer** button in the invoice window (shown only when the invoice is still correctable — hidden once the PA has taken it) opens a compact form pre-filled from the stored UBL, with the INSEE company search and the PPF electronic-address picker. Only the changed identifiers are replaced inside the stored UBL — the rest of the document stays untouched — then the invoice is revalidated on the spot, an audit event records the old and new values in the history, and an option resends to the PA when validation passes. Also available as `POST /api/invoices/{doc}/{dct}/{kco}/fix-buyer` (documented in the API reference) with format safeguards (SIREN/SIRET length and coherence, VAT shape) and the PA-protection rule enforced.
- **Review badge on deposited-but-not-transmitted invoices.** An invoice Deposited (200) with reason NON_TRANSMISE is not an error, but the recipient has no active reception address — the operator must forward it manually. The *Review* column now shows the Pending/Reviewed badge for this case too (other 200s keep the quiet dash).
- **E-Directory: Peppol registration and platform per company.** Expanding a company card now also queries the public Peppol network (no account needed): a new *Peppol directory* section lists each registered participant (French registrations use ICD 0225, including per-establishment identifiers), its name, registration date and — resolved through the official SML/SMP discovery — the **service provider operating it** (the PA, e.g. Pennylane, with its Peppol seat id; access-point and SMP URLs in the tooltip). The lookup runs on first expand only, and is also exposed as `POST /api/peppol-lookup` for integrations (documented in the API reference).
- **Fix buyer also on rejected addressing errors, with history preserved.** The *Fix buyer* button now also appears for a Rejected (213) invoice whose reason code is ADR_ERR — the addressing error the feature exists to repair (other PA-processed statuses remain locked). The fix now always preserves the full lifecycle history: the PA's own events, the audit line with old and new values, and the fresh validation outcome read as one continuous trail. Reference-list dropdowns (reason codes, action codes, statuses…) are now sorted by code. Peppol lookups honour the e-directory `sslVerify` setting (TLS-intercepting proxies), and an unreachable Peppol Directory now reports the network error instead of showing "not registered".

### Fixes

- **Rule descriptions restored in Integration Errors.** The by-rule view (and the rule tooltips) had lost the description of every CIUS-FR, EXT-CTC-FR and CPRO rule: the description catalog still read the schematron files under their pre-upgrade names, and two label formats (CPRO's space separator, slash-labelled ids like `BR-FR-32-LEGALID`) escaped the parser. The catalog now follows the shipped schematron list automatically — a future schematron package upgrade can no longer strip the descriptions — and both label formats are parsed. Descriptions climb from 979 rules to 1205.
- **Live process events readable.** In the IT dashboard's live feed, intermediate step events (PARSE, VALIDATION, DBINSERT…, SENDTOPA) overflowed their badge column and displayed clipped; the column is now sized for step names and every event renders as an aligned badge like START/END.

---

## 2026.09.14.1 — 2026-09-14 \{#v2026-09-14-1\}

### Improvements

- **Lifecycle events inserted in chronological order.** When a platform delivers (or the integrity check recovers) a status event older than events already recorded, it is now inserted at its chronological position — based on the event's platform timestamp — instead of being appended at the end, and the invoice's current status only changes when the event is genuinely the most recent. Recovering an old missing status can no longer knock an invoice back to a past state. Applies to the regular status poll and to the integrity check's apply.
- **Ordering check extended to standard statuses.** The lifecycle ordering check now also detects standard statuses recorded in the wrong order (e.g. 202 *Reçue* before 200 *Déposée*) — the numeric order of standard codes is treated as canonical. The repair **re-sequences** the events into the correct order (nothing is deleted; internal statuses keep their positions) and realigns the invoice status, with the usual before/after preview and per-invoice selection.
- **Report statistics: choose the grouping.** Chips above the report select which levels build it — activity, status, rejection reason, in any combination (e.g. statistics per status only). Expansion, percentages and the Excel export follow the chosen grouping.
- **Invoice edit: customer picked end-to-end.** Search results are easier to read (badge, name and identifier on one line, address below); searching a bare SIREN or SIRET now lists all the establishments (same second INSEE lookup as E-Directory); an optional SIRET field completes the SIREN. The electronic address is no longer guessed from the SIREN/SIRET: a PPF directory list — opened automatically after selecting a company, or anytime via the button next to the identifier field — shows the electronic addresses registered for the SIREN with their active/disabled state; picking one fills the identifier and its scheme, then the list closes.
- **Invoice window: history refreshed after saving.** The history tab (lifecycle events and validation errors) reloads right after a save — no need to close and reopen the window.
- **E-Directory: "electronic addresses" spelled out.** The PPF directory lines are now labelled electronic addresses (section title, column, counter on the company card), making explicit what can actually receive an invoice.

### Fixes

- **Per-file BAR document-type default now saved.** In the XSL Editor's UBL defaults, overriding the default transaction type (Routage BAR) for a specific file reverted to B2B on reload — the override stored the code mappings but not the default. It now persists like the other per-file overrides.
- **Group / Columns menus scroll.** The grid's Group-by and Columns menus are capped at half the window and scroll internally, so long column lists stay fully reachable.
- **Edited invoices keep every original detail.** Saving from the edit window rebuilt the XML from the form alone: repeated elements not shown in the form (additional notes, references…) lost all but their first occurrence, invoice-line elements could come out in an order the XSD rejects, and the deliver-to identifier on lines lost its scheme (Schematron EXT-FR-FE-146). All three are fixed — content not shown in the form is preserved as-is, the line element order follows UBL 2.1, and identifier schemes survive the round-trip; the buyer's SIRET and SIREN identifications are carried through as proper buyer identifiers.

---

## 2026.09.13.1 — 2026-09-13 \{#v2026-09-13-1\}

### Fixes

- **BIP batch on multi-host JDE: extraction now scoped to the job's host.** Job numbers are only unique per execution host; extraction by number alone pulled every host's rows for that number — foreign reports' files (PDF, Excel…) landed in the input folder and the processed file could carry the wrong name. Extraction now filters on the host everywhere: the scheduler scan, the Fetch Input selection (which passes each job's host along) and explicit re-runs.
- **BIP jobs follow their report's pipeline.** A job whose report filter maps to a UBL-source template is now processed through the UBL pipeline (correct file path, in-process run) instead of being handed to the XML subprocess — which failed with "file not found" while the batch still reported success. Missing-input errors are now emitted in the structured log format, so such a file counts as failed instead of green.
- **"F – Force send" honoured for UBL sources.** A document type set to *Force send* in Document Types now sends on the UBL pipeline exactly as on the XML pipeline (warnings allowed, validation errors still block); it previously fell back silently to the global e-invoicing setting and nothing was sent.

### Improvements

- **API request log shows the multipart detail.** The DEBUG line for a connector call with a multipart body now lists each resolved part (file parts as their path, text parts with their final values) — a PA rejecting a body field can be diagnosed from the log instead of guessing.
- **E-Directory: Esker directory format supported.** The routing-lines listing also understands numeric reachability flags (Esker's `HasAssignedPlatform` 1/0) in addition to true/false.

---

## 2026.09.12.1 — 2026-09-12 \{#v2026-09-12-1\}

### Improvements

- **Browse invoices without leaving the window.** The invoice window gains previous / next arrows (and the ← → keys) to move through the invoices of the list — same order and filters as the table on screen, with a position indicator (e.g. 3 / 50). Past the last invoice, navigation loops back to the first.
- **BIP batch: no more missed jobs.** The batch fetch now tracks each JDE host by **job completion time** instead of job number. Job numbers are assigned at submission, so a long-running job finishing after a shorter, higher-numbered one could fall below the watermark and never be fetched — completion-time tracking makes that impossible. The mark advances after each job, so an interrupted batch resumes exactly where it stopped, re-fetching nothing. The transition is automatic (first run after upgrade fills the date, visible and editable next to the job number in Settings → Global), the submit-date lookback safeguard is unchanged, and explicit job-number runs are unaffected.
- **BIP batch: choice of extracted outputs.** The fetch settings gain an output-type selection (PDF, XML, Excel…) applied when the batch extracts job outputs — several types can be combined, e.g. XML plus the readable PDF to embed in the UBL. A default applies to every report and each report filter can override it; empty keeps extracting every output type.
- **E-Directory: every PPF addressing identifier visible.** The page is reorganised by company: one collapsed card per SIREN (name, head-office address, INSEE state, directory summary) that expands into the INSEE establishments (their own collapsible group) and a new **PPF directory lines** list — every identifier registered for the SIREN, whatever its form (SIREN, SIREN+SIRET, routing code, suffix), with its enabled/disabled state. Identifiers like `422250845_FGX`, previously undetectable, now appear. One directory call per company replaces the per-row probes; searching by SIREN or SIRET now lists all establishments (a second INSEE lookup by company name fills what the numeric search omits). The listing goes through the connector's `directory-check-siren` endpoint, now returning the full lines with per-endpoint response mappings (ATGP and Yooz shapes supported); when the endpoint is not configured, the page says so instead of guessing. The processing-time directory check is unchanged; the `directory-check-siret` endpoint is obsolete.
- **UBL templates: conditions accept element paths.** In the pipe-separated specs for custom extension fields, notes and item properties, the condition and non-empty columns now accept a slash path (e.g. `Facture_Entete_S4/CLI_TYPE_ID242`) in addition to a plain element name — required for source files whose fields sit below an intermediate group. Plain names behave exactly as before, so existing templates are unaffected; the value column already supported paths.
- **API reference brought up to date.** The documentation served at `/api/docs` now covers every endpoint — around forty entries had accumulated undocumented, including the whole Reports section (statistics, query tool, saved reports), the lifecycle integrity and ordering checks, the invoice status detail, the VAT declaration, background jobs and system information, SQL connectors, and the password-reset / OIDC sign-in flows. Request and response examples reflect the actual payloads, and three new sections (Reports, VAT, System) organise the reading.

---

## 2026.09.11.1 — 2026-09-11 \{#v2026-09-11-1\}

### Improvements

- **New Reports page — status statistics.** A new *Reports* entry in the sidebar opens the first analytical report: invoice counts broken down by activity code, status and rejection reason, split per transaction type (B2B, B2BINT, B2C, B2G) with counts and percentages at every level. Rows expand and collapse with subtotals, and a status with a single reason renders as one compact line. The period filter offers the same three date bases as the dashboard (activity, document or archive date). One click exports an Excel workbook with two sheets: the report as displayed and the flat data, ready for custom pivots. Access is granted per role (new *Reports* page in the Navigation group); the page is designed to host further report tabs.
- **Reports page — query tool.** A second tab lets operators build their own extractions without SQL: pick a dataset (invoices, archived documents, lifecycle events, validation errors), choose the columns, and narrow with filters — status, reason, action and transaction-type filters use searchable multi-select pickers fed by the reference lists, dates use range pickers, and the period bar with its date-basis toggle leads the screen. Results load into the standard grid with all its tooling: search, per-column filters, grouping, column show/hide and reorder, CSV/Excel export. A query can be **saved as a named report** — dataset, columns, filters, column layout and grouping included — and restored in two clicks; the report library lives in its own `config-reports.json` file, easy to back up and promote between servers. Document-number filters perform exact numeric lookups, and clearer column names (*Document number*, *Document type*, *Transaction type*) also improve the list-view column picker in Settings.

### Fixes

- **Invoice window: stale messages cleared.** The confirmation shown after *Resend to PA* (and the validation / edit results) no longer lingers after closing the window — every message now clears when the window closes or another invoice is opened.

---

## 2026.09.10.1 — 2026-09-10 \{#v2026-09-10-1\}

### Improvements

- **One date basis for the whole dashboard.** A selector next to the period filter chooses which date drives every widget — *Activity date* (last update, the historical behaviour), *Document date* (invoices issued), or the new *Archive date* (documents processed). Hero cards, status pipeline, daily volume, per-company and top-error widgets all follow the same choice, so their numbers reconcile. The invoice list's date selector gains the same *Archive date* option.
- **Failed archive writes now say why.** When the invoice archive row (F564230) cannot be written from a UBL source, the result shows the actual cause (missing mandatory field, database error) instead of pointing at the log — and a length-constraint violation lists every written value with its size, naming the offending column immediately.
- **VAT point date (BT-8) per company, and on the readable PDF.** For invoices under "TVA sur les débits", the VAT point date code is now a company-level default: each supplier company (XSL Editor, Suppliers tab) can set it — invoice date, delivery date or paid to date — used whenever the source file carries no value; the source mapping keeps priority. The codes and their labels live in a new *VAT point date codes* reference list, editable under Settings like the other code lists. The readable PDF now displays the VAT point as its meaning (e.g. « Exigibilité TVA : Date de facture (débits) »), including when the invoice period carries no dates. Existing installations must run the upgrade (templates and reference list).

---

## 2026.09.09.1 — 2026-09-09 \{#v2026-09-09-1\}

### Improvements

- **Integrity check for lifecycle statuses.** The *Retrieve Statuses* page gains a check: pick a date and compare every platform event since then with the recorded lifecycle. Missing statuses are listed in a selectable table — apply all or only some, optionally firing the notification rules (off by default). Obsolete internal statuses (platform stage already passed), unknown invoices and unmapped codes are reported separately. Runs in the background; safe to re-run at any time.
- **Lifecycle ordering check.** A second check scans the database for internal platform statuses recorded *after* a standard lifecycle status, and for invalid codes (raw platform text stored by a mapping mistake). Selected rows can be removed in one click; the invoice status is realigned with its last remaining event.
- **Status details on the invoice.** The invoice summary now shows, under the status badge, the current rejection reason, expected action and status note, plus the full status message in a collapsed group (useful for long platform errors). All of them are also available as custom-action parameters — `{message}`, `{reasonLabel}`, `{actionLabel}`, `{actionNote}` — alongside the notification-style `{doc}`, `{dct}`, `{kco}`, with no list-view configuration required.
- **Smarter duplicate handling, safer resend.** Re-processing an already-archived document is now decided by its status rather than by the Replace parameter alone. Documents that are not sent to the platform keep the historic behaviour (archived once; Replace to overwrite). Invoices that never reached the platform (created, validation or send failed, interrupted run) are reprocessed automatically — no flag needed. Invoices already processed by the platform (standard lifecycle status, or export/import validated) are always skipped: Replace is refused, and the *Resend to PA* button and bulk resends refuse them too. To deliberately push such an invoice again, first set its status back with *Set status*. The Reprocess flow is unaffected — it remains the sanctioned regeneration path for those invoices, and now records only the single *Reprocessed* event in the history instead of replaying the creation stages.
- **Custom actions: status filter and review before run.** Each custom action can now be limited to chosen statuses (empty = every status), so a "create case" button only appears on rejected invoices. And clicking a custom action first opens a review window with every value about to be sent — editable — with Run / Cancel: adjust the message if needed, or back out safely.

### Fixes

- **Status updates can no longer be lost or misordered.** Three long-standing race conditions in the status polls are closed: two flows writing the same invoice at the same moment no longer collide on the lifecycle table (the loser now retries instead of dropping the event); the import check no longer applies a stale outcome — and no longer knocks the status backwards — when the lifecycle poll advanced the invoice during the run; and events created around a poll's cutoff are no longer skipped forever — each run now re-scans a short overlap, with duplicates structurally impossible.
- **Pre-lifecycle statuses stay in their place.** Internal platform stages (export validated, import validated…) are no longer appended once the invoice's official lifecycle has started, on any retrieval path.

---

## 2026.09.08.1 — 2026-09-08 \{#v2026-09-08-1\}

### Improvements

- **Reprocess scope tightened.** Reprocess (invoice list, IT dashboard card, `-reprocess` command) now applies only to deposited-but-not-transmitted invoices (200 with reason NON_TRANSMISE); validated-never-sent invoices (9901) are no longer offered, in addition to yesterday's removal of rejected invoices (213).
- **Bank details per company.** Each supplier company in the XSL Editor (Suppliers tab) can now carry its IBAN (BT-84), BIC (BT-86) and account holder (BT-85). When the source file provides no value and the payment means is a credit transfer (codes 30, 42, 58 — the only ones where the IBAN is mandatory), the invoice's company details are used automatically. Other payment means and self-billed invoices are unaffected. Existing installations must run the upgrade for their document templates to gain the fallback.

---

## 2026.09.07.1 — 2026-09-07 \{#v2026-09-07-1\}

### Improvements

- **Status pages now show live progress.** *Retrieve Statuses* and *Import Status* run in the background and their results table fills as the run advances (start, requests done, summary) instead of appearing only at the end. The run's lines are also kept in the server log — they were previously missing whenever the run was triggered from the interface.
- **Import status checks run in parallel.** Pending invoices (9906) are checked several at a time — new *Import parallel* setting on the e-invoicing Status tab (default 4, max 8). A new *Poll parallel* setting does the same for the per-invoice lifecycle poll.
- **Bulk sending runs in parallel.** *Send all waiting*, *Resend all* and the invoice-list bulk resend send several invoices at a time. Defaults are configurable under global settings → Scheduling → *Bulk Send* (workers + delay per worker); each nightly auto-retry routine can override them. Setting workers to 1 restores the previous sequential behaviour.
- **New command `-send-waiting`.** Sends every invoice held for review (flag W) to the PA from the command line — the equivalent of the dashboard button, for scheduling outside the web server. Options `--delay` and `--parallel`; exit code reflects failures.
- **Quieter scheduled runs.** The periodic status polls no longer write per-invoice "still pending" lines or step-by-step progress to the log — one summary line per run; the detailed narration remains on interface and command-line runs.
- **Extract & Process directly from E-Documents.** The document detail view now offers an *Extract & Process* button: the archived spool is re-extracted and re-processed with the document's template, exactly like the Extract & Process page with the Archive source — parameters are taken from the document itself, and replace mode is forced so the rerun overwrites the previous result. Available only when the document has a template and an archived source.
- **Reprocess is now reserved for never-transmitted invoices.** Rejected invoices (213) are no longer offered for reprocess — eligibility is limited to deposited-but-not-transmitted (200) and validated-never-sent (9901) invoices, in the invoice list, the IT dashboard card and the `-reprocess` command.

### Fixes

- **Default status list completed.** The shipped statuses template now includes the internal codes the application can produce or that platforms commonly report (9908 mail sent, 9909 PA export failed, 9911 PA export validated, 9912 reprocessing, 9913 PA import validated), so their labels display out of the box instead of showing the bare code.
- **Lifecycle notes from the platform now display as readable text.** Rejection details (rule texts) sent by the platform arrived with encoded characters (`'`, `\/`…) and were shown as-is in the invoice lifecycle. Retrieved statuses are now stored as clean text, and events recorded before the fix are displayed decoded.
- **Amounts without a leading digit no longer fail validation.** A negative amount below one euro coming from JDE as `-.80` is now emitted as `-0.80`, as required by the French decimal rules (BR-FR-DEC-01). Existing installations must run the upgrade for their document templates to pick up the correction.
- **Send failures (9904) now record their cause.** The status message and the error detail carry the actual reason — timeout, connection failure, or the platform's HTTP response — instead of a generic "send failed". A timeout after the platform accepted the invoice (invoice present at the PA but no identifier stored) is now recognisable directly on the invoice, so you know to verify at the PA before resending.

---

## 2026.09.06.1 — 2026-09-06 \{#v2026-09-06-1\}

### Improvements

- **French Schematron packs updated to V1.4.0 fix04 (2026-09-04).** The Flux 2 (CIUS-FR) and EXTENDED-CTC-FR validation rules are upgraded to the latest FNFE publication — date-format handling, multi-note checks, the BT-23 message and the charge-reason `listID` control are corrected, and the FATAL mode now applies from **October 1, 2026**. The About page shows the new versions.
- **E-reporting (Flux 10) transmissions are now validated before sending.** Every generated report is checked against the official PPF schema and the Annexe 7 v1.8 rules — exactly like B2B invoices. A non-conform report is recorded with the new status *9958 — Echec de validation* and the detailed findings, is never sent to the PA, and its invoices stay available: once the cause is fixed, the next run rebuilds the same period automatically.
- **Regenerate an e-reporting report.** A report that was not accepted (created, send failed, import failed, rejected, validation failed) can be regenerated from its detail view: the report is cancelled (new status *9959 — Annulé, régénéré*, kept for audit), its invoices become selectable again, and a new report is built for the same period — including late arrivals — then validated and submitted per your settings. Cancelled reports no longer offer Resend or Download. Reports already with the PA cannot be regenerated.

- **Lifecycle statuses without a webhook — per-invoice retrieval mode.** A new *Per invoice* lifecycle mode (Status tab) covers platforms with no date-windowed search API (e.g. TX2): each run polls a bounded, fairly-rotated batch of invoices still in the configured "active" statuses, reads their full history (standard UBL ApplicationResponse, rejection reason included), maps the platform codes through the statuses template and applies only what isn't recorded yet — notifications fire as usual. An invoice reaching a terminal status (210, 213…) stops being polled. Platforms accepting a document-id list can be queried several invoices per request (*Poll group size*), keeping the API volume low even at tens of thousands of invoices per day. The default *Search by date* mode is unchanged.
- **Import status: priority mapping across multiple codes.** When the platform's import response carries several status codes (a lifecycle history), the status map's declaration order now decides — the first matching entry wins. A plain XPath replaces conditional expression workarounds; single-code platforms are unaffected.
- **Rejection reason from XML platforms.** When an import is rejected and the platform reports the cause in XML rather than a JSON error list, the mapped reason now becomes the failure message on the invoice (9907) instead of leaving it blank.

### Fixes

- **E-reporting XML now conforms to the official Flux 10 format.** The transmission is wrapped in the required `Report` envelope, the mandatory business process block is always present with the official profile identifier, seller and buyer carry the identifiers the PPF accepts (with the VAT number derived automatically from the SIREN or the intra-community identifier), and amounts follow the official schema. Previously generated reports can be resubmitted correctly via Regenerate.
- **E-reporting status labels no longer show blank.** Status codes added after your configuration was created (9958, 9959…) now display their built-in labels; your customized labels keep priority.
- **The web interface updates immediately after a deployment.** Browsers could keep running the previous version of the interface from cache after a server update; pages are now revalidated on every load, and the application bundles are cached efficiently.

---

## 2026.09.05.1 — 2026-09-05 \{#v2026-09-05-1\}

### Improvements

- **Keep PDF now also generates the PDF for UBL-mode document types.** For a document type processed in UBL mode (for example B2C e-reporting), ticking *PDF* now produces the readable PDF and its index XML — exactly as in BURST mode — and copies them to the burst output directory. Previously the checkbox only copied files that BURST mode had produced, so UBL-mode types never got a PDF.
- **Reprocessing now covers validated invoices that were never sent.** Invoices in *Validation réussie* (9901) — typically document types configured not to be sent — can now be reprocessed from the dashboard, the invoice list or the command line, regenerating their outputs (readable PDF and XML included) from the archived source. Useful to produce files that are missing for invoices processed before today's improvements.

### Fixes

- **PA status retrieval no longer misses events.** The date used to ask the platform for "everything since the last poll" was recorded in local time labelled as UTC; a platform comparing it as real UTC saw a date two hours in the future and returned nothing, so status updates (rejections, refusals…) were silently skipped. The date is now recorded in true UTC. After updating, set *paStatusLastRetrievedAt* back a few hours once to catch up on the missed window.
- **Statuses received from the PA now trigger notification rules.** Statuses fetched by the lifecycle poll (Rejected 213, Refused 210, Deposited 200 with a reason…) updated the invoice but bypassed the notification engine — rules on those statuses only fired from the manual test button. They now go out on the configured channels like any other status change.
- **Splitting a large spool across parallel workers no longer aborts with an internal error.** Even after the 2026.09.03.1 fix, bursting a multi-invoice file could still fail intermittently with a fatal indexing error: the parallel workers were still reading from one shared in-memory copy of the source file. Each invoice now gets its own private copy before the work is split, so parallel runs complete reliably.

---

## 2026.09.04.1 — 2026-09-04 \{#v2026-09-04-1\}

### Improvements

- **Process a whole folder of invoice files in one run — in parallel.** For XML-spool templates, processing can run once against the template's input folder instead of once per file, and now handles several files at the same time to use the available CPU — much faster when a folder holds thousands of single-invoice files. Each file is still handled as its own unit (its name, source archive and traceability are kept) and a failure on one file doesn't stop the others.
- **Limit how much CPU processing uses.** A new *Max threads* setting (Global settings → Processing) caps how many invoices are processed at once, so a shared server keeps headroom for other services. Leave it blank to use every available core.
- **Scheduled and on-demand folder processing of XML templates now runs in parallel.** A directory scan for an XML-spool template processes the whole folder in one fast parallel pass — like the command-line batch — instead of one file at a time. UBL templates and per-job (BIP) processing are unchanged.
- **Failed files are set aside instead of looping.** A new *Errors Directory* setting (Global settings → Directories): when a file fails, it is moved to the errors folder so a repeated directory run no longer retries the same failing file endlessly. Leave it blank to keep the previous behaviour (file stays in place).
- **Clearer message when the template or configuration is wrong.** A template name that isn't defined in the configuration (or a configuration missing its global section) now reports exactly what's missing, instead of a generic internal error.

### Fixes

- **Invoice list: the selection checkbox column is no longer over-wide.** It is now sized to the checkbox and centred, instead of taking an equal share of the table width.
- **Reliable high-volume and parallel processing.** Processing a large spool or a big folder could occasionally fail with an internal error, report a duplicate log-entry error, exhaust system resources, or print a spurious "could not load status definitions" warning. These no longer happen, so large runs at full parallelism complete cleanly.
- **Invoice lines without a delivery block are no longer dropped.** In the PDF-to-XML conversion, a line with no preceding delivery/BL block (for example a standalone shipping charge) could be placed outside its delivery grouping and then skipped further down the pipeline — losing a real line and unbalancing the invoice total. Such lines now stay grouped and are kept, so line counts and totals reconcile.

---

## 2026.09.03.1 — 2026-09-03 \{#v2026-09-03-1\}

### Fixes

- **Invoice lines now show every classification code.** When an invoice line carries several item classification codes (BT-158), the invoice detail view lists them all instead of only the first — matching what the readable PDF already shows.
- **Processing large spools in parallel no longer fails intermittently.** On big spools, concurrent workers could abort a run with an internal indexing error; the invoice records are now snapshotted before being split across threads, so runs at full parallelism complete reliably.
- **Amounts with a trailing minus sign are read as negative.** Source values where the sign trails the number (mainframe/COBOL overpunch, e.g. `123.45-`) are now converted to proper negative amounts (`-123.45`) in the UBL and the readable PDF, instead of being treated as positive. Well-formed values are unaffected.

---

## 2026.09.01.1 — 2026-09-01 \{#v2026-09-01-1\}

### New features

- **Supporting documents can be referenced without an attachment (BT-122 / BT-123).** In the mapping editor's *Supporting Documents* section, an entry can now carry just a supporting-document reference (BT-122) and an optional description (BT-123) with the attachment left empty — so an invoice can point to a document without embedding it. Entries that do carry a file are unchanged.
- **Invoiced object identifiers (BT-18).** A new *Invoiced Object Identifiers* mapping section records the object an invoice relates to (subscription, meter, asset…), with the scheme chosen from the document-reference-codes list. The identifier is also shown on the readable PDF (invoice block), labelled by its scheme.

### Improvements

- **Setting an invoice status on the platform no longer needs a lookup endpoint.** When the platform connector doesn't define a *resolve-invoice* search endpoint, the status is now posted using the platform UUID captured at submission instead of failing. Platforms that require the lookup keep using it.
- **UBL Reference now documents the payer / direct-debit block and other recently-added fields.** The reference page lists the full payer party (EXT-FR-FE-BG-02 / EXT-FR-FE-43…65), the order reference date, the buyer trading name, and the item-classification scheme id and version.

### Fixes

- **Advanced-filter "contains" matches text anywhere again.** The *contains* (`~`) operator on the invoice list finds the term mid-value, not only at the start (e.g. a customer filter `~ SAVOIE` matches "… SAVOIE …"). Exact and programmatic filters keep using the fast indexed match.
- **Retrieving platform statuses no longer fails on XML responses.** Polling lifecycle statuses from a platform that answers in XML (UBL *ApplicationResponse*) previously errored out; the built-in XML parser is now used regardless of the Oracle libraries on the class-path.
- **Status polling supports platforms that return a plain list.** The lifecycle-status poll now also reads a bare JSON array response, not only a list wrapped under a named field — so report-style status endpoints can be wired up.
- **Supplier electronic address (BT-34) is now saved.** In UBL Defaults → supplier companies, the electronic address field persists on save like every other company field.

---

## 2026.08.31.1 — 2026-08-31 \{#v2026-08-31-1\}

### New features

- **Reprocess a rejected or non-transmitted invoice.** An invoice that was **rejected** by the platform (status 213) or **deposited but not transmitted** (status 200) can now be reprocessed: it is rebuilt from the JDE XML source archived at first submission. The e-invoice is regenerated — so the invoice stays in the E-invoicing list — and the readable PDF and XML are produced. The invoice **keeps its current status**: a *Retraitement* entry is recorded in its history, nothing is re-sent to the platform, and each invoice is reprocessed only once. Reprocess is **off by default** and enabled per document type with the new **Allow reprocess** setting (document setup); only XML-source templates are eligible.
  - **E-invoicing list** — tick one or more invoices and click **Reprocess selected**.
  - **IT dashboard** — the new **To reprocess** card shows how many invoices are eligible and reprocesses them all in one click.
  - **Command line** — `./nomaubl.sh reprocess <env>` reprocesses every eligible invoice, for scheduling or bulk runs.

---

## 2026.08.29.1 — 2026-08-29 \{#v2026-08-29-1\}

### New features

- **Item classification can be repeated on an invoice line.** The line-item **Item classification (BT-158)** mapping is now a repeatable group (up to four entries), each with its own source path and scheme (STI, CPV, UNSPSC…), so a line can carry several classification codes — the same way the standard item identifier already works. Existing single-classification templates keep working unchanged.
- **Direct-debit payer (SEPA prélèvement) support.** Invoices can now carry the full payer / payment-mandate block — the debtor's name, SIREN, VAT, address, contact, identifiers, electronic address, plus the mandate reference and debited account (IBAN). A new **Payer / Direct-debit mandate** section in the mapping editor configures it, and the readable PDF shows the payer and debited account alongside the payment details. Emitted only when a payer field is set, so ordinary invoices are unchanged.

### Improvements

- **French e-invoicing validation updated to the 1.4.0.03 rule pack.** The BR-FR (Flux 2) Schematron was updated to the latest FNFE-MPE correction: a line-level document reference — such as a delivery-note number — that contains a space is no longer wrongly rejected, and *B2CInt* is now accepted as a routing code.

### Fixes

- **PDF-to-XML converter: an order's lines are no longer split across a page break.** When an order spanned a page break, its line items could be scattered across delivery blocks and mixed with the previous order's, leaving orphan line sections. Line items now stay grouped under their delivery block whatever the page breaks — only a change of invoice number starts a new block.
- **Readable PDF: all item classification codes are now shown.** When an invoice line carried several classification codes (BT-158), the readable PDF printed only the first; it now lists every code, each with its scheme.

## 2026.08.28.1 — 2026-08-28 \{#v2026-08-28-1\}

### Improvements

- **Longer routing codes are no longer truncated.** The invoice routing/treatment code field was widened (10 → 20 characters), so values such as *ArchiveOnly* and *OutOfScope* are stored in full. A database migration is applied automatically on upgrade.

## 2026.08.27.1 — 2026-08-27 \{#v2026-08-27-1\}

### New features

- **Review invoices before they are sent (Waiting).** Document types gain a **Waiting (W)** send option: matching invoices are generated and validated but held instead of being sent to the PA, so they can be reviewed first. A new **Waiting for review** card on the Technical Dashboard counts the held invoices and releases them all to the PA in one click.

### Improvements

- **"Do not send" document types can no longer be sent to the PA.** When a document type is set to *Do not send*, the Resend action is hidden on the invoice and the platform refuses any manual or bulk send — so a non-transmissible invoice can't be pushed out by mistake.
- **Send several invoices to the PA at once.** The invoice list now has a checkbox on each row and a **Resend selected** button, so a batch of invoices can be resent in one action (with a progress view). Only invoices that may be sent are selectable — *Do not send* rows are disabled.
- **Archive-only invoices (B2C, B2BInt) are no longer transmitted to a recipient.** For platforms that support it (e.g. Yooz), invoices whose routing type is B2C, B2BInt, Archive-only or Out-of-scope (all e-reported rather than routed) are now flagged as archive-only on the API call, while B2B / B2G keep transmitting — determined automatically from the invoice, on both the first send and any resend. Use the `{{passThrough}}` placeholder in the connector body to enable it.

### Fixes

- **Readable PDF: order and buyer reference labels are now translated.** On a French invoice, the "Order" and "Buyer Ref." labels in the readable PDF header stayed in English; they now show as **Réf. commande** and **Réf. acheteur**.
- **Readable PDF: line-level preceding-invoice reference now shows its date.** On a credit note, a preceding-invoice reference carried on an invoice line printed only the document number; it now prints the issue date next to it, like the header reference.

## 2026.08.26.1 — 2026-08-26 \{#v2026-08-26-1\}

### New features

- **Daily digest can report all archived invoices, not just errors.** Each daily digest now has a **Report** option: *Integration errors* (the existing digest, invoices with validation errors in the window) or *All archived invoices* (every invoice created in the window). The documents report attaches the e-documents columns — document number, type, company, activity, sub-type, send-to-PA, customer, amount, dates, source file, PA UUID, status and reason — and can be narrowed with the same column filters (e.g. sub-type or activity). The severity filter applies to the errors report only.

## 2026.08.25.1 — 2026-08-25 \{#v2026-08-25-1\}

### New features

- **SOAP / XML API connectors.** An API connector endpoint can now send an XML (SOAP) request body: pick `text/xml` or `application/soap+xml` as the content-type, paste the envelope as the body with `{{placeholders}}`, and the Content-Type header is set automatically. Values substituted into the body are XML-escaped, so a `&` or `<` in a field (e.g. a customer name) can no longer break the envelope. Responses are read with the existing `xml` / XPath mappings, so SOAP services can be called from notification actions and connectors like any REST API.

### Improvements

- **Invoice and document lists are much faster on large tables.** Filtering a big archive (millions of rows) no longer forces a full-table scan: an all-digits document-number filter now seeks the primary key, code/key columns (document type, company, alpha key) use their indexes, and text search matches from the start of the value by default — typing explicit `%…%` still does a full substring search on demand.
- **Connector debug shows more.** With a connector's debug enabled, the request log line now lists the request headers (credential values masked), and request/response bodies are logged in full (bounded by an optional `debugBodyLimit`) — enough to see a complete SOAP envelope or fault.

### Fixes

- **Notification actions no longer send database padding to APIs and emails.** Values read from fixed-width database columns were passed to API actions (and shown in emails) with trailing blank padding, which some services rejected. They are now trimmed before use; internal spacing is preserved.
- **A failed notification action now shows why.** When an API action fails, the notification email, portal entry and rule Test result now include the HTTP status and the response body (e.g. the SOAP fault), instead of only reporting that the action failed.

## 2026.08.19.1 — 2026-08-19 \{#v2026-08-19-1\}

### Improvements

- **Rejection reason and expected action are now available as list columns.** The PA rejection reason (code and label), the expected action (code and label) and the status note can now be added to the invoice and e-documents list views and filtered on, alongside the existing columns.

### Fixes

- **The readable PDF no longer shows a delivery in the header when there is none.** When an invoice carries delivery details only on its lines (and none at header level), the readable PDF used to paint the first line's delivery in the header delivery box. The header delivery box now appears only when a header-level delivery is actually set; line-level delivery is unaffected.
- **Reprocessing an archived invoice no longer fails on a stray ampersand.** A source stored in the invoice archive that held an unescaped `&` (e.g. a company name like *Research & Industry*) failed to parse on reprocessing. The input is now repaired up front — before any input pre-transform and before parsing — so the invoice processes even when a pre-transform is configured, and its archive is rewritten clean. Well-formed sources are untouched.
- **Credit notes for prepayment (503) and self-billed factored credit notes (502) are now emitted as credit notes.** Invoice type codes `502` and `503` produced a UBL Invoice instead of a Credit Note, because the credit-note code list didn't recognize them. Both now correctly produce a Credit Note. The code list has also been moved into the framework so future additions reach every template on upgrade, without editing each template's defaults by hand. *(Requires the XSL framework redeploy.)*

## 2026.08.18.1 — 2026-08-18 \{#v2026-08-18-1\}

### New features

- **Sales order reference (BT-14) and its date on the purchase order reference.** The order reference can now also carry the sales order number and a reference date, both set in the XSL editor next to the purchase order reference. *(Requires the XSL framework redeploy.)*
- **Standard item identifier on invoice lines (BT-157).** An invoice line can now carry a standard item identifier such as a GTIN, with its scheme picked from the ISO 6523 list (e.g. `0160` for GTIN). The value comes from the source, the scheme from a dropdown — configured in the XSL editor. *(Requires the XSL framework redeploy.)*
- **Reorder invoice-type and profile rules by drag and drop.** In the UBL defaults editor, the rules that set the invoice type (380, 381…) or the profile can now be reordered by dragging them, instead of deleting and recreating them or editing the JSON. Order matters — the first matching rule wins.

### Fixes

- **Multi-line addresses print each line on its own row.** Address lines beyond the first are now separated by line breaks, so the readable PDF shows each on its own row instead of running them together on one line. *(Requires the XSL framework redeploy.)*
- **Multi-select filtering now works for any list-backed column.** Selecting several values in a list-driven filter (activity code, and any other column with a reference or custom list assigned) now matches all of them, instead of silently returning nothing. Previously only the status filter honored multiple selections.

- **Fully zero-amount invoices now validate.** An invoice whose lines are all zero now emits the mandatory VAT breakdown and keeps its lines as detail lines, so it passes the VAT-breakdown rules (BR-CO-18, BR-FREXT-S-01) instead of being rejected. Lines nested under a delivery group are now correctly accounted for by the totals and VAT logic. *(Requires the XSL framework redeploy.)*
- **Embedded PDF attachments are placed correctly when a project or contract reference is present.** An injected attachment (readable copy, RIB…) now lands in its correct position in the UBL sequence — before the project reference and the seller — instead of after it, fixing a schema-ordering rejection (`cvc-complex-type.2.4.a`) seen when the buyer, order and project references were all set.
- **Line notes keep their line breaks.** A multi-line note attached to an invoice line now keeps its line breaks through to the UBL instead of being flattened to a single line. *(Requires the XSL framework redeploy.)*
- **The readable PDF no longer shows the internal marker on a line note.** A line note carrying an internal `#CODE#` marker (e.g. `#ZZZ#`) now shows only its text on the PDF, as the document-level notes already did.

## 2026.07.24.1 — 2026-07-24 \{#v2026-07-24-1\}

### Improvements

- **The inbound PA status webhook is now documented in the API reference.** The endpoint the platform calls to push invoice status updates (`/api/webhook/{connector}/{event}`) — its URL, signature headers, expected payload and status mapping — now appears in the API reference (redoc), so it can be configured on the platform without reading the source.

### Fixes

- **JDE PDF-to-XML: a line's multi-line attachment text is kept in one field.** When converting a JDE report PDF, an attached media-object text printed over several lines is now emitted as a single field with the lines joined by line breaks — matching JDE's native XML output — instead of a separate element per line, of which the downstream transform would read only the first.
- **B2C invoices no longer carry the buyer's VAT number or registration identifier.** On a B2C (consumer) invoice the buyer VAT scheme (BT-48) and legal registration identifier (BT-47) are now omitted, even when the source data still supplies them — a private individual has neither, and emitting them made the invoice invalid. The buyer's name is kept. B2B, B2G and B2B-international invoices are unchanged, and the seller's identifiers are never affected. *(Requires the XSL framework redeploy.)*

## 2026.07.20.1 — 2026-07-20 \{#v2026-07-20-1\}

### Fixes

- **Attaching a PDF to a UBL invoice now works.** For a UBL-source template with *Attachment = attach*, the PDF is now located by the UBL input file's own name (`<name>.pdf` dropped next to `<name>.xml`) rather than an internal identifier — so it is actually embedded. Once embedded, the PDF is removed from the input folder, like the UBL file it arrived with.
- **Scheduled directory scans no longer flood the log.** A file that keeps failing (for example one whose identifier can't be parsed and stays in the folder) was written to the log in full — as raw data — on every scan. The scheduler now logs a single concise line per run.

## 2026.07.17.1 — 2026-07-17 \{#v2026-07-17-1\}

### New features

- **Connect to a platform that authenticates with an OAuth2 refresh token.** The API connector now supports the OAuth2 `refresh_token` grant, with a dedicated masked *Refresh token* field so the token is never written into the request body — for platforms (such as Yooz Rising) that issue a long-lived offline token. A new *Test authentication* button in the connector editor fetches a token and reports success or the exact error, so credentials can be verified before sending an invoice.
- **Retrieve import status in bulk for platforms without a per-invoice lookup.** The import-status check can now run in *search* mode: instead of querying one invoice at a time, it asks the platform for all flows updated since the last check (remembering that date from one run to the next) and updates the matching pending invoices by their stored platform transaction id. This is for platforms — such as Yooz Rising — that offer no per-invoice status lookup. The mode is set in *Settings → e-invoicing → Status retrieval*; the default stays per-invoice, so platforms that already work are unaffected.

### Improvements

- **Send the invoice's transaction type to platforms that require it.** When a platform expects the transaction type at submission (e.g. Yooz Rising's `processingRule`), it is now derived automatically from the invoice — B2B, B2G, B2C or B2B international — and sent, both on the initial send and on a resend.
- **Connector headers can carry the company code.** A request header can now reference the invoice's company (`{{kco}}`) — for platforms that scope requests by organisation, such as Yooz Rising's `Organization-Id`.
- **UBL invoices are read from their own template's input folder.** A UBL-source document template now scans `<input>/<template>` — the same per-template convention as XML — instead of a single shared `<input>/ubl`. This lets several UBL templates be scheduled against different folders. *(Existing installs: move UBL files from the shared folder into the template's folder.)*

### Fixes

- **A scheduled UBL scan no longer reprocesses the same file.** After the per-template input change above, a UBL file was left in its input folder once processed, so each scheduled scan picked it up again — an endless loop. A successfully processed UBL file is now removed from its input folder, matching how generated XML inputs are already consumed. Files that fail, and validation-only runs, keep the file.

## 2026.07.16.1 — 2026-07-16 \{#v2026-07-16-1\}

### Improvements

- **Existing UBL invoices are now validated and routed per document type.** When processing a UBL file directly (rather than generating it from a spool), the transaction type — B2B, B2G, B2C or B2B international — is now read from each invoice's own routing note to decide whether Schematron validation runs and whether the invoice is sent to the platform. This matches how the generation flow already behaves, so a batch mixing, say, B2G and B2C invoices is handled correctly file by file. Previously the decision was fixed per template (the default document type). UBL files that carry no routing note fall back to the default document type as before.

### Fixes

- **BIP job scanning now tracks a watermark per JDE host.** JDE job numbers (RJJOBNBR) are unique per execution host, not globally, so a single high-water mark silently skipped jobs from hosts with lower numbers once a higher-numbered host advanced it. The scan now keeps one watermark per host and only scans the hosts you configure. Set them in *Settings → Global → Batch Processing* — add each host with its starting number, or click *Retrieve last job # per host* to seed them all from the current maximum in one click; from then on they advance automatically. *(Existing installs: add your hosts once — an unlisted host is not scanned.)*

## 2026.07.15.1 — 2026-07-15 \{#v2026-07-15-1\}

### New features

- **Buyer electronic address (BT-49) configurable per transaction type.** The buyer electronic address scheme and value can now be set independently of the seller's (BT-34) and can differ by transaction type — B2B, B2G, B2C and B2B international. For each type you choose the scheme and where the value comes from: a source tag (reusing a field the template already maps, such as the buyer's contact email) with a fallback constant used when that tag is empty. This lets B2C and international invoices — which have no SIRET-based electronic address — carry an email address (scheme EM) instead, while domestic B2B/B2G invoices keep their usual routing. It is configured in *UBL Defaults → Scheme IDs*; types you don't list keep the default scheme and the current endpoint value. The *Scheme IDs* reference list also gains an Email (EM) entry. *(Requires the XSL framework redeploy.)*

## 2026.07.13.1 — 2026-07-13 \{#v2026-07-13-1\}

### New features

- **Self-billed invoices route to their own platform endpoints.** A self-billed invoice (invoice type 261, 389, 471, 473, 500, 501 or 502) is now submitted through the platform's procurement channel rather than the sales one. On the connector, a `-selfbilled` variant of an endpoint (send, import status) is used automatically for these documents and falls back to the standard endpoint when it isn't defined. The lifecycle poll can query several status endpoints, set as a comma-separated list in the e-invoicing *Lifecycle endpoints* field, so self-billed and standard invoices are both collected. The platform connection — URL and credentials — is unchanged; only the endpoints differ.
- **One status can be recognised from several source codes.** In a statuses list, a status can now carry several platform status codes in its *PA Code(s)* field, comma-separated. A single list therefore serves invoices whose statuses arrive from different sources — for example your main platform and Chorus Pro — without duplicating the list. Several source codes may map to the same internal status.

### Improvements

- **The connector editor shows the endpoints it expects.** The API connector editor now lists the known platform endpoints (send, import status, invoice statuses, their self-billed variants, directory check…), with a marker for those already configured and a one-click add for those missing, so a required endpoint is no longer easy to overlook.

### Fixes

- **Updated French CTC Schematron from AFNOR.** Corrects the charge-total reconciliation rule (*BR-FREXT-CO-12*), which mistakenly tested the allowance total instead of the charge total, and now accepts the `BY` and `SE` party-identifier scheme codes (*BR-FREXT-CL-10*). Supplied by AFNOR following our ticket.
- **Scheduled BIP batches no longer risk processing the same jobs twice.** The last-retrieved BIP job number is now recorded at the *start* of a batch, before the jobs are extracted and processed, instead of at the end. A scheduled run that starts while a previous batch is still running now sees the updated marker and picks up nothing, so the same spools are never extracted, generated or re-sent to the platform twice. A job that fails after the marker advances is not retried automatically; its spool is retained and can be resent.

## 2026.07.12.1 — 2026-07-12 \{#v2026-07-12-1\}

### New features

- **Extra buyer and seller identifiers with a scheme.** A document template can now map up to four additional identifiers for the buyer (BT-46) and the seller (BT-29), on top of the usual SIREN/SIRET/GLN — for example a customer account number allocated by the supplier's ERP. Each identifier is a source-spool field plus a scheme code chosen from the *Scheme IDs* reference list. They are configured in the new *Buyer Identifiers* / *Seller Identifiers* panels of the XSL editor, and the readable PDF shows each one labelled after its scheme (taken from the *Scheme IDs* list). *(Requires the XSL framework redeploy and the document templates upgraded.)*

### Improvements

- **The readable PDF now shows labels, not codes.** Coded fields on the generated PDF display only their human label — invoice type, profile, payment method, note categories, document references and item identifiers no longer carry the raw code (e.g. *Payment: Bank transfer* instead of *Payment: 30 — Bank transfer*, and a note reads *Payment information —* instead of *[PMD] Payment information —*). The codes remain in the UBL for machine processing.
- **Invoice status polling captures the action, rejection reason and note.** When lifecycle events are retrieved from the platform, the action code, rejection reason code and status note carried inside the event detail are now stored in their own columns — with the reason and action labels resolved from the *Rejection reason codes* / *Action codes* reference lists. Which fields to read is configurable per platform on the connector's *invoice-statuses* endpoint, so a platform returning a different shape can be mapped without a code change.

### Fixes

- **Status polling no longer re-checks the same events every run.** The "last retrieved" watermark is now written in the platform's local time. A platform that compares the retrieval filter against its local timestamps was otherwise handed a value hours in the past on each poll, so it returned the previous window again and again.
- **A line with a VAT rate but no amount no longer breaks the VAT totals.** An invoice line that carries a VAT rate but has no net amount (nothing invoiced, and no discount) is now flagged as an *information* line, so it is excluded from the VAT breakdown reconciliation. Previously a standard-rated line with a zero amount and no matching VAT breakdown was rejected (*BR-FREXT-S-01*). *(Requires the XSL framework redeploy and the document templates upgraded.)*
- **A per-line VAT exemption no longer leaks onto the other lines.** When exemption reasons are mapped per line and one line was exempt (e.g. *Not subject to VAT*, category O) while another was standard-rated, the standard-rated line wrongly inherited the first line's exemption reason code. That mismatch broke the VAT breakdown reconciliation and raised the *BR-FREXT-S-08rev* warning. Each line now uses only its own exemption reason; a line without one falls back to the reason appropriate to its VAT category (none for standard-rated), so a mixed invoice validates. A line that genuinely maps its own exemption still keeps it. *(Requires the XSL framework redeploy and the document templates upgraded.)*

## 2026.07.11.1 — 2026-07-11 \{#v2026-07-11-1\}

### New features

- **E-Documents — browse every archived document.** A new *E-Documents* page lists all documents captured in the archive, not only those that became invoices — so a spool that failed early, or a document type that never produces an invoice, is still visible. The default columns are the archive fields (document number, type, company, activity, sub-type, send-to-PA flag, customer, amount, document date, archive date, source file, PA UUID), with filters on activity, customer, source file and the usual period range. Clicking a document opens a viewer with its **archived source spool** and, when the document became an invoice, the **generated UBL** — each shown formatted and downloadable (named after the document). Columns and filters are configurable from *Settings → List Views → E-Documents*, and a matching REST endpoint (`/api/list-documents`, documented in the built-in API reference) exposes the same archive to external applications. The page follows the same company / role access rules as the invoice list; grant it to a role from *Settings → Roles*.
- **Attach a disk file whose name comes from the flow.** An additional-attachment path on a document template now accepts a single-brace `{SpoolTag}` placeholder that is resolved from a source-spool element — e.g. `%APP_HOME%/pj/{NumeroPJ_ID12}.pdf`. The file is read from disk and embedded with the chosen qualifier (PJA, RIB…), so an attachment whose file name is only known at runtime can finally be picked up. The existing `%APP_HOME%`, `%KCO%`, `{{doc}}`… placeholders are unchanged.

### Fixes

- **The document view now shows every attachment, not just the first.** When an invoice carried several embedded PDFs (e.g. a PJA plus a *bordereau* or a RIB), the merged PDF view appended only the first one. It now appends **all** embedded PDF attachments after the invoice, in order. The readable copy (LISIBLE) is skipped so the invoice isn't shown twice, and any non-PDF attachment is ignored (it can't be page-merged).
- **Line notes no longer repeat in the document notes block.** A note attached to an invoice line was shown correctly with its line but also reappeared at the end of the readable PDF (and in the invoice Notes tab) among the document-level notes. The end-of-document notes block now lists only true document-level notes; line notes stay with their line and the payment-terms note stays in the payment box.
- **Credit notes now carry their lines.** On a credit note the source amounts are negative, and the transform treated every negative-price line as a document-level allowance — so a credit note came out with *no* lines at all. Credit-note lines are now emitted as proper `cac:CreditNoteLine`, with the unit price as its absolute (positive) value and the negative amount kept on the line, matching the document totals. Regular invoices where a genuine negative line is a discount are unchanged. *(Requires the XSL framework to be re-deployed and the document templates upgraded.)*
- **Line delivery gains a 4th address line.** The line-level delivery address (EXT-FR-FE-BG-10) exposed only three address lines while the buyer and document-level delivery addresses have four; it now has a fourth, for consistency. *(Requires the XSL framework upgrade to emit it.)*
- **Credit-note type code is recorded again.** The invoice type (BT-3) was written to the log for invoices but left blank for documents issued as a true credit note, because only `cbc:InvoiceTypeCode` was read. The credit-note type (`cbc:CreditNoteTypeCode`, e.g. 381) is now read as well, so the type is stored for credit notes too.
- **A 0 % line discount no longer creates an empty allowance.** When a line's discount factor (e.g. a *Remise* percentage) is mapped but the line has no discount (factor = 0), no `cac:AllowanceCharge` is emitted anymore. Previously an allowance was produced whenever the amount field was populated — showing the net price as the allowance amount with a negative base — even though there was no actual discount. Genuine percentage discounts and amount-only allowances are unchanged. *(Requires the XSL framework upgrade.)*
- **The seller contact name (BT-41) now appears on the readable PDF.** The generated PDF read the seller's contact phone (BT-42) and email (BT-43) but skipped the contact person's name, so BT-41 never showed on the LISIBLE. It is now read from the UBL and printed in the supplier block, with a *Contact name* toggle in the PDF template's Supplier section.
- **A constant can now be concatenated with a field in a mapping.** A mapping could already use a backtick constant (`` `CONST` ``) or join two fields with ` + `, but a backtick constant couldn't be combined with a field. Concatenation now recognises backtick constants too, so mappings like `` `Ref-` + DocNumber `` or `` Amount + ` EUR` `` work. *(Requires the XSL framework redeploy.)*
- **VAT category "O" no longer carries a rate, and a zero rate formats correctly.** For the *Not subject to VAT* category (O), the invoice no longer emits a VAT rate on the line (BT-152) or in the VAT breakdown (BT-119), as required by BR-O-05 / BR-O-09 — previously a `0.00` rate was emitted and rejected. Separately, a zero rate arriving from the spool as `.00` (leading dot) is now normalised to `0.00`, fixing the BR-FR-16 / BR-FR-DEC-04 "invalid rate `.00`" rejections for the categories that legitimately carry a 0 rate (E / Z / AE …). *(Requires the XSL framework redeploy.)*

## 2026.07.09.1 — 2026-07-09 \{#v2026-07-09-1\}

### New features

- **Enrich the XML spool from a SQL or API connector before transformation.** A new *Enrichment* tab on a document template lets you fetch data that's missing from the source spool — from a SQL query or a REST endpoint — and inject it into the spool *before* it is transformed, so the fetched values can be mapped in the XSL editor like any other spool field and are archived with the source. Each rule picks a *scope* by XPath (the whole document, or a repeating group such as each invoice line), sends fields from that scope as query/endpoint parameters, and writes the returned columns/fields back as new elements — directly into the scope node, into a new group, or into an existing group. A rule can add a single flat set of fields or a repeating group (one child per returned row); rules run in order, so a later rule can use what an earlier one added, and identical lookups are cached so the connector is called once per distinct key. The enriched data is stored with the archived source (F564230), so a reprocess doesn't call the connector again. Nothing runs unless a rule is configured — existing templates are unaffected. A *Dry run* button lets you try the rules against a loaded sample spool — it calls the real connectors and shows the enriched XML, a summary and any warnings without changing anything, and the result can be downloaded (named after the sample, e.g. `26000001CG00005_enrich.xml`) to build the XSL mapping straight away.

### Fixes

- **Document VAT breakdown is aggregated per category, rate and exemption.** When several source VAT recap lines resolved to the same target VAT category — e.g. two source tax codes both mapping to *Standard rated* — the invoice emitted two `cac:TaxSubtotal` for the same category and rate, which is invalid (EN 16931 BR-S-08) and rejected by the platform. The VAT breakdown is now grouped by the resolved combination of category (BT-118), rate (BT-119) and exemption code / reason (BT-121 / BT-120): one breakdown per combination. The taxable and tax amounts are **summed from the source** (not recomputed), so a genuine accounting inconsistency still surfaces as a validation error rather than being silently corrected.

## 2026.07.08.1 — 2026-07-08 \{#v2026-07-08-1\}

### New features

- **Buyer trading name (BT-45).** The buyer's commercial / trading name can now be mapped from a source field (new *Buyer trading name* mapping in the XSL editor) and is emitted as `cac:PartyName/cbc:Name` on the customer party, in the correct schema position — mirroring the seller trading name (BT-28). Emitted only when a value is mapped.
- **Document totals gain charges, prepaid and rounding (BT-108 / BT-113 / BT-114).** The invoice totals block can now carry the sum of document-level charges (`cbc:ChargeTotalAmount`), the amount already paid (`cbc:PrepaidAmount`) and a rounding amount (`cbc:PayableRoundingAmount`), each mappable from a source field in the XSL editor (three new *Sum of charges*, *Amount already paid* and *Rounding amount* mappings) and emitted in the correct schema position. When a prepaid or rounding amount is present, the amount due (BT-115) is now computed as **total with VAT − prepaid + rounding** instead of simply the total with VAT; with neither mapped, the payable amount is unchanged.

- **Import-status polling now works with platforms that answer in XML.** An API connector endpoint gains a *Response type* setting: *JSON* (the default, unchanged) or *XML*. In XML mode the *Response field* and *Response mappings* are read as XPath expressions, so a platform that returns a UBL `ApplicationResponse` — with the status in `//cac:DocumentResponse/cac:Response/cbc:ResponseCode` — can be polled for status like any JSON platform. The common `cac` / `cbc` / `ext` prefixes are recognised; use `//*[local-name()='X']` for anything else. A companion *Status map* field on the endpoint translates the platform's own status words (e.g. `send_error`, `sent`, `processing`) to the internal *accepted / pending / rejected* outcomes, so the invoice is marked correctly instead of being optimistically treated as accepted when the returned status isn't understood. JSON platforms are untouched — leave both fields at their defaults.

### Fixes

- **Validation-error rule identifier no longer truncated.** The rule-id column on the validation-errors log (`F564236.UVY56RULE`) was 20 characters, but rule identifiers introduced with the current French CTC rule set (e.g. `BR-FR-CPRO-…`, `EXT-FR-FE-…`) can be longer and were cut off. Widened to 30 characters, in the baseline schema and via an upgrade migration (Oracle + PostgreSQL).
- **Newly added mappings now show in the XSL editor.** The editor's Buyer, Seller, Delivery, VAT and Lines sections rendered only a fixed list of fields, so a mapping added to the catalogue and to the template (e.g. the buyer trading name BT-45, or the charges / prepaid / rounding totals) was silently dropped from the panel — invisible even after an upgrade added it to the template. Each of those sections now also renders any remaining mapped field for its group, so a new mapping always appears.
- **Uploading a UBL file for direct validation now lands where the validator looks.** In *UBL (validate directly)* mode the template picker is hidden, but the upload still used the last-selected template, so the file was written to `input/<that-template>/` (or `input/` when none) while validation reads it back from `input/ubl/` — "No such file or directory". The upload now always targets the `ubl/` input directory in this mode.
- **PDF → XML with a manifest: reused JDE object IDs now resolve to the right column name.** JDE reuses an object id (the `_ID<n>` suffix) across unrelated fields — e.g. `_ID25` is a page-header label, a per-line flag *and* the order total. The converter matched manifest names by id alone and in document order, so the numeric total (`261.63`) and a text label (`Invoice`) both landed in the same `Total_Order_ID25` tag. Manifest names are now matched by id **and data type** (numeric / date / text): the numeric `Total_Order` binds to the numeric total value, a date binds to the date field, and a text label that merely shares the id falls back to its data-dictionary alias — exactly as without a manifest. Genuine multi-line fields still keep a single name. As a final safety net, if a manifest name would still produce two different values under the same tag in one section, the second falls back to its data-dictionary alias, so the output never carries a colliding tag.
- **`ubl-defaults.xsl` no longer grows without bound when legal notes are saved.** Each save of the legal-notes section re-indented the notes container by re-adding its own leading whitespace instead of replacing it — so the indentation *doubled* every save. After ~20 saves the file reached tens of megabytes (almost entirely whitespace) and could accumulate duplicate note templates. The notes are now rewritten in place with a clamped indent and duplicate templates are collapsed, so the file stays small — and an already-bloated file heals back to its normal size on the next save.
- **Company fields show again in the UBL Defaults editor.** After the recent change that lets an invoice with no company code inherit *all* seller fields (SIREN, SIRET, VAT, address…) from the default company — not only its name — the editor could no longer read those fields and displayed them blank (only the company name still appeared). The editor now reads and writes this form, so every company field is shown and saved correctly. Configurations still using the previous form are read too, and are migrated to the fallback form on the next save.

## 2026.07.05.1 — 2026-07-05 \{#v2026-07-05-1\}

### New features

- **Self-billed invoices assign the parties correctly.** For self-billed document types (389, 261, 471, 473, 500, 501, 502) the company running NomaUBL is the *buyer*, not the seller. You now map the parties as for a normal invoice (your company as supplier); when the type is self-billed the two parties are swapped at emit, so your company lands in the buyer role — complete with SIREN/VAT/SIRET/electronic address from the company registry — and the other party in the seller role, with the payment beneficiary set to the seller. Previously the seller inherited your company's address and identity for any un-mapped field, and the buyer was left without VAT/SIREN. Deployed templates pick up the change by re-running the upgrade.
- **Attach the generated PDF as a regular attachment (PJA), not only as a LISIBLE.** The Attachment setting gains a *generate* mode that renders the invoice PDF with the pdf-template designer and attaches it as a PJA (`cac:AdditionalDocumentReference`) instead of the readable LISIBLE copy. Use it when the designed PDF isn't a compliant French readable invoice: turn LISIBLE off and attach the PDF as a PJA instead. LISIBLE, `create` (RTF/BIPublisher) and `attach` (existing PDF from the input directory) are unchanged.
- **Preceding-invoice references, extended.** An invoice can reference several prior invoices (BG-3, 0..n) via a new *Preceding Invoices — repeating* mapping in the XSL editor (one `cac:BillingReference` per occurrence, with an optional issue date), and an invoice line can carry its own preceding-invoice reference (EXT-FR-FE-136) — both in the correct schema position.
- **VAT exemption reason mappable from the spool (BT-121 / BT-120), at document and line level.** The exemption reason code and text can now be mapped from a source field — per VAT breakdown and per line — instead of only a fixed per-category default, as required for exempt / reverse-charge / export / intra-EU invoices. A new *Source → VATEX exemption code* mapping in UBL Defaults also normalises a raw spool code to an allowed VATEX code (unmapped codes pass through, a blank falls back to the per-category default).
- **Line VAT category code (BT-151) mappable from the spool**, resolved through the same category mapping as the document BT-118 (previously only the line VAT rate BT-152 was settable). A line with no VAT of its own inherits the document VAT (line → document → default).
- **Readable PDF (LISIBLE) now carries all of the invoice's data.** Per the French rule that the readable copy must contain everything in the structured invoice, the PDF now renders many previously-missing fields — preceding-invoice reference(s) (BT-25/BT-26), invoice period (BT-73/BT-74), VAT point date (BT-7), project reference (BT-11), line preceding-invoice reference (EXT-FR-FE-136) and line VAT exemption reason (EXT-FR-FE-178/179), actual delivery date (BT-72), extra payment details (BT-83/BT-85/BT-89), prepaid (BT-113) and rounding (BT-114), foreign-currency VAT (BT-6/BT-111), and party electronic addresses and identifiers (BT-28/BT-29/BT-32/BT-34/BT-46/BT-49). Each is toggleable in the PDF template.

### Updates

- **French CTC validation rules updated to FNFE V1.4.0 (XP Z12-012, 30 June 2026).** The Flux 2 and EXTENDED-CTC-FR UBL schematrons and the EN 16931 code lists are refreshed to the 30 June 2026 publication; among other things it corrects the XPath for the line preceding-invoice reference (EXT-FR-FE-136) and adds `RECAPITULATIF_COTRAITANCE` to the accepted attachment types. The standard rules become mandatory on issuance from 1 September 2026.
- **The `UBL-CR-001` warning ("a UBL invoice should not include extensions") is no longer reported** — it fired on the `ext:UBLExtensions` custom fields NomaUBL emits by design. Filtered when validation results are collected; the standard schematron is left untouched, so an update won't reintroduce it.
- **E-reporting declarations now carry the VAT rate and exemption details.** Each VAT breakdown in the generated e-reporting file now includes the VAT rate (TT-57), the exemption reason (TT-58) and the exemption reason code (TT-59), grouped under the VAT category — they were previously missing.
- **Searchable dropdowns size to their content.** Dropdown lists (VAT exemption reasons, note types, document types and every other searchable picker) now widen to fit the longest option instead of being clipped to the field's width, capped to the screen edge so they never run off-screen.
- **Document reference type list completed (UNTDID 1153 / BT-128-1).** The document-reference code picker now offers the full UNTDID 1153 code list (818 codes) with French and English labels, instead of a small curated subset. Existing deployments pick up the new codes through the config upgrade.

### Fixes

- **AUTO document-type resolution now reads the mapping from UBL Defaults.** In AUTO mode the *source → document-type* mapping (e.g. `C` → `B2C`) set once in UBL Defaults was ignored: the resolver only scanned each document template's own XSL, not the shared `ubl-defaults.xsl` it imports, so the raw spool code passed through untranslated and the per-document-type behaviour (Schematron on/off, send-to-PA, processing mode) fell back to the default row. It now follows the `xsl:import` chain and reads the mapping wherever `resolve-document-type` is defined, so the document type resolves correctly with no per-template duplication.
- **Preceding-invoice reference no longer breaks the schema.** `cac:OrderReference` now correctly precedes `cac:BillingReference` (`InvoicePeriod → OrderReference → BillingReference`); previously, when both a purchase-order reference (BT-13) and a preceding-invoice reference (BT-25/BT-26) were present they were emitted in the wrong order and the UBL schema rejected it (`cvc-complex-type.2.4.a`). Deployed templates pick up the fix by re-running the upgrade.
- **Editing an invoice in the manual editor no longer drops data it can't display.** Any UBL element the editor has no field for — e.g. the preceding-invoice reference (BT-25/BT-26), line preceding-invoice reference (EXT-FR-FE-136), VAT accounting currency (BT-6), VAT point date (BT-7), rounding (BT-114) or payment mandate/RUM (BT-89) — is now preserved on save instead of being lost, re-inserted at the correct schema position.
- **Manual editor: VAT exemption reason is kept, and can be set per line.** A VAT breakdown carrying only an exemption reason text (BT-120) with no code (e.g. a multi-vendor routing token) was dropped when the invoice was opened in the manual editor — the field showed empty. It's now read back and preserved on save. The line editor also gained a VAT exemption field (code + reason, EXT-FR-FE-179/178), so exemption can be set per line, not only per VAT breakdown.
- **Manually-created / template-less invoices are now fully handled.** The e-invoicing settings editor gained a *Manual / template-less invoice defaults* section — activity (FEAA10, mandatory for the F564230 log row), type, LISIBLE on/off, PDF template (built-in or any custom one) and locale — applied when an invoice has no document template. Previously the mandatory activité had no source on the manual path so saving failed, and no readable PDF (LISIBLE) was produced.
- **VAT exemption reason: both the code and the full label are now stored.** The invoice-log tables kept a single, short exemption column, so an exempt / reverse-charge invoice (e.g. multi-vendor) whose reason text was long failed the write with *value too long*. The invoice lines and VAT summary now keep the exemption **code** (BT-121 / line EXT-FR-FE-179) and its **reason text** (BT-120 / line EXT-FR-FE-178) in two separate columns, so both are available for the readable PDF and the e-reporting declaration. The invoice detail's VAT summary and invoice lines now show the code with its full reason on a second line.
- **Path placeholders now resolve when uploading and processing a file.** Two issues: a UBL upload built the destination path in the browser and left `%APP_HOME%` / `%ENV%` literal; and the LISIBLE / attachment output path expanded `%PROCESS_HOME%` *after* `%APP_HOME%` / `%ENV%` (so the ones nested inside `%PROCESS_HOME%` came back unresolved) and never expanded `%FILE_NAME%`. Both wrote files to bogus `%APP_HOME%/…` folders. Uploads now go through the server endpoint, and the output-path resolver expands `%PROCESS_HOME%` (with its nested `%APP_HOME%` / `%ENV%`), `%TEMPLATE%` and `%FILE_NAME%` correctly.

## 2026.07.03.1 — 2026-07-03 \{#v2026-07-03-1\}

### New features

- **Embed a spool attachment in the invoice.** A document already carried as base64 in the source spool can now be attached to the UBL invoice by mapping it in the XSL editor. A new *Embedded Attachments* section maps the base64 field, a filename (literal or a `{Field}` / `{Group/Field}` placeholder, e.g. `{DocNumber}.pdf`), the MIME type, and a qualifier chosen from the platform's reference list (PJA, RIB, BON_LIVRAISON…) into a `cac:AdditionalDocumentReference` / `EmbeddedDocumentBinaryObject` (BT-125) — up to four per invoice. It lands in the correct schema position and sits alongside the existing attachments (external files, generated readable PDF), all kept together. Until now attachments could only come from files on disk or the generated PDF, not from a base64 field inside the spool.

## 2026.07.02.1 — 2026-07-02 \{#v2026-07-02-1\}

### Improvements

- **Constant values in field mappings.** A mapped value wrapped in backticks — e.g. `` `EDI` `` — is emitted as a fixed constant instead of being read from the source. It works for custom extension fields, notes and item properties, and is handy for platform-specific values that never change.

### Fixes

- **BIP jobs in both completed states are collected.** The scan and extract queries now match job status `D` and `FD` (previously `D` only).
- **BIP language filter corrected.** It was applied to the input-XML query using a column that only exists on the PDF output table, which broke input extraction; the filter now sits on the output query, where that column lives.
- **Scheduled BIP scan honours the lookback floor.** A web-triggered scan now applies the `bipLookbackDays` Global setting, like the command-line scan already did.
- **BIP submit-date window fixed.** The date floor now filters the real submit-date column as a window up to today, so jobs submitted today are included and out-of-window jobs (whose numbers can be higher) are excluded.
- **BIP post-generation no longer errors on the job key.** The job number was mis-read from the file base name, so the JDE cleanup step failed with a number-format error; it now runs.

## 2026.06.26.1 — 2026-06-26 \{#v2026-06-26-1\}

### Fixes

- **Custom extension fields validate with more than one field.** UBL's `ext:ExtensionContent` admits a single child element, so each configured field is emitted in its own `ext:UBLExtension`/`ext:ExtensionContent` block — as a plain unprefixed element in the document's own namespace (no `xmlns`), the structure certified platforms accept.

## 2026.06.25.4 — 2026-06-25 \{#v2026-06-25-4\}

### Improvements

- **Upgrade flags templates that need a manual fix.** When a customer-customized template (e.g. a forked `ubl:supplier-party` in `ubl-defaults.xsl`) is preserved during an upgrade but the framework has since added a parameter it doesn't declare, the upgrade report now lists it under "Manual fix required" with the exact `<xsl:param>` to add — instead of compiling fine and then failing at invoice generation with a cryptic `XTSE0680` error.
- **Compare a file with its upstream version.** In File Versions, a file the upgrade preserved now shows an *upstream* row — the shipped version saved as `<name>.upstream`. Compare your live file against it to see exactly what the new framework version changed and merge it by hand.

## 2026.06.25.3 — 2026-06-25 \{#v2026-06-25-3\}

### New features

- **Custom extension fields (UBLExtensions).** A new *Custom Extension Fields* section in the XSL editor maps up to eight source values into a UBL `ext:UBLExtensions` block on the invoice — for data a trading partner needs that has no standard EN 16931 home (routing method, delivery copy address, partner identifiers…). Each field has an element name, a source path or `{template}` value, and the same optional emit conditions as item properties. The block is written as the first element of the invoice, as the UBL schema requires, and is produced only when at least one field resolves. Empty by default, so existing invoices are unchanged. Data placed here sits outside the EN 16931 model — prefer the standard field when one exists (BT-19 accounting reference, BT-10 buyer reference), and confirm with the receiving platform that it reads the extension.

## 2026.06.25.2 — 2026-06-25 \{#v2026-06-25-2\}

### New features

- **Trim trailing zeros in the PDF.** A new *Trim zeros* switch in the PDF template builder drops trailing zero decimals from amounts, unit prices and quantities — a whole amount prints as `23` instead of `23.00`, and a `23.0000` unit price as `23`. Off by default, which keeps the fixed two-decimal amount and four-decimal price display. Set per template, it applies to the line table, the totals box and both the readable and on-screen PDFs.

## 2026.06.25.1 — 2026-06-25 \{#v2026-06-25-1\}

### New features

- **Country of origin on invoice lines (BT-159).** The invoice editor carries a country-of-origin field per line, next to the classification code. The ISO code is written to the UBL, while the invoice detail view and every PDF — preview, batch and notification — show the country's full name resolved from the shared countries list. A toggle in the PDF line layout controls whether it prints.
- **Classification scheme version on lines (BT-158-2).** A line can now record the version of its classification scheme alongside the list identifier; it appears in brackets after the list ID wherever the classification is shown.
- **Seller's item code in the PDF (BT-155).** The seller's article code now prints in the per-line detail, between the buyer reference and the standard identifier, with its own show/hide toggle.

### Improvements

- **Buyer SIREN recovered from the VAT number.** When a customer record carries no SIREN but does carry a French VAT identifier, the SIREN is derived from it so the buyer's legal identifier and electronic address are still populated.
- **Country of origin resolved from the shared reference list.** The source country value is now resolved against the canonical countries list when the invoice is produced, instead of a copy of the list being baked into each deployment. Correcting a label in the list takes effect everywhere with no re-save.
- **Cleaner addresses in the PDF.** Seller, customer, agent and delivery addresses are built line by line, so a party whose address starts on the second street line no longer prints a leading blank line. The delivery address also shows its additional street line.
- **Smoother framework upgrades.** Before importing new functions, the upgrade aligns each deployment's stylesheet header with the shipped language version and namespaces, so templates that rely on newly added framework features compile without manual edits.

### Fixes

- **No more empty address blocks on invoice lines.** A line that only carries a delivery date no longer emits an empty location or country element, and line addresses no longer fall back to a default country that doesn't belong there.
- **Delivery heading no longer repeats.** In the PDF, a line with no delivery group no longer clears the breadcrumb and makes the next line that does carry one re-print the delivery heading.
- **Multi-row notes rebuilt into a single paragraph.** A note split across several source rows can be collected back into one paragraph instead of producing a separate note per row.

## 2026.06.23.1 — 2026-06-23 \{#v2026-06-23-1\}

### New features

- **Country of origin and commodity classification on invoice lines (BT-158 / BT-159).** Two new fields in the Invoice Lines section of the XSL editor map the per-line source path. A *Country & Classification* tab in UBL Defaults sets the source format — ISO code, French description or English description — and the framework resolves the value against the canonical countries list at save time. No parallel mapping table to maintain: if a label is wrong, edit it once in the country list. Classification code, scheme listID and version defaults fall back when the per-line path is empty.
- **Allowance and charge reason defaults (BR-42 / BR-43).** New *Allowances / Charges* tab in UBL Defaults sets a fallback reason text and reason code per direction. ChargeIndicator picks the pair, so a single configuration covers both allowance and charge cases.
- **Line allowance derived from a percentage alone.** When the source carries only the percentage, the framework derives both amount and base from the line net amount. Mixed combinations are also covered: percentage + base derives the amount, percentage + amount derives the base. JDE's trailing-sign convention (`25.00-`) is normalised automatically.
- **Group-less line allowance mode.** When the allowance fields sit directly on the invoice line with no wrapper element, point the AC item TAG at `.` (or leave it empty) and the framework iterates the line itself.
- **Seller's item identification emitted (BT-155).** The TAG was declared but never reached the output. The framework now emits `cac:SellersItemIdentification/cbc:ID` between item name and country of origin, per the UBL 2.1 sequence.

### Improvements

- **Upgrade propagates new framework symbols into deployed templates.** Two new passes during upgrade close the migration gap that used to require hand-editing every customer template after every release. First, the deployment's defaults file gets any new variables, functions or templates the shipped reference adds — operator-configured values stay untouched. Second, each customer per-document template has legacy duplicates of those same names stripped from its override block so the imported (current) version wins under XSL precedence. Re-running the upgrade now fixes templates that previously failed to compile because the framework body started calling new symbols or new template parameters.
- **Multi-VAT footer wrapped per rate.** The PDF-to-XML converter now opens a fresh wrapper section for each VAT-rate footer, so an invoice with multiple rates produces one block per rate instead of a flat run of fields. Single-rate invoices still produce one block.

### Fixes

- **Invoice lines no longer dropped after page breaks (PDF-to-XML).** JDE emits the delivery preamble once per BL block; continuation pages stream more line rows without a fresh preamble. The converter used to release the delivery wrapper on every page-header flush, so continuation rows fell onto a flat parent the UBL XSL skipped. The wrapper is now carried across page breaks and only released by the totals or VAT footer.
- **PDF amounts with ambiguous separators (`1.682.28`).** When the same character serves as both thousands and decimal separator — or after the French comma-to-dot pass turns `1,682.28` into `1.682.28` — the value now collapses to `1682.28`. The last `.` is treated as the decimal, anything earlier is dropped.
- **Local Schematron rule BR-NOMAUBL-01 retired.** The credit-note preceding-invoice condition is now enforced by `BR-FR-CO-05` in the 2026-04-30 Flux2 v1.3.1 pack, so the local duplicate is gone. The file stays in place as scaffolding for future house rules.

## 2026.06.22.5 — 2026-06-22 \{#v2026-06-22-5\}

### New features

- **Single sign-on via OIDC.** *Auth Mode* on the Global template
  switches the login screen between `internal`, `oidc` (SSO only)
  and `both` (SSO button above the local form). The new *oidc*
  system template holds the IdP settings (issuer URL, client
  ID/secret, redirect URI, scopes, claim mapping, auto-provisioning
  with a default role) and is created automatically on fresh
  installs and upgrades — or in one click from the *+ Add OIDC*
  button in the Configuration Manager header. Sign-in is keyed by
  email: an *Allowed email domains* allow-list restricts SSO to one
  or more tenants, and a *Require Google Workspace domain* field
  enforces the `hd` claim so a personal Gmail can't slip in with
  the same address. Auto-provisioned accounts get a short JDE-style
  username derived from the email's local-part. Sessions minted
  through OIDC lock down the Profile modal — *Security* tab and
  identity fields are read-only since password rotation happens at
  the IdP. Roles, grants and row-filters stay managed in NomaUBL —
  the IdP only verifies identity.

## 2026.06.21.5 — 2026-06-21 \{#v2026-06-21-5\}

### Fixes

- **Daily invoice volume chart legible at every period.** Bars are
  now clamped between 3 and 36 px so 7-day periods stop rendering
  giant slabs and long periods stop rendering slivers; date labels
  are HTML, so they stay sharp at any period instead of squishing
  into illegible dashes when the SVG is stretched.

## 2026.06.21.4 — 2026-06-21 \{#v2026-06-21-4\}

### Fixes

- **View-only roles can read invoices again.** The detail modal
  uses the UBL XML endpoint to render Parties / Invoice Lines /
  TVA Recap / Notes; gating it by `invoice.download` was hiding
  every tab from any role that didn't have the download action.
  The endpoint is now read-open (still row-filter + visibility
  gated) and only the explicit *Download UBL* button stays gated
  by `invoice.download`.

## 2026.06.21.3 — 2026-06-21 \{#v2026-06-21-3\}

### New features

- **New `invoice.create` action permission.** The *New invoice*
  quick action on the dashboard is now gated by its own action
  grant — a role without `invoice.create` no longer sees the button
  and the underlying endpoint refuses the call.

### Fixes

- **Password-reset table now appears in Settings → db-nomaubl.**
  The Auth section gains an *Auth · Password resets* field
  (default `F564255`) so the Validate schema check stops reporting
  it as a missing table.

## 2026.06.21.2 — 2026-06-21 \{#v2026-06-21-2\}

### New features

- **Role-based dashboard card visibility.** Each dashboard widget
  is now an individual permission. Settings → Roles → Access has a
  *Dashboard cards* checklist below Allowed Pages — empty list shows
  every card (existing behaviour), populated list is a strict
  whitelist. Hidden cards are skipped server-side, so their SQL
  never runs and their data never reaches the wire.

- **Daily invoice volume — stacked bars by status.** The single
  line chart is replaced by a per-day stacked bar split into
  Approved / In flight / Errors-IT / Errors-Business. Hover any
  day for a per-bucket count tooltip.

### Fixes

- **Dashboard PA round-trip card no longer crashes for roles with
  a row-filter on a header column** (e.g. customer name). The
  card's lifecycle-only SQL now gates eligible rows through an
  `EXISTS` against the header table instead of splicing the
  row-filter clause into a query that didn't know about it.

## 2026.06.21.1 — 2026-06-21 \{#v2026-06-21-1\}

### New features

- **Self-service password reset.** *Forgot password?* link on the
  login screen opens a dialog asking for both username and email; if
  they match an active account, the user gets a one-shot link valid
  60 minutes that lands on a new page to choose a new password.
  Requires SMTP configured in the `global` template.

## 2026.06.21 — 2026-06-21 \{#v2026-06-21\}

### New features

- **Role-level row filters.** A role can now be restricted to a
  specific subset of invoices (and processing-log / integration-error
  / e-reporting rows) by picking a column and one or more values
  in **Settings → Roles → Data scope**. The typical use case is an
  external-customer role that should only see invoices issued to its
  own alpha key (UHALKY) — the row filter applies to the list views,
  the dashboard, every per-row endpoint (lifecycle, lines, XML
  download, PDF render, status push, delete, resend, email), and
  the generated PDF byte stream. Forbidden rows return the same
  "not found" shape the UI shows for genuinely missing data, so
  the response can't be used to probe for invoices a role shouldn't
  know exist. Multiple filters on the same column combine as OR;
  filters on different columns combine as AND, side-by-side with
  the existing Companies grant.

- **Granular action permissions.** The old all-or-nothing read-only
  flag is replaced by a per-action whitelist under **Settings →
  Roles → Actions**. Invoices, E-Reporting and Integration ops are
  grouped by view; each button can be allowed or blocked
  independently — edit, delete, resend, push status (with separate
  PA and DB sub-permissions for the Set Status modal's two tabs),
  validate UBL, download UBL, preset actions, custom actions, email
  PDF, generate / resend e-reporting batches, and trigger batch
  integration jobs (Fetch Received / Import Statuses / Retrieve
  Statuses). Existing roles keep their behaviour: a role with no
  whitelist set continues to allow every action, and turning the
  whitelist on pre-populates with everything so nothing changes
  until the operator explicitly removes a check.

- **Roles editor reorganised into purpose-built tabs.** The single
  Permissions panel now splits into **Access** (pages + features),
  **Actions** (the new whitelist), **Data scope** (companies + row
  filters) and **Members**. The role name and description sit above
  the tab bar so they stay visible from any tab, and Save / Cancel
  render on every editing tab.

- **API Reference is its own page grant.** The sidebar link to
  `/api/docs` no longer piggy-backs on the Status Reference grant,
  so a role can be given browser access to the app without exposing
  the raw API contract — useful when handing an external user a
  log-in that should not see the endpoint catalog. Fresh admin
  roles get the new `apireference` page automatically; existing
  admins pick it up on the next init.

### Fixes

- **"Uncheck all" in the role Actions tab now actually unchecks
  every action.** Previously the dual meaning of an empty action
  list (legacy "all allowed" vs. explicit "none allowed") meant
  clicking the button reverted the role to all-allowed and silently
  re-checked everything. The whitelist mode is now a dedicated
  toggle so the visible checkbox state always matches what gets
  saved.

### New features

- **`fetch-received-list` and `fetch-received` shipped in the
  default `pa-default` api-connector.** Fresh installs of the
  bundled connector now expose the two inbound endpoints
  alongside the existing six outbound ones, with sensible URL
  skeletons (`/api/v1/sale/received-invoices?since={{since}}`
  and `/api/v1/sale/received-invoices/{{uuid}}`). The actual
  paths still depend on each PA — the operator confirms the
  URL once and the resolver finds the endpoints by name
  immediately. **Existing installs** are not auto-migrated:
  `ConfigMerger` skips customer-owned api-connectors as a whole
  to preserve URL / auth edits, so operators upgrading need to
  add the two endpoint rows manually via the Endpoints "+ Add
  endpoint" button (copy the names + URL skeletons above).

- **Seller electronic address (BT-34) is now configurable.** Some
  customers route their invoices on a Peppol / e-invoicing
  identifier that is not their SIREN. The Supplier Companies
  panel in UBL Defaults gained a dedicated BT-34 field per
  company, and the XSL editor gained a `TAG_SUPPLIER_ENDPOINT`
  override for per-document mapping. Resolution order at
  emission time is: per-document TAG → UBL Defaults supplier
  endpoint → SIREN. Installs that don't set anything keep the
  current behaviour (SIREN is emitted as endpoint).

- **Per-document-type Schematron toggle.** The Document Types
  editor gained a Schematron checkbox alongside Send to PA /
  Keep UBL / Keep PDF. When off for a code, the EN 16931 /
  CTC-FR Schematron pass is skipped for invoices resolving to
  that type and no rows land in `F564236`. Shipped defaults
  enable validation for `B2B` and `B2G` (CTC-FR scope) and
  disable it for `B2BINT`, `B2C`, `OUTOFSCOPE`, `ARCHIVEONLY`,
  `DOCUMENT` (out of scope — French rules misfire on consumer
  transactions and foreign buyers). Customers can flip the flag
  per code as needed. Existing 7-field document-types rows fall
  back to the same per-code default so upgrades pick sensible
  values without manual migration.

- **UBL-source pipeline reads `document-types` for sendToPA +
  validate.** Invoices uploaded as UBL (Process Document UI,
  receive flow, fetch-received) now resolve their doc-type code
  from the doc-template's `processingType.default`, look it up
  in `document-types`, and let the row drive both the
  Schematron gate and the sendToPA fallback. Explicit caller
  overrides (UI / CLI `sendToPA=Y/N`) still win. One INFO line
  per call shows which row drove the decision, mirroring
  `AUTO_RESOLVE` in the XML pipeline.

## 2026.06.17 — 2026-06-17 \{#v2026-06-17\}

### Fixes

- **Notification PDFs now use the configured document template.**
  PDFs attached to outbound notifications and email
  notifications were always rendered with the bundled default
  layout, regardless of the per-document `pdfTemplate` configured
  on the doc-template (`invoices`, `credit_notes`, …). The
  notification dispatcher now resolves the template stored on the
  invoice and applies it to the attached PDF, matching how the
  Process Document UI renders it. Installs that never set a
  per-document template keep the existing rendering.

- **Line allowance amounts with a leading-dot input no longer
  fail BR-DEC-24.** JDE fields delivered as `.4700` (no integer
  part) were emitted into the UBL line allowance amount (BT-136)
  as `0.4700` — four decimals, fatal under the French e-invoicing
  Schematron rule BR-DEC-24 ("at most 2 decimals"). The amount
  normalisation function now applies the 2-decimal cap to
  leading-dot values: `.4700` becomes `0.47`. Same fix in the
  6-decimal price helper for consistency.

- **Processing Log grouped view shows every job in the loaded
  window.** Long-running batches (one START → thousands of
  intermediate events → one END) were rendering as a single
  "? → END" row when the START fell off the server slice. Three
  things were stacked against this view: the server silently
  capped responses at 500 events, the client sent only 5,000 even
  when more were available, and the grouper emitted one orphan
  row per intermediate event when no matching START was on the
  page. All three are fixed — server cap raised to 200,000,
  grouped-mode client request raised to 100,000, and dangling
  intermediates now collapse into a single per-job row carrying
  every step.

### New features

- **Server-side pagination on the Processing Log flat view.** The
  flat (non-grouped) Processing Log now paginates against the
  backend instead of capping at the loaded slice. Operators with
  long histories can walk through every event without re-running
  filters. Grouped view keeps its single-window load (capped at
  100,000 events) because jobs are stitched together client-side.

- **Pagination footer on the grouped Processing Log.** The
  grouped jobs list gained a sticky footer with page size
  selector (25 / 50 / 100 / 200), first / previous / next / last
  controls and current-position indicator. Page size persists
  across reloads.

### Improvements

- **Document-template lists are now sorted alphabetically.** Every
  place a list of document templates appears in the UI — the
  Documents editor sidebar, the template picker dropdown used by
  Process Document / UBL Validation / Extract from BIP, the
  Global editor's per-company override picker, the Fetch
  Documents editor's report rows, and the XSL editor's connector
  sample modal — now lists the templates in alphabetical order.
  Previously they followed the order they were saved in the
  config file, which became unscannable as templates were added.

- **Configuration diagnostics for AUTO mode.** Processing in AUTO
  mode now writes two INFO log lines per processed document
  showing the resolved processing type code, the mapping table
  used, and the resulting effective mode (UBL / BURST / SINGLE /
  BOTH). Makes it possible to diagnose "AUTO ran the wrong mode"
  cases from the Processing Log in one or two reads instead of
  guessing at what the customer's configuration produced.

## 2026.06.16 — 2026-06-16 \{#v2026-06-16\}

### Fixes

- **Actionable error when a BI Publisher RTF subtemplate is
  missing.** The PDF generation path used to log a raw
  `ERROR RUN PDF java.util.EmptyStackException` when XDO's RTF
  parser hit an unresolvable IMPORT — almost always a
  subtemplate file (`sb_*_header.rtf`, `_footer.rtf`,
  `_detailslivre.rtf`, `_lettre_sub.rtf`, …) missing from the
  customer's environment, or an OS-specific path-separator
  mismatch. The PDF path now catches the underlying runtime
  exception and prepends a one-line hint telling the operator
  to verify IMPORT paths in the main RTF and confirm every
  referenced subtemplate exists on the host. Applies to both
  the SINGLE-mode shortcut and the standard processing path.

### New features

- **Starter manifest generator for the PDF → XML adapter.** New
  CLI mode `-pdfManifest <input.pdf> <output.manifest.xml>` (also
  `nomaubl.sh pdf-manifest` / `nomaubl.cmd pdf-manifest`)
  analyses the PDF and emits a JDE-shape manifest XML, for the
  case where the customer has no native JDE XML sample of the
  same R-program to feed `-pdf2xml`. Inferred element names use
  the printed RC label text where available and the OWObject DD
  alias as fallback; the customer edits the file to give
  meaningful names, then reuses it as the 3rd argument of
  `-pdf2xml`. The root element is derived from the PDF filename
  (typical JDE spool convention) and multi-line text fields keep
  a single element name across all their lines via a sticky
  cache.

### Fixes

- **PDF → XML adapter now groups invoices in batch PDFs.** When a
  single JDE PDF carries N invoices (batch printing), the
  converter previously collapsed everything into one
  `<On_Payment_Terms_S3>` wrapper. It now closes the current
  wrapper and opens a new one when the next SI=3 page-header
  stream appears after a tax-summary section (SI=7), so each
  invoice in the batch is its own addressable XML block. SI=5
  per-page running totals no longer trigger a boundary, fixing
  the multi-page-invoice split. Verified on a 13,920-page PDF
  carrying 2,132 invoices: one wrapper per invoice, line items
  and totals all contained.

---

## 2026.06.15 — 2026-06-15 \{#v2026-06-15\}

### New features

- **UBL reference filled in.** The UBL field reference page
  gained 37 entries covering every Business Group and Business
  Term referenced by the extended Schematron (BR-FR / CTC-FR
  1.3.1) and exposed in the XSL editor — BG-3 through BG-32
  (preceding invoice, postal address groups, invoicing period,
  delivery address, payment instructions sub-groups, document
  and line allowances/charges, VAT breakdown, invoice line,
  line period, line allowances/charges, item attributes), plus
  the BTs they wrap (BT-6 VAT accounting currency, BT-7 tax
  point date, BT-25/26 preceding invoice ref + date, BT-32
  seller tax registration id, BT-54 buyer country subdivision,
  BT-56 buyer contact, BT-71 deliver-to location id, BT-79
  deliver-to country subdivision, BT-87 card primary account
  number, BT-111 VAT total in accounting currency, BT-130
  invoiced quantity unit code, BT-142/145 line charge base
  amount + reason code, BT-165 deliver-to address line 3).
  Coverage now matches the field set the editor and the
  validator can produce or check.
- **JDE PDF → XML adapter.** New CLI mode
  `-pdf2xml <input.pdf> <output.xml> [<manifest.xml>]` (also
  exposed as `nomaubl.sh pdf2xml` / `nomaubl.cmd pdf2xml`)
  extracts a JDE EnterpriseOne report PDF into the same XML
  shape JDE produces natively when XML output is enabled. Lets
  customers keep their JDE in PDF-output mode and still feed the
  existing XML → XSL → UBL pipeline unchanged. Requires the JDE
  INI flag that disables PDFlib stream compression (Oracle's
  "third-party tag readers" option) so the OWObject metadata
  survives. Optional manifest (any JDE-native XML sample of the
  same R-program version) makes the output byte-identical to
  JDE's native XML; without a manifest, the OWObject DD alias is
  used as the element prefix. The universal `_ID<oi>` suffix is
  the contract in either mode, so XSLs that key on the OI suffix
  work without the manifest.

---

## 2026.06.14 — 2026-06-14 \{#v2026-06-14\}

### New features

- **Customer order grouping on lines (BT-132).** Lines now stack
  a third group band below delivery and document reference,
  showing the referenced customer order ID. Visible in the
  invoice preview, in the default PDF template, and configurable
  per template from the Visual Builder (*Group by customer
  order*). Reset rules mirror the existing bands: a new delivery
  re-prints both inner breadcrumbs, a new document reference
  re-prints the customer-order band.
- **Customer order in the line editor.** The invoice line builder
  now exposes a *Customer order* quick-add alongside *Note* and
  *Doc Ref*, with a single free-text input under the line
  References block.
- **XSL editor: customer order field on lines.** The XSL editor
  shows the new BT-132 mapping slot next to BT-131 in the line
  fields list, so customers can point it at their source XML
  path without hand-editing the template.

### Framework

- **Parent-axis (`..`) in XSL TAG paths.** The framework path
  resolver now understands `..` as a path segment, so a per-line
  field that lives as a sibling of the line element can be
  reached with `../FIELD` (or `../../FIELD/Sub`). Unblocks
  source XMLs that group line items under a parent element
  alongside line-level references; falls back transparently
  when no `..` is present.
- **Note position fix on invoice lines.** `cbc:Note` (BT-127) is
  now emitted before `cbc:InvoicedQuantity` to match the UBL
  2.1 line schema sequence. Dormant until a line note slot is
  filled, but trips schema validation as soon as one is — now
  fixed for everyone.

### Debug toggle on api-connector resources

- A new *Debug* switch on the Connection tab makes every API
  call print a single-line request + response trace (URL, HTTP
  status, body preview) to stderr. Use it while wiring a new
  platform to verify URL substitution, query parameters and
  response shape without asking us for a custom build; turn off
  once the connector is stable. The previous ad-hoc traces in
  import-status and invoice-statuses have been removed — the
  toggle covers all endpoints uniformly.

---

## 2026.06.13 — 2026-06-13 \{#v2026-06-13\}

### New features

- **UBL-source pipeline writes F564230.** Direct UBL processing
  now inserts the same `tableLog` row the XML pipeline produces,
  with values pulled from UBL XPath (BT-47 buyer SIREN → FEALKY,
  BT-115 PayableAmount → FEAEXP, BT-2 IssueDate → FEIVD, BT-9
  DueDate → FEARDU). Previously the row was skipped, so the PA
  send's `updatePATransactionId` UPDATE hit zero rows, FEUKIDSZ
  stayed empty and fetch-import had nothing to poll. Replace mode
  works the same as the XML path: existing row is UPDATEd (not
  duplicated), non-replace mode skips with the standard
  "already processed" warning.
- **Activity / Type visible on UBL document templates.** The
  XML-source document editor exposes `activite` / `typePiece` as
  XPath extractions; the UBL editor now exposes them as plain
  text inputs (under a new *Document Identification* group at the
  top of the UBL branch). Both fields are mandatory for the new
  F564230 insert step above.
- **PA resend reuses multipart endpoints.** The connector
  framework's multipart body template (`uploadedFile=@{{filePath}}`)
  needs a real file on disk — the initial send hands over the
  input path, but the resend used to only set `{{content}}`
  (base64 from the DB blob), which broke multipart PAs. The
  resend path now writes the blob to a temp file and exposes
  `{{filePath}}` and `{{docName}}` (sanitized as
  `<doc>_<dct>_<kco>`) so the same connector config works for
  initial send AND resend. Cleanup is automatic.
- **Esker (and similar) supported via api-connector config.**
  A working `pa-default` configuration for Esker is documented
  in the connector model:
  `endpoint.1` posts the UBL bytes via `/api/v1/fileContent`
  (JSON with base64 + `decode=b64` — no temp file needed),
  `endpoint.2` (mapped to NomaUBL's `import-status` slot since
  fetch-import will invoke it) calls
  `/api/v1/process/<processName>` to trigger the actual invoice
  processing using the file-id from step 1. The OAuth2 form-
  urlencoded grant_type=client_credentials body is auto-built
  by the connector when `authTokenContentType` is set.

- **UBL-source pipeline now supports LISIBLE + external PDF
  attachments.** The XML→UBL flow has always honored the
  template's `lisible`, `attachment` and `additionalAttachments`
  properties; the UBL-source flow (templates with `source=UBL`)
  used to skip them. Parity now: after validation succeeds and
  before the DB insert, the processor embeds the configured PDFs
  into the UBL file and re-parses it so the stored blob matches
  what gets sent to the PA. Supported:
  - `attachment=attach` — embeds a sibling PDF from `dirInput`
    under `cbc:ID="PJA"`.
  - `lisible=Y` — renders the human-readable PDF straight from
    the parsed UBL via the modern PDF engine, embeds it under
    `cbc:ID="LISIBLE"` (DocumentTypeCode 916).
  - `additionalAttachments` — loops the JSON array exactly like
    the XML flow; placeholders (`%APP_HOME%`, `{{kco}}`, …) are
    resolved per invoice.

  `attachment=create` is intentionally not supported in this
  pipeline — it relies on BI Publisher rendering from a source
  XML, which UBL-source templates don't have. Use `attach` or
  `lisible=Y` instead.

### Fixes

- **Import-status decision tree corrected.** `PAImportStatusClient`
  now distinguishes "HTTP call itself failed" (network failure,
  HTTP 4xx/5xx, parse error) from "HTTP 2xx with no `status`
  field in the response" — the first counts as `error`, the
  second flows the optimistic success branch so PAs that don't
  speak ATGP's `success/pending/failed` vocabulary (Esker, IOPOLE,
  …) report correctly. Before this fix an HTTP 400 silently
  counted as `success=1` in the run summary; counts now match
  what actually happened.

---

## 2026.06.12 — 2026-06-12 \{#v2026-06-12\}

### New features

- **Logo on PDF invoices.** New "Show logo" toggle in the PDF
  template builder, paired with a "Logo path" field in **Settings
  → Global → Processing → PDF**. When the toggle is on, the
  configured image is drawn at the top of the supplier block on
  page 1; the invoice number / dates column keeps its position at
  the top of the page. The path supports the usual tokens
  (`%APP_HOME%`, `%ENV%`, `%KCO%`, `{{kco}}`, …) so each company
  can point to its own logo. A *Logo offset X (pt)* setting nudges
  the image horizontally to compensate for built-in whitespace in
  the source file. PNG, JPG and GIF are supported.
- **PDF accent color per template.** New "Accent" picker in the PDF
  builder toolbar. Replaces the default blue used for the section
  titles (CUSTOMER / DELIVERY), the highlighted total, the line-
  table header underline, and the row highlight background. Accepts
  a 6-digit hex with or without `#`; the row-highlight background is
  auto-derived as a soft tint of the accent so only one value is
  needed. Empty = keep the default blue.
- **PDF date format per template.** New "Date" dropdown in the PDF
  builder toolbar. Choices: `yyyy-MM-dd` (default), `dd/MM/yyyy`,
  `dd-MM-yyyy`, `MM/dd/yyyy`, `dd MMM yyyy`, `dd MMMM yyyy`. The
  pattern applies to issue date, due date, period start/end and
  per-line delivery dates.
- **Full delivery address in the PDF.** The DELIVERY box now shows
  the delivery party name (falls back to `ID: …` when only the
  location ID is set), the full street + additional street, postal
  code + city, and the country code — matching the customer box.
- **XSL: concat operator in TAG paths.** Any TAG_* select can now
  glue several source tags together with a ` + ` operator —
  `'FirstName + LastName'` joins with a single space,
  `'First + ", " + Last'` lets you set a custom joiner. Quoted
  literals are emitted verbatim. Removes the need for an XSL
  preprocessing step when a UBL field combines several source
  columns.
- **XSL conditional helpers: comma-separated value list.** The
  `cond_value` slot in `ubl:emit-item-prop` / `ubl:emit-note` now
  accepts a single value (existing behaviour) OR a comma-separated
  whitelist — `'KWH,M3,LTR'` matches when the source value is any
  of the three. Whitespace around each item is trimmed.
- **PDF: Note (by code) block — place individual UBL notes anywhere
  on the invoice.** New "Note (by code)" choice in the custom block
  picker. The inspector exposes a dropdown sourced from the
  `note-types` reference list; the renderer scans `cbc:Note` values
  for the matching `#CODE#` marker and emits the body in place.
  Disable the global Notes section and drop a Note block wherever
  each prefix should appear — header, between parties, near totals,
  in a column.
- **PDF: custom slots inside the Header section.** The Header now
  exposes two named slots — **Left footer** (sits below the
  supplier block) and **Right footer** (sits below Profile ID).
  Each slot accepts a full block tree (text, field, row, column,
  table, repeat, if, note, …) edited in place via the same visual
  block builder. Common use cases: a TVA intra-UE line under the
  supplier address, a "Mention d'exonération" or payment terms
  caption under Profile ID — without having to insert a standalone
  Block section between Header and Parties.
- **PDF builder: drilldown editing for block trees.** Block-typed
  fields (the top-level `block` section and the new Header slots)
  now render as a compact summary card with an **Edit** pill in
  the inspector. Click Edit → the whole inspector pane is taken
  over by the block builder with a "← Back · Section · Slot" bar
  on top. Click Back → returns to the section view. Auto-exits if
  you select a different section. The block-kind dropdown is now
  sorted alphabetically.
- **PDF: custom slots inside Parties and Totals box sections.**
  Same slot pattern as Header rolled out to the rest of the canvas
  — Parties gets **Customer footer** + **Delivery footer** (each
  embedded inside its party box, shares the cell width and font);
  Totals box gets **Before totals** (above the totals table) +
  **After totals** (below). Together with the Header slots from
  earlier today, you can drop a block tree at most "I just want a
  note under this thing" spots without inserting a standalone
  Block section between two built-ins.

### UBL coverage

- **BT-132 — Referenced purchase order line reference.** New
  `TAG_LINE_ORDER_LINE_REF` slot at the line level. When set,
  the framework emits
  `cac:InvoiceLine/cac:OrderLineReference/cbc:LineID` per the
  EXT-FR-FE-BG-09 group, placed between InvoicePeriod and
  DocumentReference per the UBL 2.1 schema sequence. Pick the
  source path in the XSL editor under **Line document references**.

### Fixes (precision)

- **Unit price decimals.** PriceAmount (BT-146), the line-level
  price discount (BT-147) and the gross price (BT-148) used to be
  silently truncated to 2 decimals everywhere — in the emitted UBL,
  in the rendered PDF and in the Invoice Detail Modal — even when
  the source value carried 6. EN 16931 allows higher precision on
  the `cac:Price` children than on monetary totals; NomaUBL now
  preserves up to 6 decimals on those three fields end-to-end.
  Monetary totals (BT-106/109/112/115) stay at 2 decimals. The
  Create / Edit Invoice form's unit-price input also accepts fine
  precision (was `step=0.01`, now `step=any`).

### Polish

- French line-table headers updated to *Prix unitaire HT* and
  *Montant HT* (was *Prix unitaire* / *Montant*).
- **No more `**INVALID_TAX_RATE**` sentinel in the UBL output.**
  The `ubl:tax-subtotal` framework template no longer injects a
  text marker into `cbc:Percent` when the line tax rate is missing
  or invalid — the element is omitted and Schematron flags it
  instead. Customer per-document XSLs that used to pass an explicit
  marker (`'**INVALID_BT-152_TVA_RATE**'`) are cleaned up
  automatically on the next upgrade.

### Fixes

- **Upgrade preserves customer-edited `ubl-defaults.xsl`.** The
  asset refresher used to wholesale-replace every framework XSL,
  which silently wiped any customer customizations in
  `ubl-defaults.xsl` (seller SIREN / VAT / address per company
  code, VAT category mappings, payment-code lookups, date format,
  …). The file is now soft-refreshed: a fresh install gets the
  bundled defaults, an upgrade keeps the customer's version, and
  when the shipped version differs from the customer's, the
  shipped one is written as a sibling `ubl-defaults.xsl.upstream`
  next to it for manual review. The upgrade report lists each
  preserved file under a new "Assets preserved" section. Same
  protection applies to the `${env}/ubl/` mirror.

Upgrade tool fix: the framework XSL files (`ubl-common.xsl`,
`ubl-defaults.xsl`, `ubl-template.xsl`) are now also refreshed in
the per-environment `ubl/` directory, alongside the existing copy
in `xsl/`. Without this fix, an upgrade left the customer's
per-document XSLs importing a stale framework copy, which caused
XSLT errors such as *"Parameter subentity is not declared in the
called template"* after upgrading to 2026.06.10.

If you have already upgraded and see that error, copy the three
files from `${env}/xsl/` to `${env}/ubl/` and re-run the
processing — or apply 2026.06.12 and re-run the upgrade.

---

## 2026.06.10 — 2026-06-10 \{#v2026-06-10\}

Filter operators, SQL connector dialects, attachment tokens, a few
UBL and robustness fixes.

### New features

- **Microsoft SQL Server in the SQL connector.** New entry in the
  connector type dropdown. Drop the `mssql-jdbc` jar in `lib/` and
  fill in the JDBC URL.
- **Custom JDBC connector.** New *Custom JDBC* choice in the same
  dropdown — enter any driver class name (DB2, MariaDB, Snowflake,
  …). No new NomaUBL release needed when adding another database.
- **BIP lookback (days).** New field in **Settings → Global →
  Batch Processing** and on the *Fetch Input* page. Limits the
  BIP scan to jobs updated in the last N days; `0` = no floor.
  Honoured by the manual scan, the scheduled batch, and the
  `nomaubl -fetch-all` command.
- **Token picker on the Additional Attachments path.** New `{ }`
  button next to the path field. Click → searchable list →
  inserts the token at the cursor. Covers the invoice catalogue
  (`{{fedoc}}`, `{{kco}}`, …) and the path constants `%APP_HOME%`,
  `%ENV%`, `%PROCESS_HOME%`.

### Improvements

- **Advanced filter operators apply to SQL.** *Not equals*, *less
  than / greater than*, *is empty*, *is not empty* and explicit
  *equals* now reach the server and produce the right WHERE
  clause on Invoices, Integration errors, Processing log and
  e-Reporting.
- **Filter by UBL invoice number works on the Invoices page.**
  The catalogue exposed the column but the spec wasn't flagging
  it as filterable; `?ublNumber=…` and the Advanced Filter row
  both narrow the result set now.
- **BT-54 / BT-79 — buyer and delivery region in the UBL.** The
  framework now emits `cbc:CountrySubentity` when the document
  XSL maps the new `TAG_CUSTOMER_REGION` and `TAG_DELIVERY_REGION`
  variables.
- **Long status messages no longer fail on Oracle.** Messages
  beyond 1024 characters are clamped to the column width before
  insert — no more `ORA-12899` on long Schematron or PA errors.

### Bug fixes

- **A stale browser tab no longer breaks after a deploy.** Missing
  asset paths now return a proper 404 instead of `index.html`
  with `text/html`; a refresh recovers the page.

---

## 2026.06.03 — 2026-06-03 \{#v2026-06-03\}

A long-asked **bulk resend** for invoices stuck in *Send failed* —
one card on the Tech Dashboard shows the count and a single button
replays them all to the PA. A new **Nightly auto-retry** page in
Settings schedules that same replay every night, so a batch that
fails overnight is picked up automatically the next morning.

### New features

- **Send-failed card on the Tech Dashboard.** A new card shows the
  number of invoices currently in *Send failed* (status 9904) and
  exposes a one-click **Resend all N** action. Clicking it opens a
  progress window with live counters (processed / succeeded /
  failed); you can close that window and let the run finish in the
  background, or cancel it cleanly between two invoices. The
  resend is throttled at 100 ms per call so the PA stays happy.
- **Nightly auto-retry in Settings.** A new **Settings → Auto-Retry**
  page lets you schedule a daily sweep of every invoice in a
  chosen status — by default 3 a.m., status 9904. Useful for the
  batch that runs overnight: anything stuck on the PA side is
  retried before the next morning. Multiple schedules are
  supported, each with its own hour, status list, optional
  lookback window and throttle.
- **Multi-status picker on auto-retry.** Pick one or several
  statuses from a dropdown limited to codes tagged *Error – tech*
  (9904, 9905, 9907, …). One schedule can sweep every tech-error
  bucket at once.
- **Background-job progress window.** Long-running operations now
  share a common progress UI — a bar, live counters, a *Cancel*
  button, and a *Run in background* button that hides the window
  while the work keeps going server-side.

---

## 2026.06.02 — 2026-06-02 \{#v2026-06-02\}

A new **Daily error digest** that emails every integration error
of the day to whoever needs it — with the full event list as an
Excel attachment — plus a long-asked **Detailed view** on the
Integration Errors page that groups every error per invoice and
exports the lot in one click. The customer-upgrade tool gains a
manual baseline override for installs that were hand-patched
ahead of schedule, and the Windows / Linux launchers now expose
a JVM-options hook for the master key location.

### New features

- **Daily error digest by email.** A new **Settings → Daily
  Digest** page lets you schedule a daily message that bundles
  every integration error over a sliding window (default:
  yesterday and today) and attaches an Excel file with the full
  event list — the same data the Detailed view exports. Multiple
  digests are supported: configure one per recipient subset, with
  its own send time, lookback window, and severity filter.
- **Per-column routing on the digest.** Each digest carries a
  list of equality filters (Company, Activity code, Source,
  Rule, Business unit, …) so different teams can receive
  different cuts of the same data. For example, one digest for
  activity = Stores sent to one address and another for Central to
  another address.
- **Detailed view on Integration Errors.** A third tab next to
  *By event* and *By rule*. One row per invoice by default — the
  invoice's most recent event — with a chevron and a `+N` pill
  showing how many other events are hidden. Expand to reveal all
  the events for that invoice; collapse to keep the page tidy.
  Invoices are sorted by their most recent event so the freshest
  issue floats to the top, with all of that invoice's earlier
  events listed beneath it.
- **Period filter expands to whole invoices in the Detailed
  view.** When a filter like *Last 30 days* selects an invoice,
  the Detailed view brings back *all* of that invoice's events
  — including older ones outside the period — so the timeline
  for each invoice is complete in one place.
- **Export to Excel carries every row, even collapsed ones.**
  Clicking *Export* in the Detailed view drops a file that
  contains every event for every invoice in scope, regardless of
  which groups are expanded on screen.
- **Manual baseline for the customer-upgrade tool.** A new
  `--from-version` option on `nomaubl.sh upgrade` and
  `nomaubl.cmd upgrade` tells the tool exactly which release the
  customer is currently at, instead of guessing. Useful when an
  install was hand-patched ahead of the default baseline — only
  the migrations strictly newer than the supplied release will
  run.
- **JVM options hook in the launchers.** A `JAVA_OPTS` variable
  at the top of `nomaubl.sh` and `nomaubl.cmd` is forwarded to
  every Java invocation (start, process, upgrade, fetch-…). The
  most common use is pointing the master encryption key at a
  fixed path outside the user profile, e.g.
  `JAVA_OPTS="-Dnomaubl.master.key.file=/etc/nomaubl/master.key"`.

### Improvements

- **Word-wrap on the long Schematron message column.** The
  message column in the Detailed view now wraps so the full text
  is visible in the row, no truncation.
- **Wider Current status column reveals the full label.**
  Resizing the column on the Integration Errors page now shows
  more of the status message instead of capping the text at the
  previous fixed width.
- **Integration errors now group naturally by invoice.** Even in
  the *By event* tab, the order is invoice-first when relevant
  so the eye doesn't have to chase events of the same invoice
  across pages.

### Bug fixes

- **Saved digest settings are correctly displayed after save.**
  The form used to fall back to defaults after Save; values now
  refresh from the freshly-saved record.

---

## 2026.05.26 — 2026-05-26 \{#v2026-05-26\}

A real visual builder for the invoice PDF — palette on the left,
live preview in the centre, inspector on the right — with the
block tree editor integrated in place. Plus a round of fixes for
Oracle and Windows installs.

### Improvements

- **Live preview is always visible while editing a template.** The
  old flow — open a modal, type document references, click
  Preview, wait — is gone. The preview now reflects every toggle
  and every block edit as you make them.

### New features

- **Visual builder for PDF templates.** A new **Open visual
  builder** button on the PDF Templates page opens a full-screen
  editor with three panes:
  - **Left** — the catalogue of available sections (Header,
    Customer + Delivery, Invoice line table, Payment, Notes,
    custom block, …) and the ordered list of sections in this
    template. Click to add, click to select, drag to reorder.
  - **Centre** — a live preview that re-renders against a bundled
    sample invoice (or your own loaded XML) on every change. Click
    any block in the preview and the inspector jumps to it.
  - **Right** — an inspector showing the selected block's options
    grouped by category (Supplier, Invoice block, Columns, …).
    For a custom block, the full tree editor — text, field,
    row / column, repeat, conditional — opens in the inspector
    with XPath autocomplete and font / colour / alignment per
    node.
- **Load a sample XML from inside the builder.** Drop a real
  invoice in from the top of the builder — both the live preview
  and the XPath picker switch to your data immediately, no need
  to leave the builder.
- **Save inside the builder, with an unsaved-changes warning.**
  Save persists from the builder; closing with unsaved changes
  shows a Discard / Cancel prompt so no work is lost by accident.

### Bug fixes

- **Login on Oracle now works.** Authentication on Oracle was
  silently rejecting every login — including the default
  `admin / admin` — because the username comparison didn't
  account for how Oracle stores the value. Login, password
  changes, role assignments and the user-self password change all
  work now.
- **Windows paths in the settings.** Saving a Windows path
  (e.g. `c:\nomaubl`) in the settings used to corrupt the value
  on save. Paths now round-trip cleanly.
- **`nomaubl.cmd start` returns to the prompt; the server stays
  alive when the console closes.** Stopping the server now
  terminates it cleanly without the previous 10-second wait.
- **Buyer address in the UBL XML emitted in the right order.** The
  buyer's postal address was placed after the VAT identifier,
  which strict schema validators reject. Order fixed.

---

## 2026.05.24 — 2026-05-20 \{#v2026-05-24\}

Period filtering now lets you pick which date the Invoices page
looks at, and drill-down from the VAT declaration always lands on
the right set of invoices.

### Improvements

- **VAT declaration period filters on the invoice's issue date.**
  The page now uses the date printed on the invoice itself, so
  the period is stable even if the data is rebuilt later.
- **Drill-down from VAT to Invoices now reconciles.** Clicking an
  amount on the VAT page opens Invoices with the same date basis
  pre-selected, so the count you see matches the count you came
  from.

### New features

- **Date basis toggle on the Invoices page.** A new selector next
  to the date range lets you choose what the period filter
  compares against:
  - **Update date** (default) — the last time the invoice was
    modified in NomaUBL. Matches the historical behaviour.
  - **Issue date** — the date printed on the invoice. Use this
    to align with the VAT declaration page.
  The toggle is remembered for the current session.

---

## 2026.05.23 — 2026-05-20 \{#v2026-05-23\}

The VAT declaration page is now built to handle very large volumes —
it opens just as fast on a month with 200,000 invoices as on one
with 2,000.

### Improvements

- **Much faster VAT declaration page.** Opening the page no longer
  re-processes every invoice from scratch on each load. Whatever
  the size of the period — a small month or a busy quarter — the
  page opens in a couple of seconds.
- **Clearer message when data is missing.** If the database
  doesn't yet hold the VAT details for the selected period, the
  page now shows the exact command line to run, with the dates
  already filled in, instead of displaying an empty matrix.

### New features

- **Choose what gets saved on each invoice.** The NomaUBL
  database settings now offer two independent switches: one for
  invoice line subtotals, one for VAT details. The VAT details
  switch is what the VAT declaration page needs to stay fast.
  Turn it on, and future invoices land with everything in place.
- **Rebuild VAT details for past periods.** A new command fills
  in the VAT details for an existing date window from the UBL
  document already kept for each invoice — useful right after
  turning the switch on, or any time you need a clean rebuild:

  ```
  ./nomaubl.sh backfill-vat <env> <fromDate> <toDate>
  ```

  Safe to re-run on the same period without creating duplicates.

### How to upgrade an existing install

1. In **Settings → Connectors → db-nomaubl → Tables**, turn
   **Store VAT details** on. Save.
2. For each historical period you want to see on the VAT page,
   run the rebuild command once:

   ```
   ./nomaubl.sh backfill-vat prod 2026-04-01 2026-04-30
   ```
3. Reopen the VAT declaration page — everything is there.

### Compatibility

Existing installations keep their current behaviour after the
upgrade. The new switches default to whatever was previously
configured. No file edits required.

---

## 2026.05.22 — 2026-05-19 \{#v2026-05-22\}

Compare any two versions of a file side-by-side, directly in the
browser — the same kind of view VS Code shows, useful when
reviewing what a template or configuration file picked up over
time.

### New features

- **Compare mode** on the File Versions page. Turn it on for any
  text file (XSL, XML, JSON, SQL, properties, …) and pick two
  versions in the history — the current file included — to open
  a full-screen comparison: older on the left, newer on the
  right, with the lines that changed highlighted, syntax
  colouring by file type, and synchronised scrolling.
- **One-click "compare with previous version".** A small icon
  on every row of the history lets you compare a single version
  against the one just before it, in a single click — the common
  case when you only want to see what that snapshot introduced.

### How to use

Open the **File Versions** page, pick a text file in the tree,
then either click the compare icon on a row to confront it with
the previous version, or turn on **Compare** in the toolbar and
pick two rows yourself. Close the comparison with **Escape** or
the **Close** button to return to the history.

---

## 2026.05.21 — 2026-05-19 \{#v2026-05-21\}

A new VAT declaration page, laid out like the official French CA3
form, with drill-down all the way to the individual invoices
behind each figure.

### New features

- **VAT declaration page.** A new entry in the sidebar, under
  E-Directory. Pick a month or a quarter, optionally filter by
  company. The page opens as a compact CA3-style matrix; expand
  a rate to break it down by invoice type (B2B, B2C, B2BINT,
  B2G, unclassified), expand a type to see the invoices behind
  it. Any amount is clickable and opens the Invoices page
  pre-filtered on the same set.
- **Export to Excel.** A single click produces a workbook with
  two sheets: a Summary mirroring the on-screen matrix with
  subtotals per zone and direction, and a Details sheet listing
  every invoice's contribution. Amounts are real numbers, so
  totals and pivot tables work straight away in Excel.
- **Export to PDF — CA3 form layout.** The PDF is laid out like
  the official CA3 form: section A for the operations, section B
  for collected and deductible VAT broken down by rate, and the
  Solde block at the bottom with the amount to pay or to carry
  forward. A one-page printable synthesis, ready to hand over to
  accounting.
- **Counterparty country on every invoice.** Each new invoice is
  recorded with the buyer's country (sales) or the supplier's
  country (purchases), taken from the UBL document. This is what
  splits the page into France, intra-EU and outside-EU sections.
  The Invoices page also accepts a country filter, pre-filled
  automatically when you drill down from the VAT page.
- **Period filter on the invoice issue date.** The VAT page
  filters each invoice by its own issue date (the date printed on
  the document), so it doesn't drift if the underlying data is
  rebuilt later, and the period you see matches the dates on the
  invoices themselves.

### How to use it

The page opens by default on the previous full month — the one
you would normally file. Switch the period selector to "Quarter"
for quarterly declarations. The matrix opens collapsed; click the
chevrons to expand. When a group holds more than 200 invoices,
the in-page list caps at 200 — use the Excel export to get the
full list.

### Note on existing data

Invoices recorded before this release have no country
information and appear as "France" by default until they're
reprocessed. Any new invoice from now on lands with the right
country.

---

## 2026.05.20 — 2026-05-19 \{#v2026-05-20\}

One command to move any installation forward to the current release.
No more manual schema ALTERs, no risk of losing customer config or
XSL customisations between versions.

### What's new

- **`./nomaubl.sh upgrade <env>`** — one command that stops the
  service, snapshots the env (config + template + ubl + jar — last 5
  kept), brings the database schema forward, merges in any new
  reference data, refreshes the framework XSL and validation rules,
  rewrites each per-document XSL to pick up new TAG entries and
  framework updates, writes a full report, and restarts the service.
- **Customer mappings always preserved.** When a per-document XSL is
  rewritten, the `TAG_*` values you set and the
  `NOMAUBL_OVERRIDES_START`…`END` block at the bottom of the file are
  kept verbatim. New TAGs from the latest reference template are added
  with their default so you can fill them in. TAGs removed from the
  reference are kept on your side, flagged with a comment so they
  don't go unnoticed.
- **Customer config always preserved.** New system resources and new
  reference-list entries (status codes, document-types, etc.) are
  added; anything already on your side stays as you set it.
- **Settings → Upgrade History.** New page listing every install,
  upgrade and migration that ran on this environment, with the full
  report on the right when you click a row.

### How to upgrade

Drop the new `nomaubl.jar` in place, then:

```
./nomaubl.sh upgrade prod
```

Done. The report is saved under `${appHome}/upgrade-reports/`.

### What this release ships under the hood

Every installation currently running NomaUBL is at **2026.05.16** — the
upgrade tool recognises this automatically the first time it runs and
applies the schema deltas that landed in 2026.05.17, 2026.05.18 and
2026.05.19 (new `UHDRIN` direction column, e-Reporting envelope-table
column rename) in one pass.

### Better diagnostics when something goes wrong

- The upgrade report header now shows the resolved env directory and
  the JDBC URL, so wrong-host or wrong-path mistakes are visible at a
  glance.
- Failures unwrap the full cause chain — a vague "connection attempt
  failed" now tells you whether it's `NoRouteToHost`, `Connection
  refused`, an authentication issue, etc.
- Startup logs the path of the master key file used to decrypt
  sensitive config values. When the license page reports
  "restricted" because the key file changed, the error now points
  directly at the master key resolution instead of saying "Invalid
  license key format".

---

## 2026.05.19 — 2026-05-19 \{#v2026-05-19\}

E-Reporting (Flux 10) rewritten against the DGFiP spec: one envelope
per (company, period, direction) instead of one file per sub-flux, and
direction is now persisted on every invoice so it can never drift if a
template is re-classified later.

### What's new

- **Direction persisted on every invoice** — new `UHDRIN` column on
  F564231 (`'1'` = received from supplier, `'2'` = issued by operator).
  Set once at insert from the source document template, then frozen.
  Changing a template's *Direction* in Settings afterwards no longer
  re-classifies historical rows, the Invoices list filter, notification
  rules, or e-Reporting envelopes. The list filter and detail-modal
  gating now read this flag directly.
- **E-Reporting Flux 10 — one envelope, both sub-blocks**. 10.1
  (B2B-international detailed) and 10.3 (B2C aggregated) now live as
  parallel children of the same `<TransactionsReport>` per DGFiP rule
  G6.29 — instead of two separate files. At most two XML files per
  (company, period): one outbound (Issuer `RoleCode=SE`) and one
  inbound (Issuer `RoleCode=BY`).
- **Avoir sign in 10.3 aggregates** — credit notes (UNTDID 1001 codes
  `261, 381, 396, 502, 503` per G1.01) now subtract from the period
  aggregate instead of adding to it. G1.14 explicitly allows negative
  amounts in TT-82 / TT-83 / TT-87 / TT-88, so a period dominated by
  credits comes through with the correct net figure.
- **E-Reporting tables renamed for consistency**: `RGY56BAR` →
  `RGDRIN`, `RHY56BAR` → `RHDRIN`, `RIY56BAR` → `RIDRIN` (with
  matching indexes). All three e-Reporting tables now use the same
  `DRIN` naming as F564231.

### Migration note

E-Reporting only goes live in September 2026, so no production
deployments are running it yet — the schema is changed without a
back-compat shim. Drop and re-create the three e-Reporting tables
(F564260 / F564261 / F564262) before the next run. Existing F564231
rows pick up `UHDRIN = '2'` (outbound) via the column default.

---

## 2026.05.18 — 2026-05-18 \{#v2026-05-18\}

Direction-aware notifications and custom actions — operators can wire
separate dispatch flows for the invoices they emit and the ones they
receive without mixing them. Plus a fix for the Invoices list direction
filter.

### What's new

- **Notification rules gain a Direction trigger**: *Any (default)*,
  *Issued only (sales)* or *Received only (purchases)*. Rules with a
  direction set never fire for invoices of the opposite direction, so
  the same status code (e.g. *Disputed*) can call one API for sales
  rejections and a different API for purchase rejections without any
  conditional logic in the rule body.
- **Custom invoice actions** (the operator-defined buttons in the
  invoice detail modal) gain the same Direction field. Empty = visible
  on both sides (legacy default). When set, the button is hidden on
  invoices of the other direction, so an emit-side *Sync to CRM* and a
  receive-side *Mark as paid* can live on the same template and the
  modal only surfaces what makes sense for the current invoice.

### Fixes

- Invoices list — the *Direction* filter chip now applies even when
  the stored list view spec is older than this release. The filter is
  resolved against the document-template direction map at query time,
  independent of what's in the stored spec.

---

## 2026.05.17 — 2026-05-18 \{#v2026-05-17\}

Supplier-received invoices land alongside the customer-issued ones —
same Invoices list, same status workflow, same detail modal.

### What's new

- **Pull received invoices from the PA**: new CLI mode
  `-fetch-received`, new REST endpoint `POST /api/fetch-received/run`,
  and a "PA inbound (supplier invoices)" mode on the Fetch Input
  page. The handler walks two new api-connector tasks
  (`fetch-received-list`, `fetch-received`), deduplicates by PA UUID,
  and feeds each downloaded UBL into the existing UBL processing path.
  Can also run on a schedule — new `fetchReceivedInterval` global
  property (minutes between sweeps, 0 = disabled).
- **Document templates gain a Direction property** — *Issued* (default,
  back-compat) or *Received*. Drives a new filter chip on the
  Invoices list (All / Issued / Received), and gates the emit-only
  action buttons (Resend to PA, Send completed, Credit note, etc.)
  which are hidden on received-direction invoices.
- **Document number lookup connector**: a received UBL's `cbc:ID` is
  the *supplier's* invoice number, not ours. A new "Document number
  lookup" group on the document template (visible when source = UBL)
  lets you wire a SQL query or REST endpoint that returns our
  internal `(doc, dct, kco)` from supplier-side fields
  (`{ublNumber}`, `{supplierName}`, `{supplierVat}`, etc.). When
  configured, it replaces the regex-on-cbc:ID path; otherwise the
  legacy `idPattern` continues to work unchanged.
- **Counterparty name** stored in the row (used by list / search) is
  now read from `AccountingSupplierParty` for received-direction
  rows, so the column shows the supplier instead of the operator's
  own name.
- New bundled `received-ubl` document template — pre-wired with
  `source=UBL`, `direction=R`, `dctDefault=RI`. Edit the lookup
  connector in Settings → Document Templates and you're good.

### No schema change

- F564231 is unchanged. Direction is resolved at read time from
  the template name already stored on the row (`UHTMPL`), so
  existing rows keep working without any migration.

---

## 2026.05.16 — 2026-05-14 \{#v2026-05-16\}

Generate UBL invoices directly from a SQL query or a REST API — no JDE
spool needed. Debug profiling is now ON everywhere by default. Plus a
long-standing display bug in the processing log is fixed.

### Invoices from a SQL or REST source

- Document templates have a new **Connector** source (in addition to
  XML and UBL). Pick a SQL or API connector for the header, optionally
  another for the line items, and the existing XSLT pipeline takes
  over to produce the UBL.
- Two modes: **single-call** (one query/endpoint returns header + the
  nested line array) or **two-call** (header first, then lines —
  line parameters can reuse header values).
- In the XSL Editor, a new **Load connector sample** button fetches
  a real sample so you can map XPaths against actual data, just like
  with an XML spool.
- The Process Document page replaces the file picker with a parameter
  form when the template uses a connector. From the CLI, pass
  `--param key=value` (repeatable) instead of a file path.

### Debug timings enabled by default

- Per-step timings (parse, validation, DB insert, send to PA…) are
  now logged by default in every run, in both the UI and the CLI.
  The overhead is negligible and these timings are the fastest way
  to diagnose a slow run.
- Use the new `--no-debug` flag (or untick the toggle in the UI) to
  skip them on heavy nightly batches.

### Bug fix

- **Processing Log**: when several steps of a single job shared the
  same second, the page was splitting them into multiple rows tagged
  PARTIAL. Events now stay grouped under their original job.

---

## 2026.05.15 — 2026-05-14 \{#v2026-05-15\}

Wire downstream systems without writing code: invoices get custom
action buttons, and reference lists can refresh themselves from a SQL
query or REST API.

### New: custom action buttons on invoices

- Add your own buttons in the invoice detail panel (next to the
  built-in seller actions). Each button can trigger a chain of
  connector calls — perfect for updating a customer file, pushing to
  a downstream ERP, posting to a webhook, etc.
- Configured in Settings → Actions, with the same editor used for
  the built-in actions: connector, endpoint, parameters, optional
  "stop on failure".

### Reference lists: sync from a connector

- A custom list (Settings → Reference Lists) can now be refreshed
  from a SQL query or REST API. Pick the connector, the endpoint,
  map which field is the code and which are the labels — click
  **Sync now** and the list rebuilds itself.
- Parameters are saved per list, so the same query can feed several
  lists with different inputs.

### Improvements

- All action parameters now support a `{}` picker that lists every
  available variable (invoice columns, response fields from previous
  calls). Both `{field}` and `{{field}}` syntaxes work.
- SQL connector parameters: typing `'01'` (with quotes) used to
  silently return 0 rows. The quotes are now stripped automatically.

### Bug fixes

- **Custom list editor**: the saved endpoint was sometimes missing
  from the dropdown when re-opening the editor. Fixed.

---

## 2026.05.14 — 2026-05-14 \{#v2026-05-14\}

Notification rules and actions can now use **any invoice column** as a
variable — not just the original ten. A new `{}` picker makes them
easy to discover and insert.

### What's new

- The notification editor's Subject, Body and action parameters all
  get a `{}` button. Click it to browse a searchable list of every
  available variable (10 standard notification fields + every column
  from the Invoices view: customer name, contract reference, total,
  currency, business unit, PA UUID…).
- Pick a variable and it's inserted at the cursor — no more typing
  placeholder names by hand or guessing what's available.
- Same picker is reused in custom actions, so any column that drives
  a notification can also drive a downstream API call.

---

## 2026.05.13 — 2026-05-14 \{#v2026-05-13\}

Multi-select filters on reference-list columns (statuses, e-Reporting
statuses, custom lists, etc.), with one-click reset. Picking three
statuses in Advanced Filters → Run now actually returns the union.

### What's new

- Reference-list filters (column filter row and Advanced Filters panel)
  let you pick **any number of values** instead of just one.
- A **✕** button next to the filter clears all picks in one click.
- The server now narrows results properly with `IN (...)` so picking
  three statuses returns rows matching any of them (used to silently
  fall back to the first).

### Improvements

- Picking the **between** operator on a date / number / text column
  filter now widens the column automatically so both operand inputs
  fit side by side. Going back to a single-value operator restores
  the original width.

---

## 2026.05.12 — 2026-05-14 \{#v2026-05-12\}

List views (Invoices, Integration Errors, Processing Log, E-Reporting)
are much snappier. Each Run loads up to 5000 rows once, then filter /
sort / pagination happen instantly in the browser — no more delay
when typing in a column filter or flipping pages.

### What's new

- Filters and pagination on the four main lists are now instant. The
  page only goes back to the server when you change the date range,
  apply Advanced Filters, or change sort.
- When more than 5000 rows match, the toolbar shows **X / Y rows**
  next to Run and tells you to narrow the filters. The cap is
  configurable per view in Settings → List Views.
- Column filters on reference-list columns get a searchable dropdown
  populated from the loaded reference list (codes + labels), instead
  of a plain text input. Numeric codes and Oracle-padded values now
  match correctly.

---

## 2026.05.11 — 2026-05-13 \{#v2026-05-11\}

UI consistency. Every dropdown across the application now uses the
same searchable picker — same look, same keyboard navigation, and an
inline search box for long lists (countries, currencies, payment
means, VAT categories, statuses, etc.).

### Improvements

- Filters, settings editors, modals, the XSL Editor, the UBL Defaults
  tabs — all dropdowns now look and behave the same way. Type to
  filter, navigate with the keyboard, close with Escape.
- Pagination size selectors use the same component for consistency.

### Bug fix

- **Status dropdowns**: the picker was showing the internal tag
  (e.g. `IN_PROGRESS`) instead of the French/English label. Fixed —
  status pickers now show the human label.

---

## 2026.05.10 — 2026-05-13 \{#v2026-05-10\}

Big release on customisation: the four main list pages (Invoices,
Integration Errors, Processing Log, E-Reporting) can now be tailored
to your needs — pick which columns to show, their labels, their
formats, their filters — without writing code.

### What's new

- New **Settings → List Views** editor: one card per list page with
  drag-and-drop column reorder, English + French labels, format
  (date, datetime, amount, percent), alignment, width, visibility
  and filter toggles.
- Click **+ Add column** to pick from a catalog of every column the
  page can show. For the Invoices page, that now includes 16
  additional fields from the invoice archive: source file, business
  unit, JDE user/job, due date, PA UUID, etc.
- New **Advanced Filters** panel on each page: pick a column, pick an
  operator (contains, equals, between, empty…), and click Run.
  Operators are fully translated.

### Bug fixes

- **Dashboard drill-throughs**: clicking "Recent errors" on the Tech
  Dashboard, or a status card on the Business Dashboard, was
  sometimes landing on the target page without the filter applied.
  Fixed — the filter is now always passed through, with a visible
  chip showing what's active and a ✕ to clear it in one click.
- **Invoice modal**: editing a non-French invoice was silently
  resetting its `CustomizationID` to the default EN16931 value.
  The original value is now preserved.
- **Status filter overflow**: the Invoices status filter chip list
  used to overflow when many codes were active. Caps at 5 inline
  chips now, with a "+N more" dropdown for the rest.

---

## 2026.05.9 — 2026-05-12 \{#v2026-05-9\}

Major release on the validation pipeline and on receiving status
updates from the PA. Plus a cleaner Integration Errors page and
several quality-of-life improvements.

### What's new

- **Inbound webhooks**: PAs can now push status updates to NomaUBL
  in real time instead of waiting for the next poll. Each api-connector
  template gets a new **Webhooks** tab: enter a shared secret, paste
  the resulting URL into the PA's webhook settings, and status
  changes apply automatically. HMAC signature checked, duplicate
  events deduplicated.
- **NomaUBL house rules**: a new Schematron pack catches errors that
  the PA would reject anyway — starting with credit-note codes
  (261/381/396/502/503) that require a reference to the original
  invoice. Failures now appear locally in Integration Errors before
  the round-trip.
- **Integration Errors page**: the unreadable Message column is gone.
  Click a row to open a clean detail view that separates the French
  explanation from the technical debug context. The previous detail
  modal worked only for matched invoices; unmatched / orphan errors
  now have their own modal too.
- **Per-document date format**: new dropdown in the document template's
  Document tab to pick the date format used in the source XML
  (`yyyy-MM-dd`, `dd/MM/yyyy`, etc.). Used to be hardcoded to ISO,
  which silently failed on documents with European date formats.

### Improvements

- The Schematron validation pipeline is faster on cold start: rules
  are precompiled at build time instead of at JVM startup.
- API connectors now support `multipart/form-data` endpoints (some
  PAs require it for the import call) and OAuth2 token requests can
  carry custom headers.
- The Directory check (PPF) now runs at validation time, not just at
  send time, so an unknown counterparty surfaces in Integration
  Errors before the document is even queued.
- New **Debug profile** toggle in global settings logs per-step
  timings (parse, validation, UBL emit, PA send) to F564237 — useful
  for diagnosing slow batches.
- The Invoice list shows a review flag column for rows marked for
  retrospective review.
- Integration Errors gets a Date column so you can see the time
  context without opening a row.

### Bug fixes

- **Validation profile**: the BR-FR-Flux 2 rule pack was being
  skipped on Extended-CTC-FR invoices. It now runs on every profile,
  as required by AFNOR XP Z12-012.
- **Status messages**: PA error messages with accented French
  characters (`é` showed as `é`) and embedded newlines now
  display correctly in the invoice lifecycle.

---

## 2026.05.8 — 2026-05-09 \{#v2026-05-8\}

PA configuration is now consistent across **e-invoicing**,
**e-directory** and **e-reporting** — each one points at a reusable
API connector instead of carrying its own credentials and endpoints.
E-Reporting can submit over SFTP as well as REST, and the three
system templates have a consistent tabbed layout.

### What's new

- **E-Reporting decoupled from E-Invoicing**: it now has its own
  connector, its own endpoint, and its own send mode — so reporting
  can target a different platform than invoice submission. Reports
  can be sent over SFTP as well as REST.
- **OAuth2 token requests** can now use form-encoded bodies
  (`grant_type=client_credentials`) and carry custom headers (for
  PAs that require a tenant ID on the auth call itself).
- **System template editors** (E-Invoicing, E-Directory, E-Reporting)
  reorganised into consistent multi-tab layouts. The Send Mode
  toggle moved to the SFTP tab where it belongs.

### Removals

- The **PA mock mode** (and its dedicated tab) is gone. Use an API
  connector pointing at a Postman mock or local stub for offline
  testing.
- The **Background Scheduling** group on the E-Invoicing tab was
  silently writing to the wrong template — removed, with a pointer
  to the right place (`global` → Scheduling).

---

## 2026.05.7 — 2026-05-09 \{#v2026-05-7\}

Major release on connectors and notifications. SQL connectors join API
connectors as a first-class building block, and both can now power
multi-step action chains from notification rules and from the invoice
detail modal.

### What's new

- **SQL connectors**: a new template type lets you define named SQL
  queries with parameters, the same way API connectors define HTTP
  endpoints. Statements are restricted (no DROP / TRUNCATE / ALTER) and
  write statements require an explicit "writable" flag per query.
- **Multi-step actions**: action bindings (the buttons in the invoice
  modal) and notification rules can now chain several connector calls.
  Each call can reuse outputs from previous ones via `{call.N.fieldName}`
  placeholders. Mark a call **Stop on failure** to halt the chain.
- **Notification rule editor** reorganised into 6 tabs (General,
  Trigger, Channels, Email, Actions, Test) — much easier to navigate.
- **Notification audit trail**: each notification shows what actions
  fired as colour-coded chips (OK / FAIL / STOP / SKIP). The bell
  preview summarises in one line ("2 action(s) ran" or "1 of 2 failed").

### Bug fixes

- **Notification actions never fired**. Multiple causes, all fixed:
  the dispatcher was blocked when no email recipient was set, and a
  hung SMTP connection close was silently suppressing every action.
- **Stale entries in editors**: deleting a call/endpoint/query and
  saving used to leave ghost data that came back on next load. Saves
  now fully replace the template's contents.
- **"Add mapping" button** on API connectors didn't work — clicking
  it instantly removed the row again. Fixed.

### Other

- Configuration check rewritten against the current connector schema
  (was still validating property names that haven't existed for months).
- Live process events on the Tech Dashboard now read from the runtime
  processing log instead of validation errors, and stay bounded to
  today.
- Filesystem widget groups paths by partition so the same disk usage
  bar doesn't repeat for every directory on the same mount.

---

## 2026.05.6 — 2026-05-09 \{#v2026-05-6\}

New **Tech Dashboard** for the IT team — separate from the business
dashboard, with everything you need to monitor the platform at a
glance: JVM health, database connectivity, disk usage, throughput,
errors, scheduler, etc.

### What's new

- New **Documentation → Tech Dashboard** page with 14 widgets:
  System Health, DB ping, build info, Filesystem (free/total per
  partition), Throughput, Error Trend, Retry Rate, Template
  processing time, Active Sessions, Live Log Tail, Configuration
  Check, Database Tables, Recent Errors, Scheduler.
- **Active sessions** card now works even when authentication is
  disabled — falls back to an in-memory per-IP tracker so the IT
  team can see who is using the app.

### Improvements

- Business Dashboard rebalanced for a cleaner visual layout —
  panels in the same row now line up at the same height.
- Configuration check rewritten — it was showing 8 false errors on
  perfectly valid configurations because it validated property names
  that haven't existed for months.

---

## 2026.05.5 — 2026-05-08 \{#v2026-05-5\}

Internal architecture pass to make NomaUBL more flexible on customer
installations: column names and table names are now fully
configurable, role permissions become row-based (easier to extend),
and several long-standing Oracle quirks are fixed.

### What's new

- **Status-code groups**: statuses can be grouped (inflight, terminal,
  error, etc.) and stages (created, sent, pending, approved, rejected).
  Dashboard widgets now read from this single source instead of
  hardcoded code lists, so adding a new PA status code is a one-line
  change in configuration.
- **Role permissions** rewritten as one-row-per-grant instead of
  comma-separated lists. The Roles editor in Settings is redesigned
  with per-feature checkboxes, friendlier company management, and a
  searchable list of allowed pages.
- All column and table names are now configurable per customer
  install via the **db-nomaubl-columns** and **db-nomaubl** templates
  — no more silent drift if a customer renames a JDE column.

### Bug fixes

- **Notification bell empty on Oracle**: on JDE installs where status
  / kco / etc. are stored as fixed-width CHAR columns, Oracle's
  blank-padding rules silently broke equality matches with JDBC string
  binds. Notifications and many other queries weren't returning rows.
  Fixed across the whole backend (47 sites).
- **Database initialisation**: SQL comments containing semicolons were
  being cut in half by the statement splitter, producing
  "Unterminated string literal" errors on first init.
- **Processing Log row ordering**: two events from the same job sharing
  the same second sometimes flipped order between refreshes. Now uses
  an explicit row-ID tiebreaker so the order is stable.

### Other

- The Invoice detail modal's Validation Errors panel now lays each
  error on two lines (header on top, message below) so long rule text
  stops competing for horizontal space.

---

## 2026.05.4 — 2026-05-07 \{#v2026-05-4\}

Dashboard rebuilt with a clearer layout, and the Integration Errors
page becomes a proper failure-analysis tool — rule codes now come
with a human description, extracted from the Schematron files
themselves.

### What's new

- **Dashboard**: 12-column widget grid replaces the previous stacked
  layout. Hero cards (Total / In flight / Rejected — IT / Rejected —
  Business), pipeline funnel, volume chart, recent activity, top
  failing rules, per-company breakdown, e-Reporting coverage and
  round-trip health all line up cleanly.
- Hero cards click through to a properly filtered Invoices list
  (previously the filter was being dropped).
- **Top failing rules** widget gets a category toggle (All / UBL /
  Integration) and ranked rows instead of proportional bars — counts
  of 160 vs 10 are now visually distinguishable.
- **Integration Errors page**: new view toggle between **by event**
  (flat table) and **by rule** (cards grouped by rule, with invoice
  count and per-severity chips). Category filter to separate UBL
  validation errors from lifecycle / integration errors.
- **Rule descriptions everywhere**: rule codes like `BR-CL-23` or
  `BR-FR-23` now show their human description as a tooltip and as a
  secondary line, both on the dashboard and on Integration Errors.
- **Light mode** is now the default for first-time visitors. Anyone
  who explicitly selected dark mode keeps it.

### Bug fixes

- **Dashboard panels empty on Oracle**: two queries used
  `column <> ''` to guard against empty rows, but on Oracle empty
  strings are stored as NULL and `NULL <> ''` is treated as false —
  the WHERE clause collapsed and both queries returned zero rows.
  Fixed.

---

## 2026.05.3 — 2026-05-06 \{#v2026-05-3\}

Notifications: invoice status changes can now reach users through a
portal inbox, by email (with the rendered invoice PDF attached by
default), and through API calls — all governed by rules you define
in the UI.

### What's new

- **Notifications page** (under Management) — portal inbox with an
  All / Unread filter, mark-all-read, per-row dismiss, colour-coded
  status badges. Click a row to open the linked invoice.
- **Bell icon** in the top bar with an unread badge and a quick
  dropdown of the last 6 notifications. Polls every 30 seconds.
- **Notification Rules editor**: define a rule by status code, choose
  the channels (portal, email, API call), the recipient, the email
  template, and an optional API action. Includes a Test panel that
  actually fires the rule against a real invoice.
- **Email channel**: the invoice PDF is attached by default. Subject
  and body have sensible defaults if you leave them blank. Recipients
  can be a portal user, a portal role, or a list of email addresses
  (or any combination).
- **Auth-disabled installs**: notifications work without authentication
  — portal rows are sent to a "broadcast" inbox visible to everyone.
- **Retention**: notifications older than `notificationsRetentionDays`
  in global settings (default 90 days) are cleaned up daily.

---

## 2026.05.2 — 2026-05-06 \{#v2026-05-2\}

French B2B PA submission: qualified PDF attachments (LISIBLE + business
documents) plus several round-trip integrity fixes.

### What's new

- **LISIBLE attachment**: new Y/N flag on document templates. When ON,
  a human-readable PDF is rendered from the UBL itself and embedded
  back as a "LISIBLE" attachment. Independent of the existing
  Attachment dropdown — both can be active on the same invoice.
- **Additional attachments**: list of qualified business documents
  (`RIB`, `BON_LIVRAISON`, `BON_COMMANDE`, `PJA`, `BORDEREAU_SUIVI`,
  `DOCUMENT_ANNEXE`, etc.) to embed alongside the invoice. Editable
  from the Document tab; paths support placeholders like
  `%APP_HOME%`, `%DOC%`, `%DCT%`, `%KCO%`. Missing files are logged
  and skipped — they never break the surrounding processing.
- **TAG_CUSTOMER_SIRET** (BT-46): new XSL variable for the buyer's
  SIRET, next to the existing buyer SIREN.

### Bug fixes

- **PA-acceptable XML output**: the UBL XML declaration must match
  `<?xml version="1.0" encoding="UTF-8" standalone="no"?>` exactly —
  the previous code was emitting variations the PA rejected. Fixed.
- **Line amount display** in the invoice modal: amounts that included
  a line allowance were being recomputed and shown wrong (e.g. a
  45 × 12,75 line with a 489,15 allowance was displayed as 84,60
  instead of 573,75 — the PDF was correct, only the modal was off).
  The amount is now read directly from the UBL.
- **Config file corruption**: a re-indent pass was unwrapping any
  string starting with `{` as nested JSON — including template
  placeholders like `{content}` or `{statusAt}` — leaving
  `config.json` unparseable on next reload. Fixed.

---

## 2026.05.1 — 2026-05-05 \{#v2026-05-1\}

PDF templates become reusable shareable resources with a full visual
editor — design once, reuse across many documents.

### What's new

- New **PDF Templates** page (under Management) to create, copy,
  import, export and edit layouts independently of any specific
  document. Many documents can share the same PDF template — edit
  once, propagate everywhere.
- New **Block** section type for fully custom layouts driven by
  XPath: text, fields with formatting (date / currency / number /
  percent), images, rows / columns, conditional rendering, repeating
  blocks, and tables that iterate over invoice lines or other
  collections.
- New **visual canvas editor** for Block sections: tree view, toolbar
  to add elements, inspector for properties. Load a sample XML once
  and the XPath picker autocompletes paths from real data.
- **Live preview** opens in a large modal at the top of the form — no
  more scroll up and down to iterate on a layout.

### Bug fixes

- **Tables disappearing from PDFs**: a table with `children` listed
  before its `xpath` property was losing its iterator, returning 0
  rows. Fixed.
- **Editor freeze** on rapid edits: the canvas editor was re-rendering
  on every keystroke and stealing focus. Fixed.

---

## 2026.05.0 — 2026-05-05 \{#v2026-05-0\}

Big release that unifies document processing: XML and UBL inputs go
through the same single entry point, with the document template
itself deciding which pipeline to run.

### What's new

- **One Process Document page** replaces the previous Process XML +
  Process UBL pages. The page adapts its controls based on the
  template's source (XML spool, or already-formed UBL invoice).
- **Source property** on every document template (XML or UBL). For
  UBL inputs, the (doc, dct, kco) primary key is extracted from the
  invoice's `cbc:ID` via a regex. A built-in **Suggest + Test** helper
  in the Document tab lets you paste a real ID and have the regex
  filled in automatically.
- **One CLI command**: `-process` replaces `-xml` and `-ubl`. The CLI
  infers the pipeline from the template's source.
- New **Documents page** under Management (separate from Settings) for
  managing document templates: add, copy, import, export, remove,
  description.
- **PDF generator rewritten**: the monolithic generator is split into
  composable sections (Header, Parties, Line Table, VAT, Totals,
  Payment, Notes…). Each section can be reordered or configured per
  document template via the PDF Template editor.
- **Per-document PDF templates**: each invoice's PDF is rendered from
  the template assigned to its document. New `F564231.UHTMPL` column
  tracks which template was used so the PDF preview always uses the
  right layout.

### Improvements

- Filename-based key extraction (`DOC_DCT_KCO_ubl.xml`) is no longer
  required. UBL filenames can be anything.
- All `/api/invoices/...` routes now use `(doc, dct, kco)` directly
  in the URL — faster, cleaner, and PostgreSQL-friendly.
- The `/invoice/view` PDF preview route accepts either the UBL
  invoice number (`?id=...`) or the composite key (`?doc=&dct=&kco=`).

---

## 2026.04.10 — 2026-05-04 \{#v2026-04-10\}

### Improvements

- **E-Invoicing settings**: it is now possible to configure a hybrid
  setup where invoices are sent over SFTP but import polling, status
  retrieval and seller actions still go through the API. Previously
  the API section was hidden as soon as Send Mode was set to FTP.

### Bug fixes

- **BT-46 (Buyer SIRET)** in XSL: two issues prevented the buyer
  SIRET from being emitted correctly. Fixed — `TAG_CUSTOMER_SIRET`
  is now available in the XSL Editor catalog and renders correctly
  in the UBL output.

## 2026.04.9 — 2026-04-30 \{#v2026-04-9\}

### What's new

- **Download UBL** button on the invoice detail modal's History tab,
  next to Validate UBL. Saves the raw UBL XML as
  `{doc}-{dct}-{kco}.xml`.
- **AI Assistant auto-greeting**: opening the chat panel for the first
  time on a session sends a localised greeting so the assistant
  introduces itself and lists its main capabilities without you having
  to type a prompt.

### Bug fixes

- **Settings editors showing stale data**: switching between two
  reference lists could open the editor with rows from the previous
  list. Fixed.

## 2026.04.8 — 2026-04-29 \{#v2026-04-8\}

### AI Assistant improvements

- The assistant can now answer questions like **"why was invoice X
  rejected"** or **"what did the PA say"** — it has access to the
  invoice lifecycle history (the same data shown in the History tab).
- The assistant now knows your **status code catalogue** (including
  any customisations), so it stops guessing codes from words like
  "litige" and uses the exact code.
- The chat textarea is re-focused automatically once a response
  finishes streaming — follow-up questions no longer require clicking
  back into the input.

## 2026.04.7 — 2026-04-29 \{#v2026-04-7\}

### Bug fix

- **AI Assistant — documentation lookup**: the assistant could
  consistently fail to read the online documentation
  (`url_not_allowed` errors). Fixed — the assistant now correctly
  fetches pages from `docs.nomana-it.fr` to answer product questions.
- **AI Assistant chat**: tool invocations and their results are now
  shown as inline pills in the chat, so any failure is visible
  instead of silently swallowed.

## 2026.04.6 — 2026-04-29 \{#v2026-04-6\}

### Improvements

- **AI Assistant — documentation lookup**: the assistant now picks the
  right documentation page instead of guessing or giving up. It
  reads the sitemap of `docs.nomana-it.fr` on startup so it knows
  which pages actually exist.
- Two new optional global settings in **Settings → System → Global →
  AI** to point the assistant at a custom documentation site or
  restrict the scope.

## 2026.04.5 — 2026-04-29 \{#v2026-04-5\}

### Bug fix

- **AI Assistant — documentation access**: on installations upgraded
  from before 2026.04.4, the assistant was answering that it had no
  access to documentation because the new setting was missing. It
  now defaults to `docs.nomana-it.fr` so no manual edit is needed.

## 2026.04.4 — 2026-04-29 \{#v2026-04-4\}

### What's new

- **AI Assistant — tool use**: the assistant can now call tools
  mid-conversation to answer your question instead of guessing from
  prior knowledge. It can look up the documentation, list invoices,
  explain a status code, fetch validation errors for an invoice, and
  list e-Reporting reports.
- New AI settings (**Settings → System → Global → AI**): customise
  the system prompt, restrict documentation lookup to specific
  domains, and toggle the data tools on or off.
- Assistant replies are now rendered as Markdown — headings, bold,
  lists, tables, fenced code blocks and links all render correctly
  instead of showing raw `###` / `**` etc.

## 2026.04.3 — 2026-04-29 \{#v2026-04-3\}

E-Reporting brought into full compliance with the official FNFE-MPE
Flux 10 specification, plus several fixes around the e-Reporting
data model and the settings editors.

### E-Reporting — Flux 10 specification compliance

- The XML emitted for Flux 10.1 / 10.3 now matches the official
  FNFE-MPE specification element by element (correct tags, correct
  date formats, EUR currency on every tax amount, restricted set of
  category codes).
- **B2C transactions** are now correctly aggregated as required by
  the spec (rule G6.28) — never emitted as individual invoice blocks.
  B2BINT keeps the per-invoice emission.
- New optional declarant / sender / issuer / business-process fields
  on the **e-Reporting** template, with a dedicated editor (sections
  Sender, Issuer, Business Process).
- **Dedicated e-Reporting status codes** (9950–9957) instead of
  reusing the invoice status codes. Editable in **Settings → System
  → ereporting-statuses**.
- **B2C reports could be empty**: the report was reading VAT
  subtotals from a table that was not always populated, producing an
  empty `<Transactions>` block. Now reads primarily from the UBL XML
  with the old behaviour as fallback.

### Bug fixes

- **Settings — list editors losing focus when typing**: across the 15
  reference-list editors (Statuses, Countries, Action Codes, Currency
  Codes, etc.) the cursor was being kicked out of the input on every
  keystroke, and freshly added rows could never be filled in. Fixed.
- **Statuses editor** was silently dropping the `type` and
  `description` template fields on save, corrupting the statuses
  template. Fixed.
- **Dashboard / About card**: the EXTENDED-CTC-FR schematron is now
  listed alongside the others, and the displayed version numbers no
  longer fall back to the embedded EN 16931 source version.

---

## 2026.04.2 — 2026-04-29 \{#v2026-04-2\}

### Bug fix

- **Re-validating an invoice failed**: clicking *Validate UBL* on an
  existing invoice from the History tab (and the standalone validate
  path) was failing with a schema error. Fixed.

---

## 2026.04.1 — 2026-04-29 \{#v2026-04-1\}

### What's new

- **EXTENDED-CTC-FR validation profile** added to the validator. The
  active Schematron profile is now chosen automatically from the
  invoice's `CustomizationID` (BT-24) — EN 16931 + CIUS-FR for
  standard invoices, EXTENDED-CTC-FR for Extended profile.
- **Customization IDs** are now a dedicated reference list in
  **Settings**, seeded with the standard French URNs (EN 16931, FNFE
  Basic / Extended CTC, Factur-X levels, Peppol BIS Billing 3). The
  UBL Defaults editor offers them as a dropdown.
- **Processing Log** now covers UBL processing (was XML-only) — every
  UBL run shows up in the log just like XML runs.

### Improvements

- **Replace mode** now also purges lifecycle history and validation
  errors when reprocessing, so re-runs no longer mix stale entries
  with the new run.

### Bug fixes

- **UBL upload directory**: uploading a UBL file used to land in a
  wrong path (`<input>/_ubl/`) and validation then failed with
  "No such file or directory". Both fixed — uploads go to
  `<input>/ubl/` and validation resolves the path correctly.

---

## 2026.04.0 — 2026-04-29 \{#v2026-04-0\}

Major release: e-Reporting (Flux 10.1 / 10.3) becomes a first-class
feature, alongside a new Processing Log and a new Release Notes page.

### What's new

- **E-Reporting**: new top-level page to generate, list and inspect
  Flux 10.1 (B2C) and 10.3 (B2BINT) reports. Includes a generate
  dialog with period picker, a detail modal with the included
  invoices and CSV / Excel export, and a "Download XML" action.
- **CLI**: new `-ereporting` mode with date range, company and flux
  filters.
- **Background scheduling**: new `ereportingInterval` job to
  automatically generate reports on a schedule.
- **Processing Log**: new page under Management to inspect every
  processing run, with a grouped view (one row per START → END job
  with status badge, duration, and expandable step list) and a flat
  view. Filters by mode, template, period (default last 7 days) and
  file name.
- **Release Notes page** (under Documentation) that renders this
  file in the UI, in English or French depending on the active
  language, with a table of contents.
- **Dashboard**: new "About this release" card showing release
  number, build date, and bundled Schematron versions.

### Other

- **Initialize Database** now creates the three new e-Reporting
  tables (F564240 / F564241 / F564242) alongside the existing ones.
  The table names are configurable in **Settings → db-nomaubl**.
- The **Roles** editor exposes the two new pages (Processing Log,
  Release Notes) so existing roles can be granted access.

---

## 1.0.0 — Initial release

NomaUBL is a Java 17 + React e-invoicing platform that turns JD Edwards
output into standards-compliant **UBL 2.1** documents, validates them,
submits them to a French **Platform Agréée (PA)**, and tracks the full
invoice lifecycle.

### Core pipeline (JDE → UBL → PA)
- **JDE XML extraction** from the BIP Print Queue
  (`F95630`/`F95631`/`F9563110`), JDE Archive, SFTP and the local
  filesystem; routed by document-type templates (`invoices`,
  `credit_notes`, …).
- **XSLT 2.0 transformation** via Saxon-HE — generates UBL 2.1 invoices
  and credit notes, with a configurable XSL framework
  (`ubl-common.xsl` + `ubl-template.xsl`).
- **Validation**: XSD (UBL 2.1) + Schematron — **EN 16931**,
  **BR-FR Flux 2** (CIUS-FR / FNFE-MPE) and **BR-FR CPRO** (Chorus Pro
  for B2G), with severities (`fatal`, `error`, `warning`, `info`).
- **PA submission** over HTTP (Java 11 `HttpClient`), with OAuth2
  bearer-token caching and auto-refresh on 401, plus an SFTP fallback
  channel.
- **Per-company PA overrides** via `e-invoicing-{kco}` system templates
  — independent credentials, endpoints and tokens per issuing company.
- **PPF directory pre-flight** (non-blocking) via the `e-directory`
  template — looks the customer up before sending and surfaces a
  warning when the recipient is unreachable.
- **PDF generation** via Oracle BI Publisher (`oracle.xdo`) with
  optional Ghostscript post-processing and an iText-based embed of
  the PDF as `cac:AdditionalDocumentReference` in the UBL.
- **Mock PA** (`paUseMock=Y`) with success / failure / token-expiry
  behaviours for end-to-end tests without a live platform.

### Document, status and lifecycle storage
Oracle / PostgreSQL schema (configurable in `db-nomaubl`):

| Table | Purpose |
|---|---|
| `F564230` | Source archive — original JDE XML, processing flags |
| `F564231` | UBL header — EN 16931 BT-* fields, generated UBL XML, current status |
| `F564233` | UBL invoice lines |
| `F564234` | UBL VAT summary per category / rate |
| `F564235` | Lifecycle events (history) |
| `F564236` | XSD / Schematron validation errors |
| `F564237` | Runtime processing log (one row per START/END/error event) |
| `F564250`/`F564251`/`F564252` | Users / Roles / Sessions |

- **Dialect-aware DDL** via `DatabaseDialect` — Oracle (`BLOB`,
  `NUMBER`, `VARCHAR2`) and PostgreSQL (`BYTEA`, `INTEGER`,
  `VARCHAR`).
- **Initialize Database** action in Settings creates the full schema
  and bootstraps default `admin` / `viewer` roles.
- **JDE Julian dates** stored as integers (`CYYDDD - 1900000`) and
  converted on the fly for the UI.

### Invoice status catalog
- 30+ status codes covering the full **AFNOR XP Z12-014 V1.3**
  lifecycle: `STATUS_CREATED → STATUS_VALIDATED → STATUS_SENT_TO_PA →
  STATUS_PENDING → STATUS_DEPOSITED → …` plus dispute, factoring and
  routing-error states.
- Internal workflow codes (`9900`–`9907`) and PA-mapped UNTDID 1373
  codes (`1`, `8`, `10`, `37`, `43`, `45`–`51`).
- All codes / labels / PA mappings are **data-driven** from the
  `statuses` system template — editable in Settings.
- `StatusTransition.apply()` updates `F564231` and inserts an
  `F564235` lifecycle event in one call.

### CLI
Long-running and one-shot modes — all driven from a single
`config.json`:

| Mode | Purpose |
|---|---|
| `-config` | Open the Swing GUI (FlatLaf dark) |
| `-xml` | Process JDE XML files: SINGLE / BURST / UBL / AUTO |
| `-ubl` | Validate + load existing UBL files into the DB |
| `-fetch-single`, `-fetch-all` | Pull from BIP / archive / directory + process |
| `-fetch-import` | Poll PA for status of pending invoices (9906) |
| `-fetch-status` | Retrieve PA lifecycle events and update DB |
| `-extract` | Extract input/output files from a JDE BIP job |
| `-serve` | Embedded HTTP server + background scheduler |
| `-install` | Bootstrap an environment directory tree |
| `-password` | Encode a password for storage |
| `-updUser` | Update JDE user on submitted jobs |

### Web UI (React 19 + Vite)
- **Dashboard** with status counters, integration-error tile, quick
  actions and license / build info.
- **Invoices** — paged + filterable list, detail modal (Summary,
  Parties, Lines, VAT, Notes, History, PDF tabs), in-place
  create / edit / copy / resend, set-status (PA or DB-only), email
  with PDF attachment.
- **Integration Errors** — every validation row in `F564236` that
  has no matching invoice (broken submissions).
- **Extract & Process** — single and batch fetchers from BIP, FTP,
  archive or local files.
- **Process UBL** — load and validate existing UBL XML.
- **Validate** — XSD + Schematron tester for ad-hoc UBL files.
- **XSL Editor** — Monaco-based editor with XML browser,
  template-aware variable picker and per-template framework
  installer.
- **XML Viewer** — Monaco-based viewer / formatter with local +
  server load and save.
- **UBL Defaults** — per-company defaults (currency, payment means,
  tax categories, etc.).
- **Status Reference** — full AFNOR XP Z12-014 V1.3 reference.
- **Reason Codes** — full AFNOR XP Z12-012 Annexe A reference.
- **UBL Reference** — BT-* glossary.
- **File Versions** — SQLite-backed version history for editable
  XSL / XSD / Schematron / RTF / config files, with
  upload / restore / download.

### Settings (configuration manager)
- Live-edit `config.json` from the browser. System templates:
  `global`, `e-invoicing`, `e-directory`, `statuses`,
  `db-nomaubl`, `db-jde`, `ftp-jde`, `fetch-invoices`.
- Code lists: `invoice-types`, `vat-categories`, `vatex-codes`,
  `payment-means`, `scheme-ids`, `unit-codes`, `countries`,
  `note-types`, `currency-codes`, `rejection-reason-codes`,
  `action-codes`, `document-reference-codes`, `profile-ids`.
- Document-type templates: per-document RTF / XSL / burst-key /
  routing / processing-type bindings.
- API connector templates with placeholder substitution
  (`{{username}}`, `{{token}}`, `{{content}}`, …) and pluggable
  auth (`NONE`, `BASIC`, `BEARER`, `API_KEY`, `OAUTH2`).
- Per-company `e-invoicing-{kco}` overrides.

### Authentication & RBAC
- Built-in user / role / session tables (`F564250–F564252`).
- **PBKDF2-HMAC-SHA256** password hashes, force-password-change on
  first login, per-role page allow-list and per-role
  company filter.
- Toggleable via `authEnabled` in `global` (off → no login).
- Default `admin` (full) and `viewer` (read-only subset) roles
  bootstrapped on Initialize Database.

### Background scheduler
Driven from `global.fetch*Interval` (minutes — 0 disables):

- `fetchImportInterval` — periodic PA import-status polling.
- `fetchStatusInterval` — periodic PA lifecycle retrieval.
- `fetchAll.N.{interval,label,params}` — multiple batch
  document-processing jobs.

### Embedded HTTP API
A minimal REST + static file server (`com.sun.net.httpserver`) hosts
the React bundle at `/` and exposes `/api/*` for invoices, templates,
fetch / extract, validation, file system, license, packaging,
authentication, and OpenAPI documentation at `/api/docs`.

### Email & i18n
- SMTP send (TLS / SSL) with per-invoice PDF attachment.
- Full English / French translations across the UI.

### Licensing
- RS256-signed JWT licenses verified at runtime against a bundled
  PEM public key — `full` (all features) or `restricted`
  (read-only views) modes.
