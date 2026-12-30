# AI-Powered HSE Inspection and Risk Assessment System

An automated workflow that turns a workplace hazard or inspection report into a structured, preliminary risk assessment — ready for review by a competent HSE professional.

Built with **n8n**, **Google Gemini**, **JavaScript**, and **Google Sheets**. Designed for **logistics, transport, and industrial operations** (warehouses, depots, workshops, loading areas, and similar workplaces).

**Current version:** 2.0

> **⚠️ Important — read this first**
>
> This system produces a **preliminary** assessment only. It does **not** replace professional HSE judgement, a physical inspection, or management decision-making. Every assessment it generates must be reviewed, corrected where necessary, and approved by a **competent HSE professional** before any action is taken on it. AI can misunderstand a report, miss a hazard, or recommend an unsuitable control. The human reviewer is the safety control that matters most.

---

## Screenshots

![n8n workflow: HSE Inspection Report form, Gemini model, JavaScript code node, and Append row in sheet](assets/workflow.png)

*The n8n workflow — form trigger → Google Gemini analysis → JavaScript processing → Google Sheets append.*

![HSE Risk Assessment Dashboard in Google Sheets, with assigned-to names blurred](assets/dashboard.png)

*The Google Sheets risk assessment dashboard. Assigned-to names are blurred for public sharing; every row stays at Pending HSE Review until a competent HSE professional approves it.*

---

## Table of Contents

