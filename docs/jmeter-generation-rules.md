# JMeter Generation Rules

---

# Purpose

This document defines the standard rules for generating WIS JMeter `.jmx` performance test scripts using Copilot or AI-assisted development.

All generated `.jmx` files must follow these rules to ensure they are reusable, maintainable, environment-independent, and suitable for local execution, cloud execution, and future Azure Load Testing integration.

---

# Core Principle

Generated JMeter scripts must not be one-off endpoint scripts.

They must follow a reusable WIS performance testing framework pattern:

```text
Journey Thread Group
  -> Authentication
  -> Test Data Setup
  -> Transaction Controller
  -> Reusable API Module
  -> Assertions
  -> Reporting
```

---

# 1. Environment Rules

## 1.1 No Hardcoded Environment URLs

Do not hardcode Alpha, Stage, Development, Cloud, or localhost URLs directly inside journey logic.

Avoid:

```text
https://wis-app-alpha.wales.nhs.uk
https://dev06srvcypdb02.cymru.nhs.uk/demographics-api-alpha/api/v1
https://localhost:7195/api/v1
```

Use environment variables instead:

```text
${uiBaseUrl}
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

## 1.2 Endpoint Resolution

API base URLs must be resolved from environment configuration based on the UI appsettings model.

Example:

```text
API Used: Demographics
Relative Path: PatientsV2
Resolved URL: ${DemographicsBaseUrl}/PatientsV2
```

## 1.3 Environment Property Files

Generated scripts should support external property files such as:

```text
environments/alpha.properties
environments/stage.properties
environments/development.properties
environments/cloud-test.properties
```

Example properties:

```text
environmentName=Alpha
uiBaseUrl=https://wis-app-alpha.wales.nhs.uk
DemographicsBaseUrl=https://dev06srvcypdb02.cymru.nhs.uk/demographics-api-alpha/api/v1
WisApiBaseUrl=https://dev06srvcypdb02.cymru.nhs.uk/wis-api-alpha/api/v1
LocationsBaseUrl=https://dev06srvcypdb02.cymru.nhs.uk/location-api-alpha/api/v1
```

---

# 2. Naming Standards

## 2.1 Journey Naming

Thread Groups must represent business journeys.

Format:

```text
J### - Journey Name
```

Examples:

```text
J001 - User Login
J002 - Patient Search
J003 - Search and Navigate to Patient Record
```

## 2.2 Transaction Controller Naming

Transaction Controllers must represent business steps.

Format:

```text
TC## - Step Name
```

Examples:

```text
TC01 - Generate Access Token
TC02 - Search Patient By NHS Number
TC03 - Load Patient Record
```

## 2.3 Test Fragment Naming

Reusable modules must use this naming style:

```text
TF: Action Name
```

Examples:

```text
TF: Generate Token
TF: Get Patients Simple
TF: Get Patient Summary
TF: Get Locations
```

## 2.4 Module Group Naming

Disabled module Thread Groups should be grouped by API/service area:

```text
WIS-API MODULES
DEMOGRAPHICS MODULES
LOCATIONS MODULES
COHORT MODULES
VACCINATION-HISTORY MODULES
VACCINATION-SCHEDULING MODULES
STOCK-MANAGEMENT MODULES
NOTIFICATION MODULES
RECOMMENDATIONS MODULES
```

---

# 3. Required JMeter Structure

Each `.jmx` must use the following high-level structure:

```text
Test Plan
  -> User Defined Variables
  -> HTTP Cookie Manager
  -> HTTP Cache Manager
  -> HTTP Request Defaults
  -> Global Header Manager
  -> Journey Thread Groups
  -> Result Collectors
  -> Disabled Reusable Module Thread Groups
