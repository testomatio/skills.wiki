📋 Requirements & Planning
- review requirements
- write requirements
- write acceptance criteria
- foresee edge cases
- risk analysis
- test strategy
- test plan
- define DOR, DOD
- shift left
- estimating
- test cases review

🗂️ Project context sources
- docs (readme, wiki, confluence, etc.)
- codebase (source code, multiple repos, app/tests)
- existing test cases (Testomat.io, etc.)
- design (figma, miro, etc.)
- architecture
- diagrams/maps
- app links
- dev repos
- processes
- standards
- branching strategy

💻 Development
- force TDD
- code review
- static code analysis
- unit/integration tests
- map code (MR/PR) to requirements and test cases (to find implementation gaps before "testing")

🎨 Design
- design review
- compare: design vs requirements vs implemented code (PR/MR) vs test cases

✍️ Test design
- write check-list
- write test cases
- improve test cases
- deduplication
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
- levels (pyramid)
- what to automate
- quality gates
- ISO standards
- report bugs (duplicate detection, prioritization, severity)
- failures clustering

📊 Reporting/metrics
- analyze existing bugs
- reporting testruns/notifications
- metrics (e.g. defects per feature, defects per release, feature release time)
... MORE analytics

🤖 Test automation
- automate test cases
- Page Object Model (POM)
- healing failed/flaky
- refactoring
- make tests look like scenario (list of clear steps), not like code sheet
- framework migration
- explorbot
- secrets and test data management
- selecting locators
- setup git rules (protected branch, code review etc)
- setup linter/formatter

🚀 CI/CD
- setup CI/CD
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