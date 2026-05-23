# J002 - Patient Search: Generation Notes

---

## Summary

This document records the analysis and decisions made when generating the JMeter performance test script for **J002 - Patient Search**.

---

## UI Files Analysed

| File | Purpose |
|---|---|
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientSearch\PatientSearch.razor.cs` | Main Patient Search page code-behind; reveals simple and advanced search entry points |
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientSearch\AdvancedPatientSearch.razor.cs` | Advanced Patient Search page code-behind |
| `WIS_UI_pref\src\NhsWales.Wis.Services\Patient\IPatientService.cs` | Service interface; confirms `GetPatientsAsync` and `GetPatientsAdvancedAsync` signatures |
| `WIS_UI_pref\src\NhsWales.Wis.Services\Patient\PatientService.cs` | Service implementation; shows URL construction and query parameter mapping for `PatientsV2` |

---

## API Repos / Files Analysed

| File | Purpose |
|---|---|
| `Demographics_pref\src\Demographics.Api\Controllers\PatientsV2Controller.cs` | Confirms `GET /PatientsV2` endpoint and `POST /PatientsV2/advanced` endpoint |
| `Performance-Tests\jmeter\templates\WIS_LoadTest_Template.jmx` | Source of truth for JMeter structure; contains `TF: Get Patients(simple)` and `TF: Generate Token` fragments |
| `Performance-Tests\jmeter\environments\alpha.properties` | Environment variables including `DemographicsBaseUrl` |
| `Performance-Tests\jmeter\data\patients.csv` | Test data file with columns: `nhsNumber,forename,surname,dateOfBirth,postcode` |

---

## APIs Identified

| API | Method | Endpoint | Description |
|---|---|---|---|
| Demographics API | GET | `${DemographicsBaseUrl}/PatientsV2` | Simple patient search by NHS Number or 3 demographics criteria |

### Query Parameters (Simple Search)

| Parameter | Type | Notes |
|---|---|---|
| `nhsNumber` | string | 10-digit NHS Number |
| `forename` | string | Patient first name |
| `surname` | string | Patient last name |
| `dateOfBirth` | string | ISO date format (yyyy-MM-dd) |
| `postcode` | string | Patient postcode |

> Only non-empty parameters are appended to the request (handled by `Build Query Params` JSR223PreProcessor in the `TF: Get Patients Simple` fragment).

---

## JMeter Modules Created / Reused

| Module | Action | Notes |
|---|---|---|
| `TF: Generate Token` | **Reused** | Already defined in `WIS-API MODULES`; calls `NHSLoginTestHarness` to extract Bearer token |
| `TF: Get Patients Simple` | **Reused** (renamed from `TF: Get Patients(simple)` in template) | Renamed to `TF: Get Patients Simple` for clarity and consistency with naming rules |

> `TF: Screen Read Audit` was evaluated and **excluded** — the Screen Read audit is a WIS API call that logs when a user opens a patient record. Patient Search (J002) ends at the search results page and does not navigate into a record.

---

## Thread Groups Generated

| Thread Group | Scenario |
|---|---|
| J002 - Patient Search - By NHS Number | Happy path: search by NHS Number, assert 1 result returned with matching NHS Number |
| J002 - Patient Search - By 3 Demographics | Happy path: search by forename + surname + dateOfBirth from CSV |
| J002 - Patient Search - Not Found | Negative: search for known non-existent NHS Number `0000000000`, assert empty results |
| J002 - Patient Search - Unauthorized | Security: submit request with no token, assert HTTP 401 |

---

## Variables Required

| Variable | Source | Notes |
|---|---|---|
| `DemographicsBaseUrl` | `environments/*.properties` | e.g. `https://dev06srvcypdb02.cymru.nhs.uk/demographics-api-alpha/api/v1` |
| `nadex` | `environments/*.properties` or JMeter property | User identifier for token generation |
| `role` | `environments/*.properties` or JMeter property | Role code for token generation |
| `users` | `environments/*.properties` | Thread count |
| `rampUp` | `environments/*.properties` | Ramp-up period in seconds |
| `loopCount` | `environments/*.properties` | Loop count per thread |
| `dataDir` | JMeter property (default: `../data`) | Relative path to data directory |
| `nhsNumber` | `patients.csv` | Loaded per iteration from CSV |
| `forename` | `patients.csv` | Loaded per iteration from CSV |
| `surname` | `patients.csv` | Loaded per iteration from CSV |
| `dateOfBirth` | `patients.csv` | Loaded per iteration from CSV |
| `postcode` | `patients.csv` | Loaded per iteration from CSV |
| `token` | Extracted at runtime | Extracted by `TF: Generate Token` via BeanShellPostProcessor regex |
| `txnLabel` | Set at runtime | Set from thread group name; used in sampler names for reporting clarity |

---

## Payload Files

No payload files were created. J002 - Patient Search uses only `GET` requests with query string parameters. No `POST` body is required.

---

## Assumptions

1. **`patients.csv` population**: The CSV file currently contains only the header row. It must be populated with valid test patient data before running the journey. NHS Numbers must exist in the target environment.
2. **`TF: Get Patients Simple` naming**: The template uses `TF: Get Patients(simple)` as the Test Fragment name. J002 references this as `TF: Get Patients Simple` for consistency with the naming standard (`TF: Action Name`). The ModuleController path references the testname — ensure the name matches when integrating into a shared plan.
3. **`dataDir` property**: The CSV path uses `${__P(dataDir,../data)}/patients.csv` to avoid hardcoded absolute paths. When running locally, pass `-JdataDir=<path>` or ensure the working directory resolves correctly.
4. **Screen Read audit (WIS API)**: Not included in J002. The `POST /wis-api/v1/Users/audit/screen-read` call only occurs when a user navigates to a patient record screen, which is out of scope for J002.
5. **Advanced Patient Search**: Advanced search (`POST /PatientsV2/advanced`) is out of scope for J002. It belongs to a dedicated Advanced Patient Search journey if required.

---

## TODO

- [ ] Populate `jmeter/data/patients.csv` with valid test patient records for the target environment.
- [ ] Validate that the `NHSLoginTestHarness` endpoint is accessible in each target environment for token generation.
- [ ] Consider extracting `nhsNumber` from the By-3-Demographics response to add a stronger assertion (surname/forename match).
