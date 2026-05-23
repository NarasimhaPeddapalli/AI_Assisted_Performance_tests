# WIS Performance Journey Definitions

---

# Shared Preconditions

- User authenticated successfully
- Valid NADex role assigned
- Required patient/location data exists in environment
- Required APIs are available and healthy
- Environment configured correctly
- Access token generated successfully

---

# Shared Variables

| Variable | Description |
|---|---|
| environmentName | Selected environment, e.g. Development, Alpha, Stage, CloudTest |
| uiBaseUrl | WIS UI base URL for selected environment |
| accessToken | Authentication token |
| nadex | NADex code |
| role | User role |
| nhsNumber | Patient NHS Number |
| forename | Patient forename |
| surname | Patient surname |
| dateOfBirth | Patient DOB |
| postcode | Patient postcode |
| locationId | Location identifier |
| sessionId | Session identifier |

---

# Endpoint Configuration Model

WIS UI uses environment-specific `appsettings.{Environment}.json` files to define API endpoint base URLs and scopes. Performance journeys must follow the same model.

Journeys should reference logical API names rather than hardcoded endpoint URLs.

## Logical API Names

| Logical API Name | Description |
|---|---|
| Demographics | Patient search, patient demographics, patient summary |
| VaccinationScheduling | Appointment booking and scheduling |
| VaccinationHistory | Vaccination history and vaccine product information |
| WisApi | WIS application-level APIs, audit, screen read |
| Notification | Correspondence and notification APIs |
| Recommendations | Vaccine recommendation APIs |
| Locations | Location search and location management APIs |
| Cohort | Cohort and campaign APIs |
| VaccineStockManagement | Vaccine stock, delivery, transfer, wastage and monitoring APIs |

## Environment Endpoint Resolution

The selected environment should provide the actual API base URLs.

Example:

```text
environmentName = Alpha
DemographicsBaseUrl = appsettings.Alpha.json -> EndPoints:Demographics:Url
WisApiBaseUrl = appsettings.Alpha.json -> EndPoints:WisApi:Url
LocationsBaseUrl = appsettings.Alpha.json -> EndPoints:Locations:Url
```

JMeter scripts should use variables such as:

```text
${DemographicsBaseUrl}
${WisApiBaseUrl}
${LocationsBaseUrl}
${VaccinationHistoryBaseUrl}
${VaccinationSchedulingBaseUrl}
${RecommendationsBaseUrl}
${CohortBaseUrl}
${VaccineStockManagementBaseUrl}
${NotificationBaseUrl}
```

## Important Rule

Do not hardcode environment-specific URLs such as Alpha, Stage, Development, or Cloud endpoints directly inside journeys.

Instead, journeys should define:

```text
API Used: Demographics
Relative Path: PatientsV2
Resolved URL: ${DemographicsBaseUrl}/PatientsV2
```

---

# CATEGORY: Authentication

---

## Journey ID: J001

### Journey Name
User Login

### Journey Type
Authentication

### Business Criticality
Critical

### Description
User logs into the WIS application successfully.

### URL
https://wis-app-alpha.wales.nhs.uk/

### User Flow
1. Open WIS login page
2. Enter credentials
3. Authenticate user
4. Generate access token
5. Redirect to dashboard/home page

### APIs Used
- identity-api
- auth-api

### Dependencies
- Authentication service
- Identity provider
- Session/token service

### Performance Focus
- Authentication latency
- Token generation performance
- Concurrent login handling
- Session creation

### Test Data
users.csv

### Success Criteria
- Login successful
- Dashboard loaded
- Token generated
- No HTTP failures
- P95 response time < 2 sec

---

# CATEGORY: Patient Search

---

## Journey ID: J002

### Journey Name
Patient Search

### Journey Type
Search

### Business Criticality
Critical

### Description
User searches for a patient using NHS Number or demographic information.

### URL
https://wis-app-alpha.wales.nhs.uk/patient-simple-search
<!-- TODO: URL field references Alpha environment directly. Use ${uiBaseUrl}/patient-simple-search for environment-agnostic configuration -->

### User Flow
1. Open Patient Search page
2. Search using NHS Number
OR
3. Search using:
   - First name
   - Last name
   - Date of birth
   - Postcode
4. View search results

### APIs Used
- demographics-api

### Dependencies
- PostgreSQL database
- Demographics API
- Search indexing/query services

### Performance Focus
- Search API latency
- Database query performance
- Concurrent search handling
- Result rendering speed

### Test Data
patients.csv

### Success Criteria
- Patient results returned successfully
- Response valid
- No HTTP failures
- P95 response time < 2 sec

---

## Journey ID: J003

### Journey Name
Search and Navigate to Patient Record

### Journey Type
Navigation

### Business Criticality
Critical

### Description
User searches for a patient and navigates to the patient record.

### URL
https://wis-app-alpha.wales.nhs.uk/wis-patient-record/{nhsNumber}
<!-- TODO: URL field references Alpha environment directly. Use ${uiBaseUrl}/wis-patient-record/${nhsNumber} for environment-agnostic configuration -->

### APIs Used
- demographics-api
- patient-record-api

### Dependencies
- Patient record services
- Demographics API
- Database connectivity

