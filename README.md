# Marine Mammal Rescue patient API

Every patient of the marine mammal rescue centre in Vancouver, as shown on [mmrpatients.org](https://mmrpatients.org), as JSON: seals, sea lions, sea otters and others, with their weights, photos, updates and releases.

Read only, no login, no key. It can be called from any website or program.

```
curl "https://mmrpatients.org/api/v3/patients?season=current&status=in-care"
```

- **[Reference](reference.md):** every address, parameter and field, with real answers
- **[openapi.json](openapi.json):** the same for programs, such as Postman or code generators. The live version is at <https://mmrpatients.org/api/v3/openapi.json>

## Shape of an answer

One item is in `data`:

```json
{ "data": { "id": "PV2658", "name": "BeaverTail", "status": "in-care" } }
```

Lists also have `pagination`:

```json
{
  "data": [ { "id": "PV2684" }, { "id": "PV2683" } ],
  "pagination": {
    "total": 922,
    "limit": 2,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/patients?limit=2&offset=2",
    "previous": null
  }
}
```

These examples are shortened. The [reference](reference.md) has complete ones.

## Examples

| To get | Use |
| --- | --- |
| Patients in care now | `/patients?season=current&status=in-care` |
| Everything about one patient | `/patients/PV2658` |
| Sea otters, by name | `/patients?species=sea-otter&sort=name` |
| Released in November 2026 | `/patients?released_from=2026-11-01&released_to=2026-11-30` |
| Several statuses at once | `/patients?status=released,transferred` |
| Only what changed since a day | `/patients?updated_since=2026-12-01` |
| The current season in numbers | `/seasons/current` |

All patients with everything, in JavaScript:

```js
let url = 'https://mmrpatients.org/api/v3/patients?detail=full&limit=100';
const patients = [];

while (url) {
	const { data, pagination } = await (await fetch(url)).json();
	patients.push(...data);
	url = pagination.next;
}
```

## Good to know

- Every field is always there. `null` means "not known" or "does not apply".
- Dates are days in British Columbia, such as `2026-12-24`. `updated_at` is a time in UTC.
- Weights are in kilograms. Texts are plain text, without HTML.
- `habitat` only finds patients in care, because the pool is not kept afterwards.
- New fields can appear at any time. Fields are not renamed or removed within version 3.

## Limit

60 requests per minute for each visitor. Every answer has the headers `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` (seconds). After too many requests, the answer has status 429 and `Retry-After` says how many seconds to wait.

Answers can be kept for five minutes. If you send the `ETag` of an answer back as `If-None-Match`, you get an empty 304 when nothing has changed.

## Errors

| Status | Code | Reason |
| --- | --- | --- |
| 400 | `invalid_parameter` | A parameter or its value is not known. The message says what is allowed |
| 404 | `not_found` | No such address, patient or group |
| 405 | `method_not_allowed` | Something other than GET |
| 429 | `too_many_requests` | More than 60 requests in a minute |

## Markdown for AI assistants

Patients and seasons also have a plain text version: <https://mmrpatients.org/patient/pv2658-beavertail.md> or <https://mmrpatients.org/season/2026.md>.
