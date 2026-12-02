# TestPilot-AI

**TestPilot-AI** is an intelligent automated testing assistant powered by AI.  
It analyzes websites, generates Playwright test scripts, executes them,  
and produces human-readable test reports with potential bugs and improvement suggestions.

---

## 🚀 Features
- 🧠 AI-generated test scenarios based on website structure
- ⚙️ Automatic Playwright script creation
- 🧩 One-click test execution and report generation
- 📊 Markdown/HTML formatted test reports
- 🔍 Bug summary with severity level and reproduction steps

---

## 🧭 Project Structure

```
src/
  cli.ts          # (planned) entry point: takes a URL, drives the pipeline
  analyzer.ts     # (planned) reads page structure, finds testable elements
  generator.ts    # (planned) asks the AI model for test scenarios
  runner.ts       # (planned) runs the generated Playwright tests
  reporter.ts     # (planned) writes the Markdown/HTML report
examples/
  generated/      # (planned) sample generated tests + reports
```

## 📋 Status: not built yet

This repo is a plan for now — README only, no code yet.

Planned build order:

1. **CLI skeleton** — `npx testpilot <url>`: fetch the page, list its forms,
   buttons and links.
2. **Analyzer** — turn the page structure into a list of testable flows
   (login, search, checkout, ...).
3. **Generator** — send the flows to an AI model and get back Playwright
   test scripts. Needs an AI API key (set as an environment variable,
   never committed).
4. **Runner + reporter** — run the generated tests headless, write a
   Markdown/HTML report with bugs found, severity and reproduction steps.
5. **Practice examples** — a sample site + generated tests and a report,
   so the workflow can be tried without any setup beyond the API key.

## Run locally

Not runnable yet — see the plan above. Once step 1 lands, this section
will list the install and run commands.
