# Oracle Fusion Cloud HCM — Postman Collections

Postman collections generated from the official Oracle Fusion Cloud HCM REST API
documentation: <https://docs.oracle.com/en/cloud/saas/human-resources/farws/>

**324 collections — one per top-level resource group — covering 8,037 requests.**

> ### 🚀 Hitting the REST API is half the job — the other half is the data underneath
>
> **[OCA Tools](https://ocatools.com)** is a SQL query tool built specifically for Oracle
> Cloud Applications. When a REST payload doesn't have the field you need, or you want to
> see what's *actually* in the tables before you build the request, this is the tool.
>
> - 🤖 **AI assistant** — describe what you want in plain English, get working Oracle SQL,
>   verified against your instance's real tables and columns. Diagnoses and fixes ORA errors.
>   Bring your own key: Claude, ChatGPT, Gemini, or local Ollama.
> - ⚡ **Large query support** — runs ~180,000-character statements that break other tools.
> - 🗂️ **Multiple connections** — prod, test, dev in one manager, passwords encrypted at rest.
> - 🕘 **SQL history** — last 1,000 statements, de-duplicated, one click away.
> - 📤 **Export to Excel & CSV** in one click, plus bind-variable/parameter handling.
>
> **[⬇️ Download the free 30-day trial](https://github.com/ocatools/Ocatools/releases/latest)**
> · Windows & Linux · [ocatools.com](https://ocatools.com)

```
collections/
  Absences.postman_collection.json
  Workers.postman_collection.json
  Talent Person Profiles.postman_collection.json
  ... 321 more
Oracle-HCM.postman_environment.json
```

## Getting started

1. In Postman, **Import** `Oracle-HCM.postman_environment.json` and select it as the
   active environment.
2. Fill in the environment values:

   | Variable | Value |
   |---|---|
   | `baseUrl` | your pod, e.g. `https://abc-test.fa.us2.oraclecloud.com` (no trailing slash) |
   | `username` | HCM user with the relevant data-security privileges |
   | `password` | that user's password |
   | `accessToken` | only if using OAuth2 |
   | `authMode` | `basic` (default) or `oauth2` |

3. **Import** the collection(s) you need from `collections/`. Import only what you
   need — importing all 324 at once makes for a crowded sidebar.

## How a collection is laid out

Each collection maps one top-level group. Sub-resources become nested folders
mirroring the documentation's `Parent/Child` naming:

```
Oracle HCM — Absences
├─ Check active scheduling profile.        POST   /absences/action/checkActiveSchedulingProfile
├─ Create an absence record                POST   /absences
├─ Get all absence records                 GET    /absences
├─ Update an absence record                PATCH  /absences/{absencesUniqID}
├─ Absence Attachments/
├─ Absence Certifications/
│   └─ Absence Certification Attachments/
└─ Absence Entitlements/
    └─ Absence Entitlement Details/
```

Request names, folder names, and descriptions are taken verbatim from the docs, and
every request's description links back to its Oracle documentation page.

### URLs and path parameters

Documented path parameters become Postman variables, declared at collection level
with empty defaults so they show up in the collection's **Variables** tab:

```
{{baseUrl}}/hcmRestApi/resources/11.13.18.05/absences/{{absencesUniqID}}
```

### Headers

Every request carries `Accept: application/json` and `REST-Framework-Version: 4`.
Requests with a body add `Content-Type` — `application/json` for POST/PUT, and
`application/vnd.oracle.adf.resourceitem+json` for PATCH, which Oracle requires.

### Authentication

Collections use **Basic auth** (`{{username}}` / `{{password}}`) inherited by every
request. To switch to OAuth2, set `accessToken` and change `authMode` to `oauth2` —
a collection-level pre-request script then swaps the request to Bearer auth. If your
Postman build ignores dynamic auth, set the collection's **Authorization** tab to
*Bearer Token* with `{{accessToken}}` instead.

## Enriched groups

Detail beyond the index (documented query parameters and request-body fields) was
scraped from the per-operation doc pages for these groups:

| Bucket | Groups |
|---|---|
| Core HR | Workers, Employees, Public Workers, HCM Contacts, Person Process Results, Salaries |
| Absences & Payroll | Absences, Payroll Relationships, Personal Payment Methods |
| Recruiting & Talent | Recruiting Candidates, Recruiting Job Requisitions, Recruiting Job Applications, Recruiting Job Offers, Recruiting CE Sites, Talent Person Profiles, Talent Ratings |
| Learning | Learner Learning Records, Learning Self-Paced Items, Learning Events, Learning Assignment Profiles, Learning Content Items, Learning Item Audiences, Skills Mappings Between Provider and Oracle Learning |
| Org & setup foundations | Jobs, Job Families, Positions, Departments, Grades, Grade Rates, Grade Ladders, Locations, Locations V2, Assignment Statuses, Organizational Calendars |

In those collections:

- **GET** requests carry the documented query parameters (`limit`, `offset`, `q`,
  `fields`, `expand`, `finder`, `orderBy`, …) as **disabled** query entries, each with
  its documentation text as the description. Tick one on to use it; `limit`, `offset`,
  `onlyData` and `totalResults` come with sensible starting values.
- **POST/PATCH** requests carry a JSON body listing every documented top-level field.
  **Delete the fields you are not sending** — Oracle rejects empty values. Child
  collections (`absenceAttachments`, `absenceEntryDetails`, …) are *not* in the body;
  they are listed in the request description so you can add them deliberately.

The other 290 groups are index-level: correct name, method, URL, path variables,
headers, and an empty `{}` body on write operations. Their descriptions link to the
docs page with the full field list.

## OCA Tools — a SQL query tool for Oracle Cloud Applications

These collections cover what Oracle exposes over REST. For everything else, there's
**[OCA Tools](https://ocatools.com)** — query the Fusion database directly, with an AI
assistant that writes and fixes Oracle SQL against your instance's real schema.

| | |
|---|---|
| **Download** | [Latest release](https://github.com/ocatools/Ocatools/releases/latest) — Windows (`.exe` / `.msi`) and Linux (`.deb` / `.rpm` / `.AppImage`) |
| **Website** | [ocatools.com](https://ocatools.com) |
| **Pricing** | Free 30-day trial, then $169/year |

Built by developers, for developers working with Oracle Cloud databases.

## Caveats

- Paths are pinned to the documented API version `11.13.18.05`.
- Requests are generated from documentation, not executed. Availability of any
  endpoint on your pod depends on your release, enabled offerings, and the calling
  user's data-security privileges.
- Responses, examples, and test scripts are not generated.
- Not affiliated with or endorsed by Oracle. "Oracle" and "Oracle Fusion Cloud HCM"
  are trademarks of Oracle Corporation.
