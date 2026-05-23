# JMeter Validation Checklist

---

# Purpose

This checklist defines the validation gates for WIS JMeter `.jmx` performance test scripts generated manually, by Copilot, or by an AI-assisted workflow.

A `.jmx` file should not be treated as ready until it passes this checklist.

---

# Validation Status

| Field | Value |
|---|---|
| Journey ID | TODO |
| Journey Name | TODO |
| JMX File Name | TODO |
| Reviewer | TODO |
| Review Date | TODO |
| Environment Tested | TODO |
| Status | Draft / Review / Approved / Rejected |

---

# 1. Source Alignment

- [ ] Journey exists in `journey-definitions.md`
- [ ] Journey ID matches the approved journey definition
- [ ] Journey name matches the approved journey definition
- [ ] Business flow matches the approved user journey
- [ ] APIs used match the logical API names in the journey definition
- [ ] No extra endpoints have been added without reason
- [ ] No required journey steps are missing
- [ ] Any assumptions are documented as TODO or review notes

---

# 2. JMeter Structure Validation

- [ ] `.jmx` opens successfully in Apache JMeter
- [ ] XML is valid and not corrupted
- [ ] All `&` characters in script content are escaped as `&amp;` (especially `&&` → `&amp;&amp;`)
- [ ] Test Plan name is clear and meaningful
- [ ] Thread Groups represent business journeys
- [ ] Reusable modules are implemented as Test Fragments
- [ ] Module Controllers are used to call reusable Test Fragments
- [ ] No broken Module Controller references
- [ ] No missing Test Fragments
- [ ] No duplicate copies of the same HTTP request across journeys

---

# 3. Naming Standards Validation

- [ ] Journey Thread Group follows format: `J### - Journey Name`
- [ ] Transaction Controllers follow format: `TC## - Step Name`
- [ ] Test Fragments follow format: `TF: Action Name`
- [ ] Module groups are named by API/service area
- [ ] Sampler names are meaningful and include business context
- [ ] No unclear names such as `HTTP Request 1`, `Sampler 2`, or `Test`

---

# 4. Environment Configuration Validation

- [ ] No hardcoded UI environment URLs inside journey logic
- [ ] No hardcoded API environment URLs inside journey logic
- [ ] No hardcoded localhost URLs unless used only in a Development properties file
- [ ] API base URLs use environment variables such as `${DemographicsBaseUrl}`
- [ ] UI base URL uses `${uiBaseUrl}`
- [ ] Environment can be switched using a property file
- [ ] Alpha, Stage, Development, and Cloud environments can be supported without editing the `.jmx`
- [ ] No local user paths such as `C:/Users/...` exist in the `.jmx`

---

# 5. Endpoint Configuration Validation

- [ ] Logical API names match the UI appsettings model
- [ ] Endpoint paths are relative to the correct API base URL
- [ ] Demographics requests use `${DemographicsBaseUrl}`
- [ ] WIS API requests use `${WisApiBaseUrl}`
- [ ] Location requests use `${LocationsBaseUrl}`
- [ ] Cohort requests use `${CohortBaseUrl}`
- [ ] Vaccination History requests use `${VaccinationHistoryBaseUrl}`
- [ ] Vaccination Scheduling requests use `${VaccinationSchedulingBaseUrl}`
- [ ] Vaccine Stock requests use `${VaccineStockManagementBaseUrl}`
- [ ] Notification requests use `${NotificationBaseUrl}`
- [ ] Recommendations requests use `${RecommendationsBaseUrl}`

---

# 6. API Contract Validation

- [ ] HTTP methods match API controller/OpenAPI definition
- [ ] Route paths match API controller/OpenAPI definition
- [ ] Query string parameters are correct
- [ ] Request body matches expected DTO/model
- [ ] Required headers are included
- [ ] Content-Type is correct for POST/PUT/PATCH requests
- [ ] Expected response shape is understood
- [ ] Any uncertain API contract is marked as TODO

---

# 7. Authentication Validation

- [ ] No static bearer token is hardcoded
- [ ] Token generation is performed dynamically where required
- [ ] Token is stored as `${token}`
- [ ] Authorization header uses `Bearer ${token}`
- [ ] Token generation module is reusable
- [ ] Secured API requests include Authorization header
- [ ] Unauthorized scenarios intentionally omit or invalidate token
- [ ] Token extraction logic is validated

