# J003 - Search and Navigate to Patient Record: Generation Notes

---

## Summary

This document records the analysis and decisions made when generating the JMeter performance test script for **J003 - Search and Navigate to Patient Record**.

J003 extends J002 (Patient Search) by continuing into the patient record load flow. J002 was used as the approved working pattern for all structural and naming conventions.

---

## UI Files Analysed

| File | Purpose |
|---|---|
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientRecord\PatientRecord.razor.cs` | Identifies `OnInitializedAsync` triggering `LoadPatient()` and `LoadImmunisationLocationLookups()` in parallel — confirms Demographics API and Locations API are called on record open |
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientSearch\PatientSearch.razor.cs` | Confirms search entry point and service calls feeding into navigation |
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientSearch\AdvancedPatientSearch.razor.cs` | Reviewed — Advanced Patient Search confirmed out of scope for J003 |
| `WIS_UI_pref\src\NhsWales.Wis.Client\Pages\PatientRecord\Demographics.razor.cs` | Reviewed for demographic detail loading pattern |
| `WIS_UI_pref\src\NhsWales.Wis.Services\Patient\IPatientService.cs` | Confirms `GetPatientsAsync`, `GetPatientsAdvancedAsync`, `GetPatient` signatures |
| `WIS_UI_pref\src\NhsWales.Wis.Services\Patient\PatientService.cs` | Confirms `PatientsV2` base path and URL construction for search and single record |
| `jmeter\journeys\J002_Patient_Search.jmx` | Approved working pattern — structure, naming, fragment definitions, CSV, assertions all replicated |

---

## API Repos / Files Analysed

| File | Purpose |
|---|---|
| `Demographics_pref\src\Demographics.Api\Controllers\PatientsV2Controller.cs` | Confirms all three Demographics endpoints used in J003 |
| `wis.api_pref\src\WIS.Api\Controllers\UsersController.cs` | Confirms `POST /audit/screen-read` route, `wis-screen` header requirement, `string nhsNumber` body, returns HTTP 204 |
| `Performance-Tests\jmeter\templates\WIS_LoadTest_Template.jmx` | Confirms GenericController grouping pattern within Transaction Controllers, Screen Read fragment structure, Locations fragment query-param pattern |
| `Performance-Tests\jmeter\environments\alpha.properties` | Confirms `WisApiBaseUrl`, `LocationsBaseUrl`, `DemographicsBaseUrl` variable names |

---

## APIs Identified

| Step | API | Method | Endpoint | Response | Notes |
|---|---|---|---|---|---|
| TC02 | Demographics | GET | `${DemographicsBaseUrl}/PatientsV2` | 200 + patients array | Reuses TF: Get Patients Simple from J002 |
| TC03 | Demographics | GET | `${DemographicsBaseUrl}/PatientsV2/${nhsNumber}/summary` | 200 + nhsNumber | New TF: Get Patient Summary |
| TC03 | Demographics | GET | `${DemographicsBaseUrl}/PatientsV2/${nhsNumber}` | 200 + personal.nhsNumber | New TF: Get Patient Personal Details |
| TC03 | WIS API | POST | `${WisApiBaseUrl}/Users/audit/screen-read` | 204 No Content | New TF: Screen Read Audit; requires `wis-screen` header and JSON string body |
| TC04 | Locations | GET | `${LocationsBaseUrl}/Locations` | 200 + locations array | New TF: Get Locations |

---

## JMeter Modules Created / Reused

| Module | Group | Action | Endpoint |
|---|---|---|---|
| TF: Generate Token | WIS-API MODULES | Reused from J002 | `/NHSLoginTestHarness/self/wis-api/dev/${nadex}?role=${role}` |
| TF: Get Patients Simple | DEMOGRAPHICS MODULES | Reused from J002 | `GET ${DemographicsBaseUrl}/PatientsV2` |
| TF: Get Patient Summary | DEMOGRAPHICS MODULES | **New** | `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}/summary` |
| TF: Get Patient Personal Details | DEMOGRAPHICS MODULES | **New** | `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}` |
| TF: Screen Read Audit | WIS-API MODULES | **New** | `POST ${WisApiBaseUrl}/Users/audit/screen-read` |
| TF: Get Locations | LOCATIONS MODULES | **New** | `GET ${LocationsBaseUrl}/Locations` |

---

## Thread Groups Generated

| Thread Group | Scenario | Notes |
|---|---|---|
| J003 - Search and Navigate to Patient Record - By NHS Number | Search by NHS Number → load record | `nhsNumber` from CSV used directly for all TC03/TC04 calls |
| J003 - Search and Navigate to Patient Record - By 3 Demographics | Search by forename + surname + dateOfBirth → extract NHS Number → load record | NHS Number extracted via JSR223PostProcessor before TC03 begins |

---

## Variables Required

| Variable | Source | Notes |
|---|---|---|
| `DemographicsBaseUrl` | `environments/*.properties` | e.g. `https://dev06srvcypdb02.cymru.nhs.uk/demographics-api-alpha/api/v1` |
| `WisApiBaseUrl` | `environments/*.properties` | e.g. `https://dev06srvcypdb02.cymru.nhs.uk/wis-api-alpha/api/v1` |
| `LocationsBaseUrl` | `environments/*.properties` | e.g. `https://dev06srvcypdb02.cymru.nhs.uk/location-api-alpha/api/v1` |
| `nadex` | `environments/*.properties` / JMeter property | User identifier for token generation |
| `role` | `environments/*.properties` / JMeter property | Role code for token generation |
| `users` | `environments/*.properties` | Thread count — read via `${__P(users,1)}` |
| `rampUp` | `environments/*.properties` | Ramp-up period in seconds — read via `${__P(rampUp,1)}` |
| `loopCount` | `environments/*.properties` | Loop count per thread — read via `${__P(loopCount,1)}` |
| `dataDir` | JMeter property (default: `../data`) | Relative path to data directory for CSV |
| `nhsNumber` | CSV (TG01) / extracted at runtime (TG02) | TG01 loads from CSV; TG02 extracts from search response via JSR223PostProcessor |
| `forename` | CSV | Used in TG02 3-demographics search |
| `surname` | CSV | Used in TG02 3-demographics search |
| `dateOfBirth` | CSV | Used in TG02 3-demographics search |
| `postcode` | CSV | Cleared in TG02 (not used in 3-demographics scenario) |
| `token` | Extracted at runtime by TF: Generate Token | Bearer token extracted via BeanShellPostProcessor regex |
| `txnLabel` | Set at runtime | Thread group name used as label prefix in sampler names for reporting |
| `active` | Set inline in TG JSR223PreProcessor | Set to `"active"` before TF: Get Locations call |
| `pageSize` | Set inline in TG JSR223PreProcessor | Set to `"5000"` for immunisation location lookup |
| `legitimateRelationshipOnly` | Set inline in TG JSR223PreProcessor | Set to `"false"` for location lookup |

---

## Payload Files

No payload files were created. The only POST in J003 is the Screen Read Audit, which takes a simple JSON string body (`"${nhsNumber}"`) defined inline in the fragment. No external payload file is warranted for a single-field string body.

---

## Structural Decisions

### NHS Number Extraction in TG02 (By 3 Demographics)
When searching by 3 demographics, the returned patients array may contain more than one match. The JSR223PostProcessor extracts `patients[0].nhsNumber` from the search response and sets it as `${nhsNumber}`. This value is then used by TC03 and TC04. The assertion on the By-3-Demographics search validates the array is non-empty before extraction runs.

### GenericController Grouping in TC03
TC03 contains three API calls (Summary, Personal Details, Screen Read Audit) grouped under GenericController nodes, following the WIS_LoadTest_Template pattern for `TC: Demographics Requests` grouping. This preserves visual clarity and future extensibility without adding extra transaction overhead.

### Screen Read Audit — `wis-screen` Header
The `UsersController.AuditScreenRead` method reads the screen name from a `wis-screen` request header. The value `WIS App PatientRecord` is used, derived from the template's existing `TF: Screen Read` pattern (`wis-screen: WIS App ProfileTab` → adapted to PatientRecord). The exact value should be confirmed with the WIS development team.

---

## Assumptions

1. **`patients.csv` population**: The CSV file currently contains only the header row. It must be populated with valid test patient data before running the journey.
2. **NHS Number extraction**: TG02 uses `patients[0].nhsNumber` from the search result. If the 3-demographics search returns multiple patients, only the first is used for record navigation. This reflects the typical single-user journey pattern.
3. **Screen Read `wis-screen` header value**: `WIS App PatientRecord` used as the screen name. Confirm with the development team if a different value is expected.
4. **`json.personal.nhsNumber` response path**: This assertion path is based on the `TF: Get Personal Details` pattern in the WIS_LoadTest_Template. Confirm the exact field path against a live API response if the structure differs.
5. **Locations API page size**: `pageSize=5000` is used for immunisation location lookup, matching the `PatientRecord.razor.cs` call `GetLocations(..., 0, 5000, ...)`.
6. **`CohortBaseUrl` not used in J003**: J003 as defined in `journey-definitions.md` covers search and navigation to the patient record header. Cohort data (campaigns, cohort groups) is loaded on deeper patient record tabs, which belong to J005+ journeys.

---

## TODO

- [ ] Populate `jmeter/data/patients.csv` with valid test patient records for the target environment.
- [ ] Confirm `wis-screen` header value for patient record navigation with WIS development team.
- [ ] Confirm `json.personal.nhsNumber` response shape against live Demographics API `/PatientsV2/{nhsNumber}` response.
- [ ] Consider adding a smoke-test patient NHS Number (known-good) to `patients.csv` for initial validation.
- [ ] Review whether `CohortBaseUrl` supporting data (e.g. cohort group lookups) should be added to TC04 once J003 scope is finalised with the team.

---

## Post-Generation Fixes

### Fix 1 — XML Entity Escaping for `&&` Operator (XmlPullParserException)

**Problem**: JMeter failed to load `J003_Search_And_Navigate_To_Patient_Record.jmx` with:

```
XmlPullParserException: entity reference names can not start with character '&'
(position: START_TAG seen ...if (response &&... @469:16)
```

**Root Cause**: The Groovy `&&` (logical AND) operator in the JSR223PostProcessor "Extract NHS Number From Search Result" was written as literal `&&` inside an XML `<stringProp>`. XML requires `&` to be escaped as `&amp;`, so `&&` must be `&amp;&amp;`.

**Fix Applied**: Replaced `&&` with `&amp;&amp;` at both occurrences (lines 469 and 472).

**Rule Added**: New rule **12.1 XML Entity Escaping in Groovy/BeanShell Scripts** added to `docs/jmeter-generation-rules.md` to prevent recurrence in all future journeys.