- [Screenshots](#screenshots)
- [Overview](#overview)
- [The Problem](#the-problem)
- [What the System Does](#what-the-system-does)
- [Features](#features)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Risk Methodology](#risk-methodology)
- [Data Model: Google Sheets Schema](#data-model-google-sheets-schema)
- [Gemini Prompt Design](#gemini-prompt-design)
- [JavaScript Processing](#javascript-processing)
- [Import the Workflow](#import-the-workflow)
- [Setup Guide](#setup-guide)
- [Usage Walkthrough](#usage-walkthrough)
- [Worked Example](#worked-example)
- [Testing](#testing)
- [Limitations](#limitations)
- [Privacy and Data Considerations](#privacy-and-data-considerations)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## Overview

When someone at work spots something dangerous — a forklift driving too close to pedestrians, a damaged electrical cable, workers lifting heavy loads by hand — the report usually travels slowly. It may sit on paper, in a notebook, or in someone's inbox. Then an HSE officer has to read it, think through the hazards, score the risk, decide on corrective actions, and record everything properly.

This project automates the **first draft** of that work:

1. A worker or HSE officer submits a hazard or inspection report through a simple online form.
2. Google Gemini analyses the report: it identifies hazards, possible consequences, and people at risk; scores the initial risk on a 5×5 risk matrix; recommends corrective actions based on the hierarchy of controls; estimates the provisional residual risk; and flags any missing information.
3. A JavaScript step parses and organises the AI's structured (JSON) response and combines it with the original form data.
4. The complete assessment is appended as one row — 28 columns — in Google Sheets, with the review status set to **Pending HSE Review**.
5. A competent HSE professional reviews the row, corrects anything the AI got wrong, and approves the final assessment.

The goal is not to remove the HSE professional from the process. The goal is to make reporting easier, make preliminary assessment faster and more consistent, and make sure no report gets lost.

## The Problem

Workplace hazard reporting and risk assessment are often manual, slow, and demanding on HSE personnel. Common problems include:

- **Slow reporting.** Paper forms and informal messages delay the moment a hazard is formally recorded.
- **Poor documentation.** Inspection findings may be brief, unstructured, or missing key details such as who is exposed and what controls already exist.
- **Missing information.** Reports often omit the details a risk assessment needs, and nobody notices until much later.
- **Inconsistent assessment.** Because scoring depends on the individual, two officers can judge the same hazard differently.
- **Weak tracking.** Without a central, structured record, it is hard to see which reports are still open, which actions are overdue, or where hazards keep recurring.

The result is delayed risk identification, slower corrective action, and records that are hard to audit or learn from. Organisations need a faster, more consistent way to collect, analyse, and document workplace safety reports — while keeping a competent person in charge of the final decision.

## What the System Does

In one sentence: **it collects a hazard report through a form, uses AI to draft a structured preliminary risk assessment, and stores it in a spreadsheet for human review.**

More precisely, for each submitted report the system:

- Records who reported it, where, during which work activity, and who is exposed.
- Identifies the hazards in the report, their possible consequences, and the people at risk.
- Scores the **initial risk** (before new controls) using likelihood × severity on a 5×5 matrix.
- Recommends corrective actions, ordered by the **hierarchy of controls** (strongest controls first).
- Estimates the **provisional residual risk** if those actions are implemented.
- Lists **missing information** that could change the assessment, so the reviewer knows what to go and check.
- Saves everything — the full AI report plus each individual value — into Google Sheets for review and tracking.

## Features

- **Simple online reporting form** for workers and HSE officers (n8n Form Trigger).
- **AI hazard analysis** with Google Gemini, guided by a detailed, purpose-built prompt.
- **Consistent 5×5 risk scoring** for initial and provisional residual risk.
- **Hierarchy-of-controls recommendations**, so elimination and engineering controls are considered before PPE and "be careful" instructions.
- **Missing-information detection**, turning vague reports into a checklist of what to verify.
- **Structured JSON output** from the AI, parsed and validated in JavaScript — not free-text that someone must re-type.
- **Automatic record-keeping** in Google Sheets: one row per report, 28 columns, full report plus individual fields.
- **Human-in-the-loop by design:** every row starts as `Pending HSE Review`; nothing is "approved" by the AI.
- **Tested on realistic scenarios:** forklift–pedestrian safety, damaged electrical cable, and manual handling.

## How It Works

```mermaid
flowchart TD
    A["Worker or HSE officer<br/>submits hazard / inspection report"] --> B["n8n Form Trigger<br/>collects inspection details,<br/>hazard description, work activity,<br/>exposure information"]
    B --> C["Google Gemini<br/>analyses hazards, consequences,<br/>people at risk; 5x5 risk score;<br/>hierarchy-of-controls actions;<br/>residual risk; missing information"]
    C -->|"JSON response"| D["JavaScript Code node<br/>parses and organises JSON,<br/>combines with original form data,<br/>prepares spreadsheet fields"]
    D --> E["Google Sheets<br/>Append Row: 28 columns,<br/>full AI report + individual values,<br/>status = Pending HSE Review"]
    E --> F["Competent HSE professional<br/>reviews, corrects, and approves<br/>the final assessment"]
```

Step by step:

1. **Report.** A worker or HSE officer opens the form link and describes what they saw: the location, the work activity, the hazard, and who is exposed to it.
2. **Analyse.** n8n sends the report to Google Gemini with a detailed prompt (see [Gemini Prompt Design](#gemini-prompt-design)). Gemini returns a structured JSON assessment.
3. **Process.** A JavaScript node parses the JSON, checks the fields, merges the AI results with the original form answers, and prepares one clean record.
4. **Store.** n8n appends the record to Google Sheets as a new row with 28 columns and sets the review status to `Pending HSE Review`.
5. **Review.** An HSE professional opens the sheet, reads the preliminary assessment, verifies it against reality (including a physical check where needed), edits where necessary, and records the final decision.

## Architecture

The workflow has four building blocks inside n8n, plus the human review step outside it.

| # | Component | Role | Key details |
|---|-----------|------|-------------|
| 1 | **n8n Form Trigger** | Collects the report | Online form for workers and HSE officers. Captures inspection details, hazard description, work activity, and exposure information, then passes the submission to the next node. |
| 2 | **Google Gemini node** | Analyses the report | Connected to n8n with a Gemini API key stored as an n8n credential. A detailed prompt instructs the model to identify hazards, possible consequences, and people at risk; assess likelihood and severity on a 5×5 matrix; recommend corrective actions using the hierarchy of controls; estimate residual risk; identify missing information; and return everything as JSON. |
| 3 | **JavaScript Code node** | Processes the results | Extracts and parses Gemini's JSON response, organises the AI-generated information, combines it with the original form data, and prepares the fields for Google Sheets. |
| 4 | **Google Sheets node** | Stores the assessment | Connected to n8n; data is mapped to 28 spreadsheet columns. Stores the full AI report and the individual risk-assessment values using **Append Row**, and sets the review status to `Pending HSE Review`. |
| 5 | **HSE professional** | Reviews and approves | A competent person checks the preliminary assessment, gathers any missing information, corrects errors, and approves (or rejects/amends) the final assessment. This step is deliberately human. |

### Design decisions worth noting

- **Structured output, not prose.** The prompt requires JSON with named fields. That is what makes the spreadsheet mapping, scoring fields, and tracking possible.
- **Original report is preserved.** The form answers are stored alongside the AI analysis, so a reviewer can always see what was actually reported versus what the AI inferred.
- **Full report plus individual values.** The complete AI report is kept in one column for reading, while scores, bands, and actions also live in their own columns for filtering and tracking.
- **Status starts at "Pending".** The workflow never marks anything approved. Approval is a human action recorded in the sheet.

## Tech Stack

| Tool | Purpose |
|------|---------|
| [n8n](https://n8n.io/) | Workflow automation platform that hosts the form, connects the services, and runs the JavaScript processing step. |
| [Google Gemini](https://ai.google.dev/) | AI model that analyses each report and drafts the preliminary risk assessment. Accessed from n8n using an API key stored as a credential. |
| JavaScript | Parses and organises Gemini's JSON response inside an n8n Code node; merges AI results with form data. |
| [Google Sheets](https://www.google.com/sheets/about/) | Storage and tracking: one row per assessment, 28 columns, review status workflow. |

No custom server, database, or front-end code is required. The whole system is one n8n workflow plus one spreadsheet.

## Risk Methodology

The system follows two standard HSE tools. If you are new to them, this section explains both.

### The 5×5 risk matrix

Risk is estimated as:

```
Risk score = Likelihood (1–5) × Severity (1–5)
```

- **Likelihood** — how probable is it that harm occurs, given current conditions and existing controls?
- **Severity** — if harm occurs, how serious would it be?

| Score | Likelihood meaning (example scale) | Score | Severity meaning (example scale) |
|-------|------------------------------------|-------|----------------------------------|
| 1 | Rare — almost never | 1 | Negligible — no injury |
| 2 | Unlikely | 2 | Minor — first-aid injury |
| 3 | Possible | 3 | Moderate — medical treatment / lost time |
| 4 | Likely | 4 | Major — serious injury |
| 5 | Almost certain | 5 | Catastrophic — fatality or multiple serious injuries |

The two numbers multiply to a score from 1 to 25, grouped into bands. The banding below is the documented scheme used in this project's schema — adapt it to your organisation's own matrix if it differs:

| Risk score | Band | Typical response |
|------------|------|------------------|
| 1–4 | Low | Monitor; manage through routine procedures. |
| 5–9 | Medium | Plan corrective actions within a defined timeframe. |
| 10–16 | High | Prioritise corrective actions; consider interim controls. |
| 17–25 | Extreme | Act immediately; consider stopping or restricting the activity until controlled. |

Two scores are produced for every report:

- **Initial risk** — the risk as reported, with whatever controls already exist.
- **Provisional residual risk** — the estimated risk *if* the recommended corrective actions are implemented. "Provisional" matters: it is an AI estimate, and the reviewer must confirm it once controls are actually in place.

### The hierarchy of controls

Not all controls are equal. The hierarchy ranks them from most to least effective, and the prompt instructs Gemini to recommend actions in this order:

| Priority | Control type | What it means | Example (forklift–pedestrian) |
|----------|--------------|---------------|-------------------------------|
| 1 | **Elimination** | Remove the hazard entirely | Redesign the route so forklifts and pedestrians never share the aisle |
| 2 | **Substitution** | Replace with something less hazardous | Use a smaller pallet truck for that task instead of a forklift |
| 3 | **Engineering controls** | Physically separate people from the hazard | Pedestrian barriers, marked walkways, one-way traffic system |
| 4 | **Administrative controls** | Change how people work | Speed limits, spotters/banksmen, training, signage, permits |
| 5 | **PPE** | Protect the individual | High-visibility vests, safety footwear |

PPE is the last resort, not the first answer. A good assessment works down this list and only relies on the lower levels where the higher ones are not reasonably practicable.

## Data Model: Google Sheets Schema

Each submission becomes **one row with 28 columns**. The table below lists the actual 28 columns written by the workflow: the first columns preserve the original report, the middle columns hold the AI analysis as individual values, and the final column carries the review status. The same schema is provided as a CSV in [`docs/google-sheets-schema.csv`](docs/google-sheets-schema.csv) so you can recreate the sheet quickly.

| # | Column | Purpose | Example |
|---|--------|---------|---------|
| 1 | `Submitted At` | Date/time the form was submitted | `2026-12-16 09:30` |
| 2 | `Reported By` | Person who submitted the report | `Example Reporter` |
| 3 | `Inspection Location` | Where the hazard was observed | `Loading bay` |
| 4 | `Department or Work Area` | Department or operational area | `Warehouse` |
| 5 | `Inspection Date` | Date of the inspection | `2026-12-16` |
| 6 | `Hazard Category` | Category of hazard reported | `Vehicle / pedestrian` |
| 7 | `Observation Details` | Reporter's description of what was observed | `Forklift reversing near pedestrian walkway` |
| 8 | `Immediate Action Taken` | Action already taken at the time of reporting | `Area cordoned off` |
| 9 | `AI Analysis` | Full AI assessment text | `(full narrative assessment)` |
| 10 | `Work Activity` | Activity taking place when the hazard was seen | `Forklift loading pallets` |
| 11 | `Existing Control Measures` | Controls already in place, as reported | `Painted walkway, hi-vis vests` |
| 12 | `Number of People Exposed` | How many people are exposed | `6` |
| 13 | `Frequency of Activity` | How often the activity occurs | `Daily` |
| 14 | `Exposure Duration` | How long people are exposed | `Full shift` |
| 15 | `Likelihood Score` | Initial likelihood score (1-5) | `4` |
| 16 | `Likelihood Justification` | Why that likelihood score was given | `Shared route, no physical barrier` |
| 17 | `Severity Score` | Initial severity score (1-5) | `5` |
| 18 | `Severity Justification` | Why that severity score was given | `Potential fatal crush injury` |
| 19 | `Initial Risk Score` | Likelihood x severity (1-25) | `20` |
| 20 | `Initial Risk Level` | Initial risk band | `High` |
| 21 | `Corrective Actions` | Recommended actions, in hierarchy-of-controls order | `Install barriers; marked walkways; traffic plan` |
| 22 | `Action Priority` | Priority for the corrective actions | `High` |
| 23 | `Residual Likelihood` | Provisional residual likelihood (1-5) | `2` |
| 24 | `Residual Severity` | Provisional residual severity (1-5) | `5` |
| 25 | `Residual Risk Score` | Provisional residual score (1-25) | `10` |
| 26 | `Residual Risk Level` | Provisional residual risk band | `Medium` |
| 27 | `Missing Information` | Information the AI could not determine | `Forklift speed limit not stated` |
| 28 | `Review Status` | Workflow status; starts as Pending HSE Review | `Pending HSE Review` |

These are the actual 28 column names used by the workflow's Append Row node. Examples in this table are illustrative, not records from a real workplace.

## Gemini Prompt Design

The quality of the assessment depends heavily on the prompt. Connecting an AI model to an automation tool is only one part of the work — prompt design, output validation, risk scoring, and data mapping matter just as much.

The prompt used in this project follows these principles:

1. **Give the model a role and a boundary.** It is told it is assisting with a *preliminary* assessment for logistics/transport/industrial operations, and that a competent HSE professional will review its output.
2. **Define the method.** The 5×5 matrix, the score bands, and the hierarchy of controls are spelled out, so scoring is consistent from report to report.
3. **Require structured JSON.** Every field the spreadsheet needs is named in the prompt, so the JavaScript step can parse and map values reliably.
4. **Force honesty about gaps.** The model must list missing information instead of inventing details it was not given.
5. **Ban invented facts.** If the report does not say it, the model must not assume it (for example, it must not assume training records, permits, or maintenance history exist).

A full template you can adapt is in [`docs/gemini-prompt-template.md`](docs/gemini-prompt-template.md). In outline:

```text
You are an HSE assistant supporting a preliminary workplace risk assessment
in logistics, transport, or industrial operations. A competent HSE
professional will review and approve the final assessment.

Analyse the hazard/inspection report below. Identify the hazards, possible
consequences, and people at risk. Score initial likelihood and severity
(1-5 each) using the 5x5 risk matrix. Recommend corrective actions in
hierarchy-of-controls order (elimination, substitution, engineering,
administrative, PPE). Estimate provisional residual likelihood and severity
if the actions are implemented. List any missing information instead of
guessing. Do not invent facts that are not in the report.

Return ONLY valid JSON matching this schema:
{
  "identified_hazards": "...",
  "possible_consequences": "...",
  "people_at_risk": "...",
  "likelihood_initial": 1,
  "severity_initial": 1,
  "recommended_corrective_actions": "...",
  "hierarchy_of_controls_summary": "...",
  "likelihood_residual": 1,
  "severity_residual": 1,
  "missing_information": "...",
  "ai_full_report": "..."
}

Report:
{{ form fields inserted here }}
```

> This is a **template to adapt**, not a copy of any private prompt. Tune the wording, scales, and bands to your organisation's own risk matrix and terminology, and test it against scenarios you understand well before relying on it.

## JavaScript Processing

Gemini returns JSON, but raw model output is not always clean — it may be wrapped in Markdown code fences, contain numbers as strings, or occasionally miss a field. The JavaScript Code node exists to make the output safe to store:

- Extract and parse the JSON from the model's response.
- Organise the AI-generated fields into a consistent record.
- Combine the AI results with the original form data (reporter, location, description, and so on).
- Calculate/confirm derived values such as risk score (likelihood × severity) and band.
- Prepare the 28 fields in the exact order/names the Google Sheets node maps to columns.
- Set `review_status` to `Pending HSE Review`.

Illustrative snippet (adapt to your node inputs and field names):

```javascript
// Illustrative example — adapt field names to your workflow.
const form = $('Form Trigger').first().json;
let raw = $input.first().json.text ?? $input.first().json.output ?? '';

// Strip Markdown code fences if the model added them
raw = raw.replace(/```json|```/g, '').trim();

let ai;
try {
  ai = JSON.parse(raw);
} catch (e) {
  throw new Error('Gemini did not return valid JSON: ' + e.message);
}

const band = (score) =>
  score >= 17 ? 'Extreme' : score >= 10 ? 'High' : score >= 5 ? 'Medium' : 'Low';

const li = Number(ai.likelihood_initial);
const si = Number(ai.severity_initial);
const lr = Number(ai.likelihood_residual);
const sr = Number(ai.severity_residual);

return [{
  json: {
    submission_id: form.submission_id,
    submitted_at: new Date().toISOString(),
    reporter_name: form.reporter_name,
    location: form.location,
    work_activity: form.work_activity,
    hazard_description: form.hazard_description,
    exposure_information: form.exposure_information,
    existing_controls: form.existing_controls,
    identified_hazards: ai.identified_hazards,
    possible_consequences: ai.possible_consequences,
    people_at_risk: ai.people_at_risk,
    likelihood_initial: li,
    severity_initial: si,
    risk_score_initial: li * si,
    risk_band_initial: band(li * si),
    recommended_corrective_actions: ai.recommended_corrective_actions,
    hierarchy_of_controls_summary: ai.hierarchy_of_controls_summary,
    likelihood_residual: lr,
    severity_residual: sr,
    risk_score_residual: lr * sr,
    risk_band_residual: band(lr * sr),
    missing_information: ai.missing_information,
    ai_full_report: ai.ai_full_report,
    review_status: 'Pending HSE Review',
    reviewer_name: '',
    final_assessment_decision: '',
  },
}];
```

Key point: **validate before you store.** If the JSON does not parse or a score is outside 1–5, the workflow should fail loudly (so a human notices) rather than silently writing a broken row into the safety record.

## Import the Workflow

A sanitized export of the actual workflow is included at [`workflow/ai-hse-report-assistant.json`](workflow/ai-hse-report-assistant.json). Credential references, the original spreadsheet ID, and instance identifiers have been removed, so you must connect your own accounts after importing:

1. In n8n, create a new workflow and choose **Import from File**, then select `workflow/ai-hse-report-assistant.json`.
2. Open the **Message a model** (Google Gemini) node and connect your own Gemini credential, created in n8n's Credentials store with your own API key. Never paste an API key into the workflow or this repository.
3. Open the **Append row in sheet** (Google Sheets) node, connect your own Google Sheets credential, and select your own spreadsheet and sheet tab (the exported spreadsheet ID is replaced with `YOUR_SPREADSHEET_ID`).
4. Check the column mapping against the [28-column schema](#data-model-google-sheets-schema), test with a sample report, and only then publish/activate the workflow.

The import gives you the exact form, prompt, JavaScript, and sheet mapping used in this project. The [Setup Guide](#setup-guide) below explains how to rebuild it from scratch or adapt it.

---

## Setup Guide

Follow these steps to rebuild the system in your own n8n instance.

### Prerequisites

- An [n8n](https://n8n.io/) instance (n8n Cloud or self-hosted) where you can create workflows and credentials.
- A Google account with access to Google Sheets.
- A Google Gemini API key (from Google AI Studio).
- Basic familiarity with n8n nodes and spreadsheet columns. No coding is required beyond pasting the JavaScript snippet and adapting field names.

> **🔐 Secrets:** Never hardcode your Gemini API key in the workflow, the prompt, this repository, or a screenshot. Store it in n8n's **Credentials** store and reference the credential from the node. Never commit `.env` files or credential exports to Git — see the included `.gitignore`.

### Step 1 — Create the Google Sheet

1. Create a new Google Sheet, for example `HSE Inspection and Risk Assessments`.
2. Rename the first tab to something clear, for example `Assessments`.
3. Add the 28 column headers from the [schema](#data-model-google-sheets-schema) (or import [`docs/google-sheets-schema.csv`](docs/google-sheets-schema.csv) to get the field list).
4. Freeze the header row (View → Freeze → 1 row) so it stays visible while scrolling.
5. Decide who can access the sheet. It will contain safety reports and possibly personal data — restrict it to the people who need it (see [Privacy](#privacy-and-data-considerations)).

### Step 2 — Create the n8n workflow and form

1. In n8n, create a new workflow, for example `AI HSE Inspection and Risk Assessment`.
2. Add a **Form Trigger** node. This generates the online form workers and HSE officers will use.
3. Add form fields matching the report data you want to collect. A sensible starting set:
   - Reporter name (text)
   - Reporter role (text or dropdown: Worker, Supervisor, HSE Officer, Other)
   - Department / area (text or dropdown)
   - Location (text)
   - Work activity (text)
   - Hazard description (long text — prompt users: *what did you see, where exactly, and what could happen?*)
   - Exposure information (long text — *who is exposed, how many people, how often?*)
   - Existing controls (long text — *what is already in place?*)
4. Note the exact field names n8n generates; you will reference them in the prompt and the JavaScript node.

### Step 3 — Connect Google Gemini

1. Get a Gemini API key from Google AI Studio.
2. In n8n, go to **Credentials** and create the Google Gemini credential, pasting the API key there — nowhere else.
3. Add the **Google Gemini** node after the Form Trigger and select that credential.
4. Paste your adapted prompt (start from [`docs/gemini-prompt-template.md`](docs/gemini-prompt-template.md)) and insert the form fields into the prompt using n8n expressions, so each submission's answers are included in the analysis request.

### Step 4 — Add the JavaScript processing node

1. Add a **Code** node after the Gemini node.
2. Paste the JavaScript (start from the [illustrative snippet](#javascript-processing)) and adapt the field names to your form and prompt schema.
3. Make sure it outputs one item whose JSON keys match your 28 spreadsheet columns.

### Step 5 — Connect Google Sheets

1. Add a **Google Sheets** node after the Code node and connect your Google account credential in n8n.
2. Select your spreadsheet and the `Assessments` tab.
3. Set the operation to **Append Row** (append a new row for each submission).
4. Map each of the 28 columns to the matching field from the Code node output.
5. Confirm `Review Status` is written as `Pending HSE Review`.

### Step 6 — Test before you publish

1. Use n8n's test execution and submit the form yourself with a scenario you understand well (start with the three in [Testing](#testing) / [`examples/sample-scenarios.md`](examples/sample-scenarios.md)).
2. Check every node: form data captured correctly → Gemini returned valid JSON → JavaScript parsed and mapped correctly → one correct row appeared in the sheet.
3. Read the AI assessment critically. Are the hazards right? Is the score defensible? Are the controls in hierarchy order? Did it invent anything?
4. Fix prompt wording, field names, or mapping, and re-test. Repeat for all three scenarios.

### Step 7 — Publish / activate

1. When testing passes, **publish/activate** the workflow in n8n so the form link is live for real submissions.
2. Share the form link (or a QR code pointing to it) with workers and HSE officers.
3. Agree the human process around it: who reviews new rows, how quickly, how missing information is chased, and how approved actions are tracked to completion. The automation ends at "Pending HSE Review" — your safety management process must take it from there.
4. Version your changes. (This project reached **Version 2.0** after testing and refinement; keep a note of what changed in each version you publish.)

## Usage Walkthrough

**For the person reporting:**

1. Open the form link (for example from a QR code in the warehouse).
2. Fill in who you are, where the hazard is, what activity is happening, what you saw, who is exposed, and what controls already exist. Be specific — the AI can only assess what you describe.
3. Submit. You are done; the assessment is drafted and stored automatically.

**For the HSE reviewer:**

1. Open the Google Sheet and filter `review_status` to `Pending HSE Review`.
2. Read the original report first, then the AI's analysis (`ai_full_report` and the individual fields).
3. Check the `missing_information` column and go verify those points — physically, if needed.
4. Correct any hazards, scores, or actions the AI got wrong. Confirm the residual risk estimate is realistic.
5. Record your name in `reviewer_name`, your final decision in `final_assessment_decision`, and update `review_status` (for example to `Approved`, `Approved with changes`, or `Rejected — see notes`).
6. Track the agreed corrective actions to completion through your normal safety process.

## Worked Example

> The following is an **example** to show the shape of the data end to end. It is not a record from a real workplace.

**Scenario:** Forklift–pedestrian safety in a warehouse.

**Sample form submission (input):**

| Field | Example value |
|-------|---------------|
| Reporter role | Warehouse Operative |
| Department / area | Warehouse |
| Location | Aisle 4, near loading bay |
| Work activity | Forklift loading pallets onto racking |
| Hazard description | Forklift reversing out of Aisle 4 into the pedestrian walkway without a spotter; pedestrians walk behind it to reach the packing area. |
| Exposure information | Around 10 pedestrians per shift use the walkway; forklift movements throughout the shift. |
| Existing controls | Painted pedestrian walkway; hi-vis vests worn. |

**Sample assessment (output shape):**

| Field | Example value |
|-------|---------------|
| Identified hazards | Vehicle–pedestrian collision during reversing |
| Possible consequences | Crush injury; fatality |
| People at risk | Pedestrians using the walkway; forklift operator |
| Initial likelihood / severity | 4 / 5 |
| Initial risk score / band | 20 / Extreme |
| Recommended corrective actions | Eliminate shared route if layout allows; install pedestrian barriers and a one-way traffic system (engineering); designated crossing points, reversing spotter for peak periods, refresher training (administrative); hi-vis and safety footwear (PPE) |
| Hierarchy summary | Elimination, Engineering, Administrative, PPE |
| Provisional residual likelihood / severity | 2 / 5 |
| Provisional residual score / band | 10 / High |
| Missing information | Forklift speed limit and whether it is enforced; lighting levels in Aisle 4; whether reversing alarms/cameras are fitted |
| Review status | Pending HSE Review |

Note how severity stays at 5 in the residual estimate: barriers and traffic management make a collision **less likely**, but if one still happens it could still be fatal. That is exactly the kind of judgement the human reviewer must sanity-check.

More examples are in [`examples/sample-scenarios.md`](examples/sample-scenarios.md).

## Testing

The workflow was tested end to end with three scenarios representative of logistics and industrial work:

| # | Scenario | What it exercises |
|---|----------|-------------------|
| 1 | **Forklift and pedestrian safety** | Vehicle movement, shared routes, high-severity scoring, engineering controls (barriers, segregation) |
| 2 | **Damaged electrical cable** | Electrical hazard identification, isolation/lockout-type controls, missing-information flags (e.g. whether the cable is live) |
| 3 | **Manual handling** | Ergonomic/musculoskeletal risk, task redesign and mechanical aids versus training/PPE |

For each scenario, the following were checked:

- The AI analysis identified sensible hazards, consequences, and people at risk.
- Risk scores were calculated correctly from likelihood × severity and banded consistently.
- Corrective actions followed the hierarchy of controls rather than jumping straight to PPE.
- The JavaScript processing parsed the JSON and combined it correctly with the form data.
- The spreadsheet mapping wrote every value into the correct column, with status `Pending HSE Review`.

After testing, **Version 2.0** was published.

If you rebuild this system, repeat these tests in your own environment and add scenarios from your own workplace. Treat any surprising AI output as a prompt-design problem to fix — and as a reminder of why human review is mandatory.

## Limitations

Be clear-eyed about what this system cannot do:

- **It only knows what the report says.** A vague or incomplete report produces a vague or wrong assessment. Garbage in, garbage out.
- **AI can be wrong.** Gemini may miss hazards, overstate or understate risk, recommend impractical controls, or phrase things with more confidence than it deserves. Output validation and human review are not optional extras.
- **It cannot inspect.** It cannot see the workplace, test equipment, measure noise or lighting, or talk to the people doing the job. Physical inspection remains essential.
- **Scores are estimates.** Likelihood and severity judgements — human or AI — involve subjectivity. The matrix makes them consistent, not infallible.
- **Residual risk is provisional.** It assumes recommended actions are implemented properly. Someone must verify that they were, and re-assess.
- **It is not a safety management system.** It supports reporting and preliminary assessment. It does not manage permits, training records, incident investigation, legal compliance, or action tracking beyond the spreadsheet.
- **Model behaviour can change.** AI providers update models; output style and quality may shift. Re-test after changes.
- **Language and literacy matter.** The form and prompt assume reporters can describe hazards in writing. Consider how your workforce actually communicates before deploying.

## Privacy and Data Considerations

Safety reports can contain personal data (names, roles, locations, sometimes health-related details after an incident). Handle them responsibly:

- **Collect the minimum.** Only ask for fields the assessment genuinely needs.
- **Restrict access.** Limit the Google Sheet and the n8n workflow to people with a legitimate need. Review sharing settings regularly.
- **Know where data goes.** Report text is sent to Google Gemini for analysis and stored in Google Sheets. Make sure this fits your organisation's data-protection obligations and policies, and tell reporters how their submissions are used.
- **Protect credentials.** Gemini API keys and Google account access live in n8n credentials — never in code, prompts, screenshots, or Git. Use the included `.gitignore`.
- **Retention.** Decide how long reports are kept, in line with your safety record-keeping requirements, and delete or archive accordingly.
- **No blame culture.** If workers fear reports will be used against them, they will stop reporting. Use the data to fix hazards, not to punish reporters.

## Troubleshooting

| Symptom | Likely cause | What to check |
|---------|--------------|---------------|
| Form submits but nothing reaches Gemini | Workflow not active, or Form Trigger not connected | Publish/activate the workflow; check node connections; run a test execution |
| Gemini node errors with authentication failure | Missing/invalid API key credential | Re-create the credential in n8n with a valid Gemini API key; never paste the key into the prompt |
| JavaScript node throws "not valid JSON" | Model returned prose or Markdown-fenced output | Strengthen the prompt ("Return ONLY valid JSON"); keep the code-fence stripping and error handling in the Code node |
| Scores missing or outside 1–5 | Prompt schema not followed, or numbers returned as text | Restate the schema and ranges in the prompt; coerce with `Number(...)` and validate range in JavaScript |
| Row appears in Sheets with blank/shifted columns | Column mapping mismatch | Compare Code node output keys with the 28 sheet headers, one by one |
| Duplicate rows for one submission | Form submitted twice, or workflow executed twice | Check execution history; consider a unique `submission_id` and deduplication |
| Assessment is generic or misses the main hazard | Report too vague, or prompt too weak | Improve form guidance text ("what, where, who is exposed"); sharpen prompt instructions; add worked examples to the prompt |
| Recommended actions jump straight to PPE | Hierarchy instruction not explicit enough | Spell out the hierarchy order in the prompt and require actions grouped by level |
| Reviewers cannot see new rows | Sheet sharing/permissions | Check Google Sheets sharing and that reviewers filter on `review_status` |

## Roadmap

Ideas for future versions — contributions and suggestions welcome:

- **Photo uploads** on the form, with the image stored alongside the report for the reviewer.
- **Notifications** (email/chat) to the HSE team when a new `Pending HSE Review` row arrives, with escalation for Extreme-band risks.
- **Action tracking:** owner and due-date columns, overdue highlighting, and closure verification.
- **Dashboard:** counts by band, area, and hazard type; repeat-hazard detection over time.
- **Stronger validation:** schema checks on every AI field, automatic retry or human alert on invalid output.
- **Localisation:** form and prompt in the languages your workforce actually uses.
- **Integration** with existing safety management or maintenance systems instead of (or in addition to) Sheets.
- **Evaluation set:** a library of test scenarios with expected assessments, re-run whenever the prompt or model changes.

## Contributing

Issues, ideas, and pull requests are welcome — especially:

- Prompt improvements that produce more consistent, better-ordered assessments.
- Additional test scenarios from logistics, transport, and industrial settings.
- Validation and error-handling improvements in the JavaScript step.
- Documentation fixes and clearer explanations for non-HSE readers.

Please do not include real workplace reports, personal data, API keys, or credential files in issues or pull requests. Use invented example data, clearly labelled as such.

## Author

**Omotolani Akangbe** — HSE Assistant based in Lagos, Nigeria, working in logistics/shipping safety and building practical AI automation tools for workplace safety.

This project combines hands-on HSE experience with AI and workflow-automation skills. The biggest lesson from building it: connecting an AI model to an automation tool is only one part of the work — prompt design, output validation, risk scoring, and data mapping are where the real engineering happens.

## License

This project is released under the [MIT License](LICENSE). You are free to use, adapt, and build on it — but remember the safety disclaimer at the top: any assessment this system drafts must be reviewed and approved by a competent HSE professional before it is acted on.