---

# 8. Test Data Validation

- [ ] Required CSV files exist under `jmeter/data`
- [ ] CSV headers match JMeter variable names
- [ ] Test data variables resolve correctly
- [ ] No sensitive or production-identifiable data is used without approval
- [ ] No hardcoded NHS numbers are used except approved smoke-test data
- [ ] Data supports multiple users/iterations
- [ ] CSV recycle/stop behaviour is appropriate for the test type
- [ ] Test data exists in the target environment

---

# 9. Payload Validation

- [ ] Complex JSON payloads are stored under `jmeter/payloads`
- [ ] Payload files are referenced using relative paths
- [ ] No local absolute file paths are used
- [ ] Payload fields match API DTO/model
- [ ] Dynamic values are parameterised where required
- [ ] Payloads are valid JSON
- [ ] Create/update payloads are safe for the test environment

---

# 10. Assertion Validation

- [ ] Every API request has a response status assertion
- [ ] Every key API request has a response body/business assertion
- [ ] Patient search validates patient result structure
- [ ] Patient-specific journeys validate returned NHS number where possible
- [ ] Not found journeys validate empty result set
- [ ] Unauthorized journeys validate 401 response
- [ ] Create/update journeys validate success response or persisted change
- [ ] Assertions have meaningful failure messages
- [ ] Assertions do not mask real failures

---

# 11. Transaction and Timing Validation

- [ ] Business steps are wrapped in Transaction Controllers
- [ ] Transaction names are meaningful
- [ ] Transaction Controller parent sample setting is appropriate
- [ ] Think time is included where realistic user behaviour requires it
- [ ] Think time is configurable using properties
- [ ] Users, ramp-up, duration, and loop count are configurable
- [ ] Script can run with 1 user / 1 loop for smoke testing
- [ ] Script can scale users without editing the `.jmx`

---

# 12. Reusability Validation

- [ ] Reusable API requests are implemented once
- [ ] Reusable requests are called through Module Controllers
- [ ] Variables are passed into reusable modules cleanly
- [ ] No duplicated token generation logic across journeys
- [ ] No duplicated common API calls across journeys
- [ ] Common setup is centralised
- [ ] JMX follows the approved framework pattern

---

# 13. Reporting Validation

- [ ] JTL output can be generated
- [ ] Summary Report is available for local review
- [ ] Aggregate Report is available for local review
- [ ] Heavy listeners are disabled or removed for real load execution
- [ ] HTML report can be generated from non-GUI execution
- [ ] Report output path is relative and environment-independent

---
~
# 14. Smoke Test Validation

Run smoke test before approval.

Recommended command:

```bash
jmeter -n \
  -t jmeter/journeys/J###_Journey_Name.jmx \
  -q jmeter/environments/alpha.properties \
  -Jusers=1 \
  -JrampUp=1 \
  -JloopCount=1 \
  -l jmeter/reports/J###_smoke.jtl \
  -e \
  -o jmeter/reports/J###_smoke_html
```

Smoke test checks:

- [ ] JMeter starts successfully
- [ ] No XML or JMX load errors
- [ ] Token generated successfully
- [ ] No unresolved variables in requests
- [ ] No DNS/host resolution failures
- [ ] No SSL/certificate blocking issue
- [ ] No unexpected 401/403 responses
- [ ] No unexpected 404 responses
- [ ] Assertions pass
- [ ] JTL file generated
- [ ] HTML report generated

---~

# 15. Performance Readiness Validation

- [ ] Script is suitable for non-GUI execution
- [ ] Script is suitable for Azure VM execution
- [ ] Script can be used against local/cloud environments
- [ ] Script can be used for baseline comparison
- [ ] Thread Group values can be changed externally
- [ ] Script does not depend on JMeter GUI listeners
- [ ] Script does not depend on developer machine paths
- [ ] Script is ready for Azure Load Testing assessment

---

# 16. Security and Data Safety Validation

- [ ] No passwords stored in `.jmx`
- [ ] No secrets committed to repo
- [ ] No bearer tokens committed to repo
- [ ] No sensitive patient data exposed in reports unnecessarily
- [ ] Response body saving is disabled unless debugging
- [ ] Debug listeners are removed or disabled before committing
- [ ] Test data is approved for performance testing

