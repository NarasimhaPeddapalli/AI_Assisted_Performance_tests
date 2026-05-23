# Reusable JMeter Modules

This folder represents reusable business/API modules used by WIS JMeter performance journeys.

The goal is to avoid duplicating HTTP requests across journeys.

Reusable modules should be implemented as:
- Test Fragments
- Called using Module Controllers

---

# Module Categories

## Authentication Modules

Examples:
- Generate Token
- Refresh Token
- Logout

---

## Demographics Modules

Examples:
- Get Patients Simple
- Get Patient Summary
- Get Patient GP Record
- Get Patient OptOut
- Get Patient Suspend

---

## Vaccination Scheduling Modules

Examples:
- Search Appointments
- Book Appointment
- Cancel Appointment
- Create Session

---

## Vaccination History Modules

Examples:
- Get Vaccination History
- Get Vaccine Products

---

# Modules Used by Journey

## J002 - Patient Search

| Module | Group | Type | Status |
|---|---|---|---|
| TF: Generate Token | WIS-API MODULES | Test Fragment | Reused |
| TF: Get Patients Simple | DEMOGRAPHICS MODULES | Test Fragment | Reused |

### TF: Generate Token

- **Group**: `WIS-API MODULES`
- **Purpose**: Obtains a Bearer token from the NHSLoginTestHarness endpoint using `${nadex}` and `${role}` variables.
- **Extracts**: `${token}` variable used by all subsequent requests via Auth Header.
- **Used by**: All journeys requiring authentication.

### TF: Get Patients Simple

- **Group**: `DEMOGRAPHICS MODULES`
- **Purpose**: Performs a simple patient search against `${DemographicsBaseUrl}/PatientsV2` using GET.
- **Input variables**: `nhsNumber`, `forename`, `surname`, `dateOfBirth`, `postcode` (any combination; only non-empty values are appended as query parameters).
- **Used by**: J002 - Patient Search (all thread groups).

> **Note**: `TF: Screen Read Audit` is NOT required for J002 because the Screen Read audit fires when a user **navigates into a patient record**, which is not part of the Patient Search journey (J002). It is applicable to J003 (Search and Navigate to Patient Record) and beyond.

---

## J003 - Search and Navigate to Patient Record

| Module | Group | Type | Status |
|---|---|---|---|
| TF: Generate Token | WIS-API MODULES | Test Fragment | Reused from J002 |
| TF: Get Patients Simple | DEMOGRAPHICS MODULES | Test Fragment | Reused from J002 |
| TF: Get Patient Summary | DEMOGRAPHICS MODULES | Test Fragment | **New** |
| TF: Get Patient Personal Details | DEMOGRAPHICS MODULES | Test Fragment | **New** |
| TF: Screen Read Audit | WIS-API MODULES | Test Fragment | **New** |
| TF: Get Locations | LOCATIONS MODULES | Test Fragment | **New** |

### TF: Get Patient Summary

- **Group**: `DEMOGRAPHICS MODULES`
- **API**: `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}/summary`
- **Purpose**: Retrieves the patient summary record (header information shown at the top of the patient record page).
- **Input variables**: `nhsNumber`
- **Used by**: J003 TC03 - Load Patient Record

### TF: Get Patient Personal Details

- **Group**: `DEMOGRAPHICS MODULES`
- **API**: `GET ${DemographicsBaseUrl}/PatientsV2/${nhsNumber}`
- **Purpose**: Retrieves full patient personal details (demographics, addresses, contact info). Used when the patient record page loads.
- **Input variables**: `nhsNumber`
- **Used by**: J003 TC03 - Load Patient Record

### TF: Screen Read Audit

- **Group**: `WIS-API MODULES`
- **API**: `POST ${WisApiBaseUrl}/Users/audit/screen-read`
- **Purpose**: Records an audit entry for when a user views a patient record screen. Required by the WIS platform whenever a patient record is opened.
- **Input variables**: `nhsNumber` (body as JSON string), `wis-screen` header = `WIS App PatientRecord`
- **Expected response**: HTTP 204 No Content
- **Used by**: J003 TC03 - Load Patient Record

### TF: Get Locations

- **Group**: `LOCATIONS MODULES`
- **API**: `GET ${LocationsBaseUrl}/Locations`
- **Purpose**: Retrieves active immunisation locations used to populate location dropdowns on the patient record page.
- **Input variables**: `active`, `pageSize`, `legitimateRelationshipOnly` (and optionally: `locationTypeId`, `IncludeBillableLocationsOnly`, `sortOrder`, `sortColumn`, `organisationFilter`, `page`)
- **Used by**: J003 TC04 - Load Supporting Patient Record Data

---

## Locations Modules

Examples:
- Get Locations
- Create Location
- Update Location

---

## Cohort Modules

Examples:
- Search Cohort
- Generate Cohort
- Retrieve Campaigns

---

## Vaccine Stock Modules

Examples:
- Create Delivery
- Update Delivery
- Record Wastage
- Transfer Stock

---

## Notification Modules

Examples:
- Send Notification
- Retrieve Notification Status

---

## Recommendations Modules

Examples:
- Get Recommendations
- Refresh Recommendations

---

# Rules

- Modules must be reusable
- Modules must not contain hardcoded environment URLs
- Modules must use environment variables
- Modules must support parameterised test data
- Modules must include assertions where appropriate
- Modules must not contain journey-specific logic
- Journeys should orchestrate modules
- Modules should focus on one business/API responsibility

---

# Example Pattern

Journey:
J002 - Patient Search

Uses:
- TF: Generate Token
- TF: Get Patients Simple
- TF: Screen Read Audit

---

# Long-Term Goal

Build a reusable performance testing library where journeys are assembled from reusable API/business modules instead of duplicated requests.