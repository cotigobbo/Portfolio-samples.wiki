_This is a simulated contractor brief I completed to demonstrate API documentation skills. The intended audience is backend developers with REST APIs experience but no FHIR background. The intent of this guide is to take developers from zero to a working API call. This is not intended to be a full reference document._

MediSync is a health data interoperability platform that allows healthcare applications to read and write patient records, appointments, and clinical notes. It follows the FHIR R4 standard for data structures, wrapped in a simplified REST API so you don't need prior FHIR experience to get started.
By the end of this guide, you will have authenticated with the MediSync API, retrieved a patient record, and created an appointment. All requests and responses use JSON.

1. Create an account:

Go to the MediSync Developer Portal to register your application. You will receive a `client_id` and `client_secret`. You will need these for the next step.


2. Request a token:

MediSync uses OAuth 2.0 client credentials.

Use `POST /oauth/token` with your `client_id` and `client_secret` to obtain a bearer token.
The request body must include a scope, which details the access levels for your application. For the purposes of this tutorial, the necessary scopes are `records:read`, `appointments:read`, `appointments:write`.
You can see a detailed account of all different access levels in the _Scopes_ section.

```
curl --location https://auth.medisync.io/oauth/token \
--header 'Content-Type: application/json' \
--data '{  
  "grant_type": "client_credentials",
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "scope": "records:read appointments:read appointments:write"
}'
```

Response:
```json
{
  "access_token": "eyJhbGci...",
  "token_type": "bearer",
  "expires_in": 3600,
  "scope": "records:read appointments:read appointments:write"
}
```

Do not log or expose the access token client-side. Tokens are valid for one hour.


3. Retrieve a patient record:

To retrieve your first patient record, use `GET /patients/{patient_id}` with a known unique patient identifier.

MediSync will return a patient resource in json with the following key fields:
| Field | Type | Description |
|---|---|---|
| `id` | string | MediSync patient identifier |
| `name` | array | Patient name(s). Array of HumanName objects (see note below)|
| `birthDate` | string | ISO 8601 date |
| `gender` | string | `male`, `female`, `other`, `unknown` |
| `identifier` | array | External identifiers (e.g. NHS number, MRN) |

For more information, refer to the _Resources_ section.

Example request:

```
curl --location 'https://api.medisync.io/v1/patients/pat_123' \
--header 'Authorization: Bearer eyJhbGci...'
```

Note: MediSync uses the FHIR R4 specification for data exchange. The data in the patient resource is discrete, but names can consist of many parts, depending on use, context and culture. The name field is an array of structured HumanName objects, each of which can include a human-readable text representation alongside discrete components like family, given, and prefix. To display the patient's name in your application, use `name[0].text`. If unpopulated, fall back to concatenating `given` and `family`.


4. Create an appointment:

To create a new appointment, use `POST /appointments` and populate the following required fields:

| Field | Type | Description |
|---|---|---|
| `status` | string | `booked`, `cancelled`, `fulfilled`, `noshow` |
| `start` | string | ISO 8601 datetime |
| `end` | string | ISO 8601 datetime |
| `participant` | array | Attendees including patient id and status. See note below. |

Example request:

```
curl --location 'https://api.medisync.io/v1/appointments' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGci...' \
--data '{
  "status": "booked",
  "start": "2026-04-01T09:00:00Z",
  "end": "2026-04-01T09:30:00Z",
  "participant": [
    {
      "actor": { "reference": "Patient/pat_123" },
      "status": "accepted"
   }
]
}'
```

Note: The `participant` array requires one or more actors and can include the patient, a practitioner, etc. under the discrete `Reference` type. When creating an appointment, populate with `Patient` and the patient's unique identifier. The `status` refers to the participant's participation status, not the appointment's. It accepts one of four values: `accepted`, `declined`, `tentative`, `needs-action`. See _Resources_ for more information.
 

5. Error handling:

MediSync returns standard HTTP status codes. Error responses include a JSON body:

```json
{
  "error": "invalid_scope",
  "message": "The access token does not include the records:read scope.",
  "request_id": "req_abc123"
}
```

For a full list of error responses, see the _Reference_ section.

Congratulations! You just created your first API calls with MediSync.

- To explore the full API details, head to the _Reference_ page.
- To learn more about the FHIR R4 specification, go to _HL7's website_.
- To learn how to create and update a patient's record, explore our _Tutorials_.

