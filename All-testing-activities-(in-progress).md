📋 Requirements & Planning
🔴🟠🟡🟢🔵🟣
- review requirements (🟢 +skill)
- write requirements (🟡 need skill)
- write acceptance criteria (🟡 need skill)
- foresee edge cases (⚪ - no need)
- risk analysis (? likely no need)
- test strategy (⚪, no need, too vague)
- test plan (⚪, no need, too context dependent)
- define DOR, DOD (need to test)
- shift left (?)
- estimating (likely no need)
- test cases review (?)

🗂️ Project context sources
- docs (readme, wiki, confluence, etc.) (🟡 need skill)
- codebase (source code, multiple repos, app/tests) (🟡 need skill)
- existing test cases (Testomat.io, etc.) (🟡 need skill)
- design (figma, miro, etc.) (🟡 need skill)
- architecture
- diagrams/maps
- app links
- dev repos
- processes
- standards
- branching strategy

💻 Development
- force TDD
- code review (🟡 need skill)
- static code analysis (🟡 need skill)
- unit/integration tests
- map code (MR/PR) to requirements and test cases (to find implementation gaps before "testing")

🎨 Design
- design review
- compare: design vs requirements vs implemented code (PR/MR) vs test cases

✍️ Test design
- write check-list (🟢 +skill)
- write test cases (🟢 +skill)
- improve test cases
- deduplication (🟢 +skill)
- coverage gaps
- non-functional tests
- security tests
- performance tests
- traceability matrix
- state transition diagram, decision tree, etc.
- API/schema validation
- select devices, browsers, OS, etc.
- define and remove obsolete tests
- update tests after requirements/code changes

🧪 Testing
- scope, regression
- levels (pyramid) (🟡 need skill)
- what to automate
- quality gates
- ISO standards
- report bugs (duplicate detection, prioritization, severity)
- failures clustering

📊 Reporting/metrics
- analyze existing bugs
- reporting testruns/notifications
- metrics (e.g. defects per feature, defects per release, feature release time)
- pass/fail trends over time
- flakiness rate, top flaky tests
- defect density, defect age, reopen rate
- defect leakage / escaped defects (found in prod vs caught before)
- time to detect / time to fix
- coverage metrics: requirements coverage, code coverage, automation coverage %
- automation progress (manual vs automated ratio)
- test execution time trends, slowest tests
- run duration / CI cost per run
- test case effectiveness (defects found per test, tests that never fail)
- root cause breakdown (product bug vs test bug vs environment)
- regression cycle burndown
- compare runs across branches, releases, environments
- executive summaries for stakeholders
- test debt: obsolete, skipped, quarantined tests count
- risk-based analytics (predict what to test from change history)

🤖 Test automation
- automate test cases (🟢 +skill)
- Page Object Model (POM)
- healing failed/flaky (🟢 +skill)
- refactoring
- make tests look like scenario (list of clear steps), not like code sheet
- framework migration
- explorbot (🟢 +skill)
- secrets and test data management
- selecting locators
- setup git rules (protected branch, code review etc)
- setup linter/formatter

🚀 CI/CD
- setup CI/CD (🟢 +skill) (🟡 needs testing)
- optimize
- parallelize/shard
- set quality gates
- bind to development pipeline

📦 Release
- release strategy
- environments and scopes

🚫 Bad practices
- testing start when feature is ready (too late)
- test data: generated over hardcoded
- sleep in automated tests
...

## Phases

1. Analysis & Planning
- gather context
- requirements analysis
- test strategy/plan
- scope, test levels

2. Test Design (Management)
- test cases
- check-list

3. Test Execution, Automation

4. Reporting, CI/CD & Quality gates

5. Metrics, Release, Analytics


<img width="1280" height="739" alt="image" src="https://github.com/user-attachments/assets/13dd2ec0-5b80-4ca3-aacc-fc914538da8b" />

