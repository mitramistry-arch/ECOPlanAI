# EcoPlan AI

**An AI-powered campus sustainability planner** · Primary: SDG 12 — Responsible Consumption and Production · Secondary: SDG 13 — Climate Action

EcoPlan AI is a local-first prototype for students, sustainability clubs, project coordinators and campus administrators. It helps a campus turn resource concerns into practical actions, track task completion, and explore transparent reduction targets. It is a student project, not an official product or an endorsement by any institution.

## Run on Windows

No build tools, account or paid service are needed for the basic app. The rule-based assistant works without an API key.

1. Download the project folder and extract it if necessary.
2. Double-click `index.html` to open it in a modern browser (Chrome or Edge recommended).
3. If your browser restricts Gemini requests from a local file, use a local server instead. If Python is installed, open Command Prompt in the project folder and run `py -m http.server 8000`, then visit `http://localhost:8000`. Alternatively, use a simple static-file server of your choice.
4. The workspace starts with **labelled demo tasks and resource periods**. Use **Reset demo data** to restore them; this replaces your local changes after confirmation.

For the optional real AI mode, obtain your own Gemini API key from Google AI Studio, open **AI assistant**, and paste it into the key field. When you submit a question, the browser sends the question and instruction prompt directly to Google's Gemini API using `gemini-2.5-flash`. The key is held only in page memory and cleared when the page reloads or you click **Clear key**. Do not put keys in source code. Availability, quotas, browser/network restrictions, Google's terms and any charges are controlled by Google; a key is not needed for the rest of the app. If a request fails, times out or produces invalid output, the app clearly labels its rule-based fallback. Do not enter personal or sensitive information. See Google's current privacy terms before using the external service.

## Folder structure

```text
ECOPlanAI/
├── index.html        # Application shell and task dialog
├── styles.css        # Responsive visual design
├── app.js            # UI, local state, rules, calculator, Gemini integration
├── README.md         # Setup, architecture, responsible AI and demo guide
├── AUDIT.md          # Evidence-based functional and security audit
├── tests/audit.cjs   # Optional browser regression suite
├── docs/screenshots/ # Captures of the running application
└── .gitignore
```

The interface uses system fonts and does not load an external font service. All essential features work without a chart library or other installation. Charts are rendered with HTML and CSS.

## Features and interpretation

- **Dashboard:** task totals, completion rate, weekly completed-task chart, recent activity and a resource-savings card that explicitly says **not measured**. The score is simply `completed tasks ÷ total tasks × 100`, or 0 if there are no tasks; it is not a sustainability impact measurement. Demo items are labelled, and dates are relative to the first run or reset.
- **Task planner & action tracker:** create, edit, delete, filter and complete tasks with category, priority and deadline. The tracker shows category-wise task completion, not verified environmental performance.
- **AI assistant:** natural-language prompt, optional genuine Gemini request, transparent source labels, problem analysis, actions, SDG mappings, benefits, reasons and assumptions. Select checklist items to add them to the planner; selections remain unchanged while navigating during the same session. With no key or a failed request, keyword rules supply the response; they do not understand language like a generative model.
- **Recommendation engine:** deterministic keyword matching. Each recommendation states the problem, action, SDG, expected qualitative benefit and match reason. Unmatched questions receive a generic consumption suggestion.
- **Resource calculator:** record electricity (kWh), water (litres), paper (sheets) and waste (kg) by period. The latest two entries are compared in entry order: `latest − previous`; enter comparable, equal-length periods. A negative change is lower reported usage, **not verified savings**. Delete a period with its × button.
- **Projection:** choose a target percentage from 0 to 100. `potential reduction = latest usage × target / 100`; `target remaining = latest usage − potential reduction`. The target is a goal, not a prediction or measurement. Resource categories are shown separately, never added together as though their units were equivalent.
- **Festival demo:** a separate illustrative example assumes 500 kWh, 2,000 sheets and 10,000 litres with a 10% target. Multiplication gives 50 kWh, 200 sheets and 1,000 litres respectively. These are hypothetical opportunities, not real campus data or guaranteed outcomes.