```

---

# 4. Journey Thread Group Rules

Each journey Thread Group must include:

```text
1. Optional runTG filter
2. Transaction label setup
3. Auth header setup
4. Generate token module
5. Test data setup
6. Transaction Controllers for business steps
7. Module Controller calls
8. Assertions
```

## 4.1 Thread Group Parameters

Thread Groups must support configurable users, ramp-up, and loop count.

Use properties where possible:

```text
${__P(users,1)}
${__P(rampUp,1)}
${__P(loopCount,1)}
```
Do not place variables inside intProp/longProp. Use stringProp with __P(property,default) for configurable numeric Thread Group values.
## 4.2 Scenario Filtering

Generated scripts should support running selected journeys only using a `runTG` property.

Example:

```text
-JrunTG="J002 - Patient Search"
```

The script may use a JSR223 sampler to stop Thread Groups not included in `runTG`.

---

# 5. Authentication Rules

## 5.1 No Static Bearer Tokens

Do not hardcode bearer tokens.

Avoid:

```text
Authorization: Bearer eyJhbGciOi...
```

Use:

```text
Authorization: Bearer ${token}
```

## 5.2 Token Generation

Secured journeys must call a reusable token generation module.

Required pattern:

```text
Transaction Controller: TC01 - Generate Access Token
  -> Module Controller: TF: Generate Token
```

## 5.3 Token Extraction

Token must be extracted dynamically and stored as:

```text
${token}
```

Use JSR223 PostProcessor or an appropriate extractor.

---

# 6. Reusable Module Rules

## 6.1 Use Test Fragments

Reusable API requests must be implemented as Test Fragments.

Do not duplicate the same HTTP request inside multiple journeys.

## 6.2 Use Module Controllers

Journeys must call reusable API modules using Module Controllers.

Example:

```text
Journey: J002 - Patient Search
  -> Module Controller: TF: Get Patients Simple
```

## 6.3 API Module Inputs

Reusable modules should accept variables prepared by the journey.

Example:

```text
${nhsNumber}
${forename}
${surname}
${dateOfBirth}
${postcode}
```

---

# 7. HTTP Request Rules

## 7.1 Use Relative Paths With Base URLs

Requests should combine base URL variables with relative API paths.

Example:

```text
${DemographicsBaseUrl}/PatientsV2
${WisApiBaseUrl}/Users/audit/screen-read
${LocationsBaseUrl}/Locations
```

## 7.2 HTTP Methods Must Match API Contract

Copilot must validate HTTP methods against API controller code or OpenAPI definitions.

Examples:

```text
GET PatientsV2
POST Patients/advanced
POST Users/audit/screen-read
```

## 7.3 Payload Handling

For complex POST payloads, use external JSON files where possible.

Example:

```text
payloads/aps/search-by-dob-range-payload.json
payloads/appointments/book-appointment-payload.json
```

Avoid large inline JSON unless the payload is small and simple.

---

# 8. Test Data Rules

## 8.1 CSV Data

Test data must be stored in CSV files under:

```text
jmeter/data
```

Examples:

```text
patients.csv
users.csv
locations.csv
appointments.csv
```

## 8.2 No Hardcoded Patient Data

Avoid hardcoded NHS numbers inside journeys unless used only for a temporary smoke test.

Preferred:

```text
${nhsNumber}
```

## 8.3 CSV Naming

CSV headers should match JMeter variable names.

Example:

```csv
nhsNumber,forename,surname,dateOfBirth,postcode
```

---

# 9. Assertion Rules

Every API request must include assertions.

## 9.1 Required Assertions

At minimum:

```text
HTTP response code assertion
Response body/business assertion
```

## 9.2 Examples

For patient search:

```text
Assert response code == 200
Assert patients array exists
Assert returned NHS number matches ${nhsNumber}
```

For not found journeys:

```text
Assert response code == 200
Assert patients array size == 0
```

For unauthorized journeys:

```text
Assert response code == 401
```

For create/update journeys:

```text
Assert response code == 200/201/204
Assert update persisted or success flag returned
```

---

# 10. Transaction Rules

## 10.1 Use Transaction Controllers

Business steps must be wrapped in Transaction Controllers so timings are meaningful.

Example:

```text
TC01 - Generate Access Token
TC02 - Search Patient
TC03 - Load Patient Record
TC04 - Read Optout Details
```

## 10.2 Parent Sample

Transaction Controllers should generally enable parent sample reporting to simplify performance analysis.

## 10.3 Timers

Think time should be configurable and realistic.

Use:

```text
${__P(thinkTimeMinMs,1000)}
${__P(thinkTimeMaxMs,3000)}
```

---

# 11. Reporting Rules

Generated scripts should support:

```text
JTL output
Aggregate Report
Summary Report
HTML report generation
```

For real non-GUI load execution, avoid heavy listeners such as View Results Tree unless debugging.

Recommended command pattern:

```text
jmeter -n -t journeys/J002_Patient_Search.jmx -q environments/alpha.properties -l reports/J002.jtl -e -o reports/J002-html
```

---

# 12. Forbidden Patterns

Do not generate scripts that contain:

```text
Hardcoded bearer tokens
Hardcoded environment URLs inside journey steps
Hardcoded local user file paths such as C:/Users/...
Duplicated HTTP requests across journeys
Missing assertions
Missing transaction controllers
Unclear endpoint names
One giant unstructured Thread Group
Unescaped XML special characters in script content
```

## 12.1 XML Entity Escaping in Groovy/BeanShell Scripts

JMX files are XML. All inline script content inside `<stringProp>` elements **must** use XML entity escaping for reserved characters:

| Character | XML Entity |
|-----------|------------|
| `&`       | `&amp;`    |
| `<`       | `&lt;`     |
| `>`       | `&gt;`     |
| `"`       | `&quot;`   |
| `'`       | `&apos;`   |

