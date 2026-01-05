# KICC

**KnifeOps InfoSec Command Center**

Technical Manual, History, & Operational Philosophy

*Lead Developer: K/iO // Benjamin Evans*  
*January 5, 2026*

---

## Abstract

KICC (KnifeOps InfoSec Command Center) represents a paradigm shift in internal OSINT tooling. It moves away from the fragmented "browser tab" workflow toward a consolidated, privacy-first desktop environment. This document outlines not just the *how* of the application, but the *why*—detailing the philosophical drivers behind its creation, a comparative analysis against market competitors, and a granular breakdown of its architecture.

---

## Table of Contents

1. [The K/iO Philosophy](#1-the-kio-philosophy)
   - [The Signal vs. Noise Problem](#11-the-signal-vs-noise-problem)
   - [Data Sovereignty in the Age of SaaS](#12-data-sovereignty-in-the-age-of-saas)
   - [The "Single-File" Mandate](#13-the-single-file-mandate)
2. [Market Analysis & Competitive Landscape](#2-market-analysis--competitive-landscape)
   - [KICC vs. CyberChef](#21-kicc-vs-cyberchef)
   - [KICC vs. Feedly / ThreatConnect](#22-kicc-vs-feedly--threatconnect)
   - [KICC vs. Maltego](#23-kicc-vs-maltego)
3. [System Architecture: Deep Dive](#3-system-architecture-deep-dive)
   - [The Electron Wrapper](#31-the-electron-wrapper)
   - [The Utility-First UI Engine](#32-the-utility-first-ui-engine)
4. [Module Analysis: The SH4DOW Workbench](#4-module-analysis-the-sh4dow-workbench)
   - [D3CON: The Sanitization Engine](#41-d3con-the-sanitization-engine)
   - [LOG-X: Client-Side Big Data](#42-log-x-client-side-big-data)
5. [Module Analysis: Threat Radar](#5-module-analysis-threat-radar)
   - [The Scoring Algorithm](#51-the-scoring-algorithm)
6. [Module Analysis: IG Studio](#6-module-analysis-ig-studio)
   - [The "Director Mode" Concept](#61-the-director-mode-concept)
   - [Dynamic Source Injection](#62-dynamic-source-injection)
7. [In Development (Roadmap v2.0)](#7-in-development-roadmap-v20)
   - [Module Concept: X-RAY (The Pivot Engine)](#71-module-concept-x-ray-the-pivot-engine)
   - [Operational Concept: The "Grand Scheme" Workflow](#72-operational-concept-the-grand-scheme-workflow)
8. [Deployment](#8-deployment)
   - [Package Configuration](#81-package-configuration)

---

## 1. The K/iO Philosophy

### 1.1 The Signal vs. Noise Problem

The modern Information Security (InfoSec) analyst operates in a high-noise environment. A typical morning routine involves checking 15-20 disparate sources: Twitter (X), BleepingComputer, internal JIRA tickets, Slack channels, and various vendor dashboards.

This fragmentation creates cognitive load. The analyst is not just processing intelligence; they are managing window states, authenticating across multiple portals, and mentally context-switching between "consumption" (reading news) and "production" (writing reports).

**KICC was built to solve the "Tab Fatigue" vulnerability.** By aggregating consumption (Threat Radar) and production (IG Studio) into a single pane of glass, we reduce the time-to-insight and ensure critical alerts are not lost in a browser crash.

### 1.2 Data Sovereignty in the Age of SaaS

A disturbing trend in modern DevSecOps is the reliance on cloud-based "utility" tools. When an analyst pastes a Base64 string into an online decoder, or checks an IP address against a free reputation scanner, they are potentially leaking sensitive investigation data to a third party.

#### The Zero-Trust Data Mandate

> *"If the tool is free, your data is the training set."*

KICC operates on a **Strict Local Execution** model:

- **No Cloud Backend**: There is no database. There is no API key validation server.
- **Client-Side Logic**: All regex parsing, hashing, and image generation happens in the Electron renderer process using the user's CPU.
- **Ephemeral Storage**: Sensitive data in the BR1EF module exists only in localStorage and is never synchronized to a cloud account.

### 1.3 The "Single-File" Mandate

Complex build pipelines break. Dependencies rot. KICC was designed with a **"Monolithic Source"** philosophy. While the final build is a binary, the core application logic resides in a single, human-readable HTML/JS file. This ensures that even if the build system fails, the tool can still be run directly in a browser in an emergency.

---

## 2. Market Analysis & Competitive Landscape

Before developing KICC, K/iO evaluated several existing solutions. None met the specific requirements of our internal "SH4DOW" operations teams.

### 2.1 KICC vs. CyberChef

**The Incumbent**: GCHQ's CyberChef is the industry standard for data manipulation. It is powerful and modular.

**The Deficit**: CyberChef is strictly a utility. It has no context awareness. You cannot feed an RSS headline into CyberChef and output a PNG briefing. It requires the analyst to be the "clipboard bridge" between tools.

**The KICC Advantage**: KICC's CYPH3R module implements the most used 5% of CyberChef features (Decode/Hash) but integrates them directly next to the reporting tools.

### 2.2 KICC vs. Feedly / ThreatConnect

**The Incumbent**: Commercial Threat Intelligence Platforms (TIPs) like ThreatConnect or aggregators like Feedly are excellent at data ingestion.

**The Deficit**: They are "Read-Only" experiences. They are designed for consumption, not action. To create a report, the analyst must leave the platform, open Photoshop/Canva, and reconstruct the narrative.

**The KICC Advantage**: The IG Studio module closes this loop. By treating the news feed as a "drag-and-drop" source for asset generation, KICC reduces the time from "Alert" to "Briefing" by approximately 80%.

### 2.3 KICC vs. Maltego

**The Incumbent**: Maltego is the king of link analysis and graph transformations.

**The Deficit**: Maltego is heavy, expensive, and has a steep learning curve. It is overkill for daily operational triage.

**The KICC Advantage**: KICC is lightweight. It focuses on "Good Enough" forensics (TRAC3 email headers, GR1D network calc) that cover the daily 90% of use cases without the overhead of a full investigation suite.

---

## 3. System Architecture: Deep Dive

### 3.1 The Electron Wrapper

KICC utilizes the Electron framework (Chromium + Node.js) to bridge the gap between web capabilities and system access.

**Configuration Strategy**: For internal tooling, we prioritize capability over sandbox restrictions. We explicitly enable `nodeIntegration` to allow the application to read local configuration files and interact with the clipboard natively.

#### Electron Main Process Configuration

```javascript
const win = new BrowserWindow({
  width: width,
  height: height,
  title: "KICC // KnifeOps InfoSec Command Center",
  backgroundColor: '#020617', // Tailwind Slate-950
  webPreferences: {
    nodeIntegration: true,      // Allows access to 'fs' and 'path'
    contextIsolation: false,    // Simplifies the IPC bridge
    webSecurity: false          // Permits loading local assets/images
  },
  autoHideMenuBar: true,        // Enforces the Kiosk aesthetic
  frame: true
});
```

### 3.2 The Utility-First UI Engine

KICC relies entirely on Tailwind CSS via CDN injection. This unconventional choice for a desktop app serves a specific purpose: **Portability**.

By using utility classes (e.g., `w-full h-screen bg-slate-900`), the styling is inextricably linked to the structure. There is no `style.css` file to lose. This allows KICC to be distributed as a single string of code if necessary.

---

## 4. Module Analysis: The SH4DOW Workbench

### 4.1 D3CON: The Sanitization Engine

The most common error in Incident Response reports is the accidental clickable link. Sending a phishing URL to a CISO via email, which is then clicked by a security appliance, can trigger false positives or secondary infections.

**Logic Breakdown**: D3CON does not just find URLs; it understands the context of "Defanging."

```javascript
// Identify potential threats
const patterns = {
  ip: /\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\b/g,
  email: /[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,6}/g
};

// The 'Defang' Routine
// 1. Bracket the dots to break DNS resolution
val = val.replace(/\./g, '[.]');
// 2. Break the protocol handler to prevent auto-linking
val = val.replace(/http/g, 'hxxp');
```

### 4.2 LOG-X: Client-Side Big Data

Analyzing logs in a browser is traditionally slow because the DOM cannot handle thousands of elements. LOG-X circumvents this by using a virtualized approach to filtering.

**Process Flow**:

1. **Ingest**: The user pastes a massive text blob.
2. **Memory Storage**: The blob is stored in a JavaScript variable, not the DOM.
3. **Filter Execution**: When the user types a query (e.g., "Error 500"), the script iterates over the array in memory.
4. **Context Retrieval**: Unlike a standard Ctrl+F, LOG-X retrieves the index `i` of the match, and then grabs `i - 1` and `i + 1` to provide the "Before and After" context essential for debugging.
5. **Render**: Only the matching lines are injected into the HTML, keeping the interface snappy.

---

## 5. Module Analysis: Threat Radar

### 5.1 The Scoring Algorithm

The "Threat Level" isn't random. It is a weighted average of keyword density across the currently loaded RSS feed items.

#### Weights Dictionary

- **Zero-Day** (10 pts): Immediate action required.
- **Ransomware** (9 pts): High impact, immediate business risk.
- **Supply Chain** (8 pts): Broad impact, difficult to remediate.
- **Cloud** (6 pts): Configuration risks.
- **Phishing** (4 pts): User-level risk, constant background noise.

#### Calculation

```
Global Threat = (Σ(Keyword Matches × Weight) / Total Articles) + Exploit Bonus
```

*The "Exploit Bonus" adds +10 points if phrases like "active exploitation" or "in the wild" are detected, instantly shifting the status to CRITICAL.*

---

## 6. Module Analysis: IG Studio

### 6.1 The "Director Mode" Concept

IG Studio was built on the premise that security updates need to be consumable by non-technical stakeholders. It borrows the "Story" format from social media (vertical video, punchy headlines) to increase engagement.

### 6.2 Dynamic Source Injection

A key feature restored in v5.5 is the ability to maintain the "Chain of Custody" for intelligence. When a story is sent to the studio, the system tracks the `feed.title` origin.

```javascript
function sendToStudio(id){
  // Locate the specific item in the memory array
  const item = appState.allNewsItems.find(x => x.id == id);
  
  // Inject Data into the Canvas DOM
  document.getElementById('el-headline').innerText = item.title.toUpperCase();
  
  // Dynamic Source Attribution
  // This prevents "Fake News" by ensuring every graphic cites its origin
  document.getElementById('studio-source-display').innerText = 
    `SOURCE: ${item.source.toUpperCase()}`;
}
```

---

## 7. In Development (Roadmap v2.0)

### 7.1 Module Concept: X-RAY (The Pivot Engine)

The next evolution of the SH4DOW Workbench is **X-RAY**. It adapts the "Transform" concept popularized by tools like Maltego but adheres strictly to KICC's client-side privacy mandate.

**The Concept**: Instead of sending an entity (like a URL) to a cloud API for enrichment, X-RAY performs "Logic Transforms" using local JavaScript execution. It allows analysts to pivot between data types without leaving the environment.

#### Proposed Transforms

- **URL → Domain**: Extracts the root domain from a complex phishing URL.
- **Domain → TLD Risk**: Analyzes the Top-Level Domain (e.g., `.zip`, `.top`) against a local dictionary of high-risk registrars.
- **URL → Parameters**: Parses the query string to isolate potential payload vectors (e.g., `?id=base64...`).
- **File → Hash**: Auto-calculates MD5/SHA256 for local files dragged into the window.

### 7.2 Operational Concept: The "Grand Scheme" Workflow

By integrating the proposed X-RAY module with the existing D3CON and CYPH3R tools, we enable **SOP-03**, a unified workflow for deep-dive investigations.

#### SOP-03: The Full Spectrum Pivot

1. **Ingest (TRAC3)**: The analyst pastes the headers of a suspicious email into TRAC3 to visualize the sender's path.
2. **Extraction (D3CON)**: The analyst identifies a suspicious link in the email body and uses D3CON to safely extract it without auto-clicking.
3. **Pivot (X-RAY)**: The extracted URL is fed into X-RAY.
   - **Transform**: Extract Domain → `login-microsoft-update[.]xyz`
   - **Transform**: Analyze TLD → `.xyz` (High Risk Flag)
   - **Transform**: Extract Params → `?token=aGVsbG8=`
4. **Decoding (CYPH3R)**: The extracted parameter (token) is sent to CYPH3R, which identifies it as Base64 and decodes it to reveal the attacker's command.
5. **Logging (BR1EF)**: The entire chain (Source IP → URL → Decoded Payload) is pushed to the mission log for the final report.

---

## 8. Deployment

### 8.1 Package Configuration

The project relies on `electron-builder`. Ensure your `package.json` matches the following specification to avoid build errors regarding missing entry points.

#### package.json

```json
{
  "name": "kicc-shadow-suite",
  "version": "1.0.0",
  "author": "K/iO",
  "description": "KnifeOps InfoSec Command Center",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "dist": "electron-builder"
  },
  "build": {
    "appId": "com.knifeops.kicc",
    "files": [
      "main.js",
      "index.html",
      "package.json"
    ],
    "mac": { 
      "category": "public.app-category.utilities" 
    },
    "win": { 
      "target": "nsis" 
    }
  }
}
```

---

## License

GPLV2 

KnifeOps Research (K/iO)  

Internal Tooling Division // Benjamin Evans

---