### Performance Focus
- Navigation latency
- Patient record loading time
- Combined search + navigation performance

### Test Data
patients.csv

### Success Criteria
- Patient record loaded successfully
- Patient summary displayed
- No HTTP failures
- P95 response time < 3 sec

---

## Journey ID: J004

### Journey Name
Update Patient Record

### Journey Type
Update

### Business Criticality
Critical

### Description
User updates patient demographic or related information.

### URL
https://wis-app-alpha.wales.nhs.uk/wis-patient-record/{nhsNumber}

### User Flow
1. Search and navigate to patient record
2. Edit patient details
3. Submit update
4. Save changes
5. Validate update persisted

### APIs Used
- patient-record-api
- demographics-api

### Dependencies
- Database write operations
- Audit logging
- Validation services

### Performance Focus
- Save/update latency
- Database write performance
- Audit logging performance

### Test Data
patients.csv

### Success Criteria
- Record updated successfully
- Changes persisted
- Audit event generated
- No HTTP failures
- P95 response time < 3 sec

---

# CATEGORY: GP Record

---

## Journey ID: J005

### Journey Name
Read Patient GP Record

### Journey Type
Read

### Business Criticality
High

### Description
User navigates to GP Record tab and views patient GP details.

### User Flow
1. Search and navigate to patient record
2. Open GP Record tab
3. GP record page loads
4. Patient GP details displayed

### APIs Used
- gp-record-api
- patient-record-api

### Dependencies
- GP integration services
- Database connectivity

### Performance Focus
- GP record retrieval latency
- Tab loading performance

### Test Data
patients.csv

### Success Criteria
- GP record loaded successfully
- Correct patient details displayed
- No HTTP failures
- P95 response time < 2 sec

---

## Journey ID: J006

### Journey Name
Retrieve Patient WGPR Record

### Journey Type
Read

### Business Criticality
High

### Description
User retrieves and views WGPR patient record details.

### User Flow
1. Search and navigate to patient record
2. Open GP Record tab
3. Enter required details
4. Submit WGPR retrieval request
5. View GP record

### APIs Used
- wgpr-api
- gp-record-api

### Dependencies
- External GP/WGPR integrations
- Database connectivity

### Performance Focus
- External integration latency
- GP retrieval performance
- Timeout handling

### Test Data
patients.csv

### Success Criteria
- WGPR record retrieved successfully
- No HTTP failures
- Response valid
- P95 response time < 5 sec

---

# CATEGORY: Opt Out Management

---

## Journey ID: J007

### Journey Name
Read Patient Optout

### Journey Type
Read

### Business Criticality
High

### Description
User views patient opt-out details.

### User Flow
1. Search and navigate to patient record
2. Open Optout tab
3. View opt-out details

### APIs Used
- optout-api
- patient-record-api

### Dependencies
- Opt-out services
- Database connectivity

### Performance Focus
- Opt-out retrieval latency
- Patient record tab loading

### Test Data
patients.csv

### Success Criteria
- Opt-out details displayed
- No HTTP failures
- P95 response time < 2 sec

---

## Journey ID: J008

### Journey Name
Update Patient Optout

### Journey Type
Update

### Business Criticality
Critical

### Description
User updates patient opt-out preferences.

### User Flow
1. Search and navigate to patient record
2. Open Optout tab
3. Modify opt-out details
4. Save changes
5. Confirm successful update

### APIs Used
- optout-api
- patient-record-api

### Dependencies
- Database write operations
- Audit logging
- Validation services

### Performance Focus
- Save/update latency
- Audit logging performance
- Database write performance

### Test Data
patients.csv

### Success Criteria
- Opt-out updated successfully
- Changes persisted
- No HTTP failures
- P95 response time < 3 sec

---

# CATEGORY: Suspend Management

---

## Journey ID: J009

### Journey Name
Read Patient Suspend

### Journey Type
Read

### Business Criticality
Medium

### Description
User views patient suspension details.

### User Flow
1. Search and navigate to patient record
2. Open Suspend tab
3. View suspend details

### APIs Used
- suspend-api
- patient-record-api

### Dependencies
- Suspend services
- Database connectivity

### Performance Focus
- Suspend retrieval latency
- Tab loading performance

### Test Data
patients.csv

### Success Criteria
- Suspend details displayed successfully
- No HTTP failures
- P95 response time < 2 sec

---

## Journey ID: J010

### Journey Name
Update Patient Suspend

### Journey Type
Update

### Business Criticality
High

### Description
User updates patient suspension details.

### User Flow
1. Search and navigate to patient record
2. Open Suspend tab
3. Modify suspension details
4. Save changes
5. Confirm update successful

### APIs Used
- suspend-api
- patient-record-api

### Dependencies
- Database write operations
- Audit logging
- Validation services

### Performance Focus
- Update latency
- Database write performance
- Audit logging performance

### Test Data
patients.csv

### Success Criteria
- Suspend details updated successfully
- Changes persisted
- No HTTP failures
- P95 response time < 3 sec

---

# Notes

- All journeys should support parameterised execution.
- All secured journeys must generate tokens dynamically.
- All journeys should support reusable Test Fragments and Module Controllers.
- All journeys should support execution in local and cloud environments.
- All journeys should support Azure Load Testing integration.