Data and changes are stored in `localStorage` in the current browser and origin; a different browser, device, file path or local-server origin can have a separate workspace. Clearing browser storage deletes that workspace. Gemini keys, assistant questions and outputs are not persisted. If storage is blocked or full, the app displays a persistent warning and cannot guarantee persistence. Unsaved resource form entries survive navigation within the page, but not a reload; a browser leave warning is requested. Saved changes are synchronized between tabs where browser storage events work, and an open task edit is protected if that task changes in another tab.

## Architecture and AI workflow

```text
Browser UI (HTML + CSS)
       │
       ▼
JavaScript application ───────► localStorage (tasks, resources, activity)
       │
       ├── dashboard / charts / calculator (local calculations)
       ├── recommendation engine (local keyword rules)
       └── assistant question
              │
         API key supplied?
         ┌────┴────┐
        No        Yes ──► HTTPS request to Gemini ──► validate JSON
         │                                      │            │
         │                              error / timeout     valid
         ▼                                      ▼            ▼
       local keyword-based fallback ◄────────────┘      labelled AI plan
         │                                                   │
         └──────────────────────┬────────────────────────────┘
                                ▼
               Show source, reasoning, assumptions and SDGs
                                │
                                ▼
              Human reviews and selects checklist items
                                │
                                ▼
                         Task planner
```

Gemini receives the question and instructions to provide structured, inclusive recommendations without invented quantitative savings. The app validates the response shape and escapes displayed text. It does not send saved tasks or resource records. Model outputs can still be incorrect or include unsupported claims; human review is essential. The rule-based engine matches keywords against prewritten actions and may miss context or match irrelevant words. Its explanations identify the relevant topic; it is not machine learning. There is no backend or server-side key storage.

## Known limitations and optional audit tests

- Live Gemini has **not** been verified in this audit: no valid user key was available. The browser integration may be affected by Google API availability, model access, quotas, CORS, browser policies and internet connectivity. A simulated response is not proof of a live service. The fallback remains available without a key.
- Rule matching is based on keywords rather than true semantic understanding; it may miss context or suggest an irrelevant action. Review all responses, including Gemini output, for accuracy and unsupported claims.
- Data is stored only in the current browser and origin and can be lost if storage is cleared. There is no account, server backup, export, measurement verification, or conflict-free synchronization for simultaneous writes. Avoid editing the same workspace in multiple tabs at exactly the same time. Browser extensions and other software with access to the page can potentially read in-memory keys; use a restricted key and a trusted device.
- A reporting comparison is between the last two entries in entry order. Make periods comparable yourself. Target percentages are illustrative, reset when the calculator is redrawn, and are not forecasts or measured savings.
- Responsive checks were performed in headless Chromium at selected viewport widths; they are not a substitute for testing on physical devices, assistive technologies, or every browser. Windows-specific execution was not tested during the audit.

The application itself does **not** need Node.js. To rerun the optional automated browser audit, install Node.js and a compatible Chromium browser, then from the project folder run:

```bash
npm install --no-save --no-package-lock playwright playwright-core
npx playwright install chromium
python -m http.server 8001
```

In a second terminal run `node tests/audit.cjs`. On Windows replace the server command with `py -m http.server 8001`. If using an existing browser executable, set `CHROMIUM_PATH` to its path; set `ECOPLAN_URL` to change the test server URL. The suite uses a fresh automated browser context and a clearly fake key with intercepted Gemini responses; it does **not** perform a live Gemini test. See [AUDIT.md](AUDIT.md) for the actual run and remaining limits.

## Sample assistant inputs and outputs

Actual Gemini responses vary; the following are examples of the **implemented rule-based mode**, not claims about a live AI response.

- **Input:** “How can my college reduce electricity consumption?”<br>
  **Output:** Problem: unnecessary electricity use. Action: use daylight and switch off unused lights and equipment. Benefit: can reduce avoidable electricity demand. Why: electricity/energy was mentioned. SDG 12 & SDG 13.
- **Input:** “Our college uses too much paper.”<br>
  **Output:** Digital notices and registration, reuse of non-confidential draft paper, accessible digital event registration, and double-sided printing where available. Each item explains its keyword match and qualitative benefit. SDG 12.