---

# 17. Review Outcome

## Reviewer Notes

```text
TODO: Add review notes here
```

## Issues Found

| Issue | Severity | Owner | Status |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

## Approval Decision

- [ ] Approved
- [ ] Approved with minor changes
- [ ] Rework required
- [ ] Rejected

## Final Sign-off

| Role | Name | Date |
|---|---|---|
| Test Engineer | TODO | TODO |
| Performance Tester | TODO | TODO |
| Test Manager / Lead | TODO | TODO |

---

# J002 - Patient Search: Review

| Field | Value |
|---|---|
| Journey ID | J002 |
| Journey Name | Patient Search |
| JMX File Name | jmeter/journeys/J002_Patient_Search.jmx |
| Reviewer | TODO |
| Review Date | TODO |
| Environment Tested | TODO |
| Status | Draft |

## J002 Generation Checklist

### Source Alignment
- [x] Journey exists in `journey-definitions.md` (J002 - Patient Search)
- [x] Journey ID matches approved definition
- [x] Business flow matches approved user journey (Simple search, NHS Number and 3 demographics)
- [x] API used: `GET ${DemographicsBaseUrl}/PatientsV2` (Demographics API)
- [x] No extra endpoints added without reason
- [x] Advanced Patient Search (POST) correctly excluded from J002 scope
- [x] Screen Read Audit correctly excluded (fires on patient record open, not on search)
- [x] Assumptions documented in `docs/J002_Patient_Search_Generation_Notes.md`

### Structure
- [x] Test Plan name: `J002 - Patient Search`
- [x] HTTP Cookie Manager included
- [x] HTTP Cache Manager included
- [x] HTTP Request Defaults included
- [x] Global Headers (Content-Type: application/json) included
- [x] CSV Data Set uses relative path via `${__P(dataDir,../data)}/patients.csv`
- [x] Thread Groups represent business scenarios
- [x] Transaction Controllers named `TC01`, `TC02`
- [x] Test Fragments in disabled Module groups
- [x] Module Controllers call `TF: Generate Token` and `TF: Get Patients Simple`
- [x] Result Collectors (View Results Tree, Aggregate Report, Summary Report) included
- [x] `[INIT] TG Filter` runTG filter included in all Thread Groups

### Environment
- [x] No hardcoded Alpha/Stage/Development URLs
- [x] No hardcoded bearer tokens
- [x] No local absolute file paths
- [x] Demographics endpoint uses `${DemographicsBaseUrl}/PatientsV2`
- [x] Token endpoint uses `${nadex}` and `${role}` variables
- [x] Thread count uses `${users}`, `${rampUp}`, `${loopCount}`

### Assertions
- [x] All scenarios have HTTP status assertion
- [x] By NHS Number: validates `patients[0].nhsNumber` matches search value
- [x] By 3 Demographics: validates `patients.size() > 0`
- [x] Not Found: validates `patients.size() == 0`
- [x] Unauthorized: validates HTTP 401
- [x] Assertion failure messages are meaningful

### Outstanding Actions
- [ ] Populate `jmeter/data/patients.csv` with valid environment test data
- [ ] Validate `NHSLoginTestHarness` accessible in target environment
- [ ] Run smoke test against Alpha environment
- [ ] Update Status to `Approved` once smoke test passes

---

# J003 - Search and Navigate to Patient Record: Review

| Field | Value |
|---|---|
| Journey ID | J003 |
| Journey Name | Search and Navigate to Patient Record |
| JMX File Name | jmeter/journeys/J003_Search_And_Navigate_To_Patient_Record.jmx |
| Reviewer | TODO |
| Review Date | TODO |
| Environment Tested | TODO |
| Status | Draft |

## J003 Generation Checklist

