# Multi-Source ETL & LLM Rubric Evaluator (n8n)

An automated end-to-end data ingestion, schema normalization, and LLM-assisted evaluation pipeline built in **n8n**. It aggregates unstructured listings from multiple external sources via **Apify**, normalizes disparate payloads into a unified 4-field schema, evaluates alignment against a structured rubric using **Google Gemini (JSON output mode)**, and generates formatted **Google Docs** briefs alongside a **Google Sheets** audit log for human-in-the-loop review.

![Workflow Architecture](./architecture.png.png)

---

## Architecture Overview

The workflow is organized into four modular stages:

1. **Ingestion & Normalization:** Triggers parallel Apify scrapers across three distinct data sources (`Source A`, `Source B`, and `Source C`), then maps varying JSON structures into a standardized schema using `Set` (`Normalize Schema`) nodes.
2. **Deduplication & Batching:** Merges all branches, filters out empty or malformed records (`jobUrl` and `jobDescription` validation), deduplicates records by `jobUrl`, and processes items in controlled batches (`batchSize: 5`) to respect downstream API rate limits.
3. **Gemini Structured Scoring:** Evaluates each record against a reference profile and weighted rubric using Gemini with strict JSON output (`match_score`, `qualified`, `reason`). An `If` node routes records meeting the score threshold (`>= 60`) to brief generation, while rejected items loop directly back to `Loop Over Items` to prevent empty-batch stalls.
4. **Automated Output & Logging:** Generates a structured HTML alignment brief via Gemini, creates a Google Doc, injects formatted HTML via the Google Drive v3 `PATCH` endpoint, and appends metadata (`Match Score`, `AI Reason`, `Document URL`, `Sector`, `Experience Level`) to Google Sheets.

---

## Unified Data Schema

To decouple downstream LLM evaluation from source-specific API changes, all incoming records are normalized into four core fields before merging:

| Field | Type | Description |
| :--- | :--- | :--- |
| `jobUrl` | `string` | Unique source URL used as the primary key for deduplication. |
| `jobDescription` | `string` | Combined title, organization, and full unstructured text payload. |
| `sector` | `string` | Industry or category metadata (with fallback to `""`). |
| `experienceLevel` | `string` | Seniority or minimum experience metadata (with fallback to `""`). |

---

## Key Engineering Highlights

* **Resilient Loop Routing:** Wiring the `false` branch of the `If` node back to `Loop Over Items` ensures the batch loop continues cleanly even when all 5 items in a batch fail the relevance threshold.
* **Defensive Schema Mapping:** Uses nullish coalescing (`?? ""`) and optional chaining (`?.`) across normalization nodes to prevent runtime errors when upstream scrapers omit optional fields.
* **Structured LLM-as-a-Judge:** Enforces deterministic JSON output from Gemini so downstream conditional logic and spreadsheet logging can parse `match_score` and `reason` reliably without regex hacks.
* **Rich Document Formatting:** Uses an authenticated `HTTP Request` (`PATCH` with `Content-Type: text/html`) to upload semantic HTML directly into newly created Google Docs.

---

## Tech Stack

* **Orchestration:** n8n (Self-Hosted)
* **Data Ingestion:** Apify API
* **LLM Evaluation & Generation:** Google Gemini API
* **Storage & Output:** Google Docs API, Google Drive API v3, Google Sheets API

---

## Setup & Usage

1. Download `workflow.sanitized.json` and import it into your n8n instance (**Workflows → Import from File**).
2. Configure your own credentials in n8n for:
   * **Apify API**
   * **Google Gemini (PaLM) API**
   * **Google Docs OAuth2** & **Google Sheets OAuth2**
3. Replace the placeholder values in the workflow:
   * `YOUR_GOOGLE_DOC_TEMPLATE_ID` in **Get a document**
   * `YOUR_GOOGLE_DRIVE_FOLDER_ID` in **Create a document**
   * `YOUR_GOOGLE_SHEET_ID` in **Log Audit Metadata**
   * `[INSERT_REFERENCE_PROFILE]` and evaluation criteria in **Gemini Rubric Scorer** and **Generate Alignment Brief**
4. Click **Execute workflow** to run the pipeline.

> **Note:** This repository contains a sanitized portfolio template. All personal profiles, API credentials, and live target URLs have been removed.