- **Festival input:** “Help me organize a college technical festival while reducing electricity consumption, paper waste, and water wastage.”<br>
  **Output:** Rule-based analysis and actions covering electricity, paper, water, waste and consumption, with an editable checklist. The separate hypothetical 10% example is labelled illustrative. If Gemini is enabled, its actual answer will vary and must be reviewed.

## Responsible AI

- **Fairness:** Adapt recommendations to budgets, disability access, infrastructure and local circumstances. Digital-only approaches are not suitable for everyone.
- **Transparency:** AI and rule-based modes are labelled. Recommendations include considered information, reasons and assumptions. Targets show inputs and formulas.
- **Privacy:** No sign-in is required. Tasks, resources and activity stay in local browser storage. Only when a key is provided and a question submitted is that question and the instruction prompt sent to Google. Never submit sensitive information. The API key is in memory, not localStorage; it is sent to Google as an HTTP header to authenticate the request.
- **Ethics:** No fabricated measurements or emissions factors. Hypothetical figures and demo data are distinguished from entered readings. A target is not a claim of impact.
- **Human oversight:** Users review AI and rule-based outputs for correctness, cost, safety, feasibility, accessibility and local collection practices before acting. This tool does not replace an environmental audit.

## Screenshot gallery

These are actual desktop captures of the running application using its illustrative demo workspace. The assistant capture shows the **rule-based fallback**, not a live Gemini response. Resource values and targets are demo figures, not measured environmental savings. In the resource image, the entry form contains an unsaved copy of the labelled current demo period so that all four example inputs are visible.

### Dashboard
![Dashboard with demo metrics, weekly chart, and recent activity](docs/screenshots/01-dashboard.png)

### Task planner
![Demo tasks with categories, priorities, and completion status](docs/screenshots/02-task-planner.png)

### AI assistant
![Assistant question and clearly labelled rule-based suggestions](docs/screenshots/03-ai-assistant.png)

### Sustainability recommendations
![Paper-reduction recommendations and explanations](docs/screenshots/04-sustainability-recommendations.png)

### Resource calculator
![Demo resource entries, period comparison, and target formulas](docs/screenshots/05-resource-calculator.png)

### Action tracker
![Category-wise task completion progress](docs/screenshots/06-action-tracker.png)

### Responsible AI
![Responsible AI principles including transparency, privacy, and human oversight](docs/screenshots/07-responsible-ai.png)

## Screenshots to capture yourself

1. Dashboard with the demo-data label, score, chart and recent activity.
2. Task planner showing categories, priorities and a completed task.
3. AI assistant with the festival question and the **rule-based** or **AI-generated** source label visible.
4. Festival action plan, selected checklist and illustrative assumptions/formulas.
5. Recommendation engine with the paper example and reasons.
6. Resource calculator showing labelled demo periods, comparison and target formulas.
7. Action tracker category progress and the Responsible AI principles.

You can also capture your own screenshots from the running app to show your particular workflow or presentation scenario.

## Three-minute demonstration script

**0:00–0:30 — Problem and SDGs.** “Campus events and everyday activities can waste electricity, water and paper. EcoPlan AI supports SDG 12 and SDG 13 by helping campus communities plan more mindful actions.”

**0:30–1:00 — Dashboard and planner.** “This dashboard uses labelled demo data. The score is task completion, not environmental impact. I can add a task, set a category and deadline, and mark it complete.”

**1:00–1:50 — Assistant and festival.** “I’ll choose the festival example and generate a plan. [Point out the actual source label.] Without a Gemini key this is a rule-based fallback; with a key the question is sent to Gemini. Here are the problem analysis, SDGs, reasons and assumptions. I review the checklist before adding actions to the planner.”

**1:50–2:25 — Resources.** “Here are demo reporting periods and a comparison. This 10% reduction is a target calculated from the entered baseline, not a verified saving. The festival example also shows its hypothetical assumptions.”

**2:25–3:00 — Responsible AI and close.** “The key stays in memory. Local task data is not sent to Gemini. Suggestions should account for different budgets and accessibility needs and must be reviewed by people. EcoPlan AI is a practical starting point for a more resource-conscious campus.”