### Source Alignment
- [x] Journey exists in `journey-definitions.md` (J003 - Search and Navigate to Patient Record)
- [x] Journey ID matches approved definition
- [x] Business flow matches approved user journey (search → navigate → load patient record → load supporting data)
- [x] `GET ${DemographicsBaseUrl}/PatientsV2` used for patient search (TC02)
- [x] `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}/summary` used for patient summary (TC03)
- [x] `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}` used for personal details (TC03) — confirmed from `PatientsV2Controller.GetPatient`
- [x] `POST ${WisApiBaseUrl}/Users/audit/screen-read` used for Screen Read Audit (TC03) — confirmed from `UsersController.AuditScreenRead`, returns 204
- [x] `GET ${LocationsBaseUrl}/Locations` used for supporting data (TC04) — confirmed from `PatientRecord.razor.cs LoadImmunisationLocationLookups`
- [x] No extra endpoints added without source confirmation
- [x] Assumptions documented in `docs/J003_Search_And_Navigate_To_Patient_Record_Generation_Notes.md`

### Structure
- [x] Test Plan name: `J003 - Search and Navigate to Patient Record`
- [x] HTTP Cookie Manager included
- [x] HTTP Cache Manager included
- [x] HTTP Request Defaults included
- [x] Global Headers (Content-Type: application/json) included
- [x] CSV Data Set uses relative path via `${__P(dataDir,../data)}/patients.csv`
- [x] Two Thread Groups: By NHS Number, By 3 Demographics
- [x] Transaction Controllers: TC01 Generate Access Token, TC02 Search Patient, TC03 Load Patient Record, TC04 Load Supporting Patient Record Data
- [x] `GenericController` wrappers group API calls within TC03 and TC04 (pattern from WIS_LoadTest_Template)
- [x] `[INIT] TG Filter` runTG filter included in all Thread Groups
- [x] Transaction label JSR223PreProcessor in all Thread Groups
- [x] NHS Number extracted from search result via JSR223PostProcessor in TG02 (By 3 Demographics) before record load
- [x] Test Fragments defined in disabled module groups: WIS-API MODULES, DEMOGRAPHICS MODULES, LOCATIONS MODULES
- [x] Result Collectors (View Results Tree, Aggregate Report, Summary Report) included

### Environment
- [x] No hardcoded Alpha/Stage/Development URLs anywhere in the JMX
- [x] No hardcoded bearer tokens
- [x] No local absolute file paths
- [x] Demographics endpoints use `${DemographicsBaseUrl}/PatientsV2`
- [x] WIS API endpoint uses `${WisApiBaseUrl}/Users/audit/screen-read`
- [x] Locations endpoint uses `${LocationsBaseUrl}/Locations`
- [x] Token endpoint uses `${nadex}` and `${role}` variables
- [x] Thread count uses `${__P(users,1)}`, `${__P(rampUp,1)}`, `${__P(loopCount,1)}`
- [x] No `intProp` wrapping variable expressions — all configurable numeric fields use `stringProp` with `${__P()}`

### Assertions
- [x] TC02 - Search: HTTP 200, patients array not empty, NHS Number match (TG01); array not empty (TG02)
- [x] TC03 - Summary: HTTP 200, `json.nhsNumber` matches `${nhsNumber}`
- [x] TC03 - Personal Details: HTTP 200, `json.personal.nhsNumber` matches `${nhsNumber}`
- [x] TC03 - Screen Read Audit: HTTP 204 (No Content — correct per `UsersController.AuditScreenRead`)
- [x] TC04 - Locations: HTTP 200, `json.locations.size() > 0`
- [x] All assertions have meaningful failure messages

### Modules Used
| Module | Group | Status |
|---|---|---|
| TF: Generate Token | WIS-API MODULES | Reused (identical to J002) |
| TF: Screen Read Audit | WIS-API MODULES | New — wis-screen header = `WIS App PatientRecord` |
| TF: Get Patients Simple | DEMOGRAPHICS MODULES | Reused (identical to J002) |
| TF: Get Patient Summary | DEMOGRAPHICS MODULES | New |
| TF: Get Patient Personal Details | DEMOGRAPHICS MODULES | New |
| TF: Get Locations | LOCATIONS MODULES | New |

### Outstanding Actions
- [ ] Populate `jmeter/data/patients.csv` with valid environment test data
- [ ] Confirm exact `wis-screen` header value with the WIS development team (`WIS App PatientRecord` assumed from template pattern)
- [ ] Confirm `json.personal.nhsNumber` response shape against live Demographics API response — update assertion key path if structure differs
- [ ] Run smoke test against Alpha environment
- [ ] Update Status to `Approved` once smoke test passes