**Critical**: The Groovy `&&` (logical AND) operator must be written as `&amp;&amp;` in JMX XML. Failure to do so causes `XmlPullParserException: entity reference names can not start with character '&'` at JMeter load time.

Examples:

```xml
<!-- CORRECT -->
<stringProp name="script">if (response &amp;&amp; !response.isEmpty()) {</stringProp>

<!-- WRONG - will fail to parse -->
<stringProp name="script">if (response && !response.isEmpty()) {</stringProp>
```

Similarly, string comparisons using quotes should use `&quot;` or `&apos;`:

```xml
<!-- CORRECT -->
<stringProp name="script">vars.put(&quot;nhsNumber&quot;, &quot;&quot;)</stringProp>

<!-- ALSO VALID (quotes are technically allowed in XML text content) -->
<stringProp name="script">vars.put("nhsNumber", "")</stringProp>
```

> **Note**: `"` and `'` are technically valid in XML text content (only `&` and `<` are strictly forbidden), but using entity escaping for all special characters is the safer and recommended pattern for JMX generation to match JMeter's own save format.

---

# 13. Copilot Generation Workflow

Copilot should follow this order:

```text
1. Read journey-definitions.md
2. Identify journey ID and business flow
3. Analyse UI repo for API calls used by the journey
4. Validate endpoint contracts using API repos
5. Resolve logical API names from appsettings model
6. Generate reusable Test Fragments
7. Generate Journey Thread Group
8. Add assertions
9. Add CSV/data references
10. Check against validation-checklist.md
```

---

# 14. Output Rules

Generated `.jmx` files should be placed under:

```text
jmeter/journeys
```

Reusable fragments/modules should be placed inside the `.jmx` under disabled module Thread Groups or maintained in a shared template.

Payloads should be placed under:

```text
jmeter/payloads
```

Data should be placed under:

```text
jmeter/data
```

Reports should be generated under:

```text
jmeter/reports
```

---

# 15. Human Review Required

AI-generated `.jmx` files are draft assets until reviewed.

A human Test Engineer must confirm:

```text
Business journey is realistic
API calls are correct
Test data is safe and valid
Assertions are meaningful
Environment configuration is correct
Smoke test passes
```

