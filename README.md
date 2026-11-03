# Oracle Fusion Cloud HCM — Postman Collections

Postman collections generated from the official Oracle Fusion Cloud HCM REST API
documentation: <https://docs.oracle.com/en/cloud/saas/human-resources/farws/>

**324 collections — one per top-level resource group — covering 8,037 requests.**

> **Need a field the REST API doesn't expose?** Query the HCM tables behind these endpoints
> (`PER_ALL_ASSIGNMENTS_M` and friends) with **[OCA Tools](https://ocatools.com/?ref=hcm-postman)**: describe what you
> want in plain English and get SQL checked against your pod's real tables. Read-only, through
> BI Publisher. Free 30-day trial.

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
Requests with a body add `Content-Type` — `application/json` for POST/PUT,
`application/vnd.oracle.adf.resourceitem+json` for PATCH, and
`application/vnd.oracle.adf.action+json` for custom actions (`.../action/...`), as Oracle requires.

### Authentication

Collections use **Basic auth** (`{{username}}` / `{{password}}`) inherited by every
request. To switch to OAuth2, set `accessToken` and change `authMode` to `oauth2` —
a collection-level pre-request script then swaps the request to Bearer auth. If your
Postman build ignores dynamic auth, set the collection's **Authorization** tab to
*Bearer Token* with `{{accessToken}}` instead.

## Request detail

Every request is built from its own operation page in the documentation, so query
parameters and request-body fields are filled in across all 324 groups — there are no
index-only placeholders.

- **GET** requests carry the documented query parameters (`limit`, `offset`, `q`,
  `fields`, `expand`, `finder`, `orderBy`, …) as **disabled** query entries, each with
  its documentation text as the description. Tick one on to use it; `limit`, `offset`,
  `onlyData` and `totalResults` come with sensible starting values. 3,788 requests have
  documented parameters.
- **POST/PATCH** requests carry a JSON body listing every documented top-level field —
  1,896 requests in total. **Delete the fields you are not sending** — Oracle rejects
  empty values. Child collections (`absenceAttachments`, `absenceEntryDetails`, …) are
  *not* in the body; they are listed in the request description so you can add them
  deliberately.

Requests with nothing documented to show — most DELETEs, single-item GETs and action
POSTs — simply have an empty Params tab. Every request description links to its Oracle
documentation page.

## OCA Tools: SQL for Oracle Fusion Cloud

These collections cover what Oracle exposes over REST. When you need data the REST API
doesn't return, **[OCA Tools](https://ocatools.com/?ref=hcm-postman)** runs SQL against your Fusion pod
through the BI Publisher web service. It is read-only. Its AI assistant writes SQL from a
plain-English request, checks it against your pod's real tables and columns, and explains ORA
errors. The AI sees your request, the SQL and error messages, never your query results. Bring
your own Claude, ChatGPT or Gemini key, or run a local model with Ollama.

| | |
|---|---|
| **Download** | [ocatools.com](https://ocatools.com/?ref=hcm-postman#download): Windows (`.exe` / `.msi`) and Linux (`.deb` / `.rpm` / `.AppImage`) |
| **How it connects** | [What OCA Tools sees and sends](https://ocatools.com/#how-it-works) |
| **Pricing** | Free 30-day trial, then $169/year |

## Caveats

- Paths are pinned to the documented API version `11.13.18.05`.
- Requests are generated from documentation, not executed. Availability of any
  endpoint on your pod depends on your release, enabled offerings, and the calling
  user's data-security privileges.
- Responses, examples, and test scripts are not generated.
- Not affiliated with or endorsed by Oracle. "Oracle" and "Oracle Fusion Cloud HCM"
  are trademarks of Oracle Corporation.
