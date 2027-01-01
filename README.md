# AI Pipeline Pre-Deployment Audit

An interactive checklist for auditing an AI inference and agent pipeline before it ships. One HTML file, with no build step and no backend.

## Run it

Download `index.html` and open it in a browser.

## What it checks

15 starter checks: 8 Critical, 5 High, 2 Medium.

| Layer | Topics |
|---|---|
| Context and input | Indirect prompt injection, retrieval access control, untrusted data delimiters, PII and secret redaction |
| Model and inference boundary | Sensitive data disclosure, strict output parsing, rate, token and turn limits, log redaction |
| Tool execution and agents | Least-privilege identities, narrow tools, sandboxing and egress control, human approval |
| Memory, state and supply chain | Memory write validation, pinned `safetensors` weights, pinned dependencies and MCP servers |

## Verdict

The first rule that applies wins.

| Verdict | When |
|---|---|
| Blocked – Critical Items Open | A Critical check is failed or pending |
| Action Required | A High or Medium check is failed |
| In Review | A check is still pending |
| Ready for Deployment | Every check is Pass or N/A |

## Features

- Signal-path view that stops at the first layer with an open critical check
- Status, severity and text filters
- Evidence notes for each check, plus custom checks
- Copyable summary and export to Markdown or JSON
- Progress saved in your browser (`localStorage`)

## Limits

- It does not scan or connect to your system. You run each test and record the result.
- Pass and N/A are accepted without evidence.
- Severity ratings are a starting point. Adjust them to your threat model.
- Exports are reports and cannot be imported back.

## Privacy

The page makes no network requests. Your answers stay in your browser.

## Fonts

Barlow, Barlow Condensed and Martian Mono are embedded in `index.html` under the SIL Open Font License 1.1. See `FONT-LICENSES.txt`.
