# Reference

All addresses start with `https://mmrpatients.org/api/v3`. The [README](README.md) explains pages, limits and values.

- [`GET /patients`](#get-patients): Patients, latest admission first
- [`GET /patients/{id}`](#get-patientsid): One patient with story, updates, weights and photos
- [`GET /seasons`](#get-seasons): Seasons with their numbers, latest first
- [`GET /seasons/{id}`](#get-seasonsid): One season, with statistics
- [`GET /species`](#get-species): Species, by name
- [`GET /species/{id}`](#get-speciesid): One species
- [`GET /habitats`](#get-habitats): Pools and other habitats, by name
- [`GET /habitats/{id}`](#get-habitatsid): One habitat
- [`GET /facilities`](#get-facilities): Facilities patients were received from, by name
- [`GET /facilities/{id}`](#get-facilitiesid): One facility
- [`GET /transports`](#get-transports): Modes of transport to the rescue centre, by name
- [`GET /transports/{id}`](#get-transportsid): One mode of transport
- [`GET /releases`](#get-releases): Releases, latest first
- [`GET /releases/{id}`](#get-releasesid): One release
- [Objects](#objects): every field of the answers

## GET /patients

Patients, latest admission first.

Returns `data`: list of [PatientSummary](#patientsummary) or [Patient](#patient), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `search` | string | Words to find in ID, name, nickname, place found, reason for admission and who named the patient. All words must match. |
| `season` | list of string | Slug of a season such as 2026, or "current". Separate several with commas. |
| `species` | list of string | Slug of a species, e.g. harbour-seal. Separate several with commas. |
| `status` | list of string | Where the patient is now. Separate several with commas. One of: `in-care`, `released`, `transferred`, `disentangled`, `deceased`. |
| `sex` | list of string | Sex of the animal. Separate several with commas. One of: `male`, `female`, `unknown`. |
| `habitat` | list of string | Slug of the habitat the patient lives in. Separate several with commas. |
| `facility` | list of string | Slug of the facility the patient was received from. Separate several with commas. |
| `transport` | list of string | Slug of the mode of transport to the rescue centre. Separate several with commas. |
| `release` | list of string | Slug of a release. Separate several with commas. |
| `critical` | boolean | Only patients in critical condition (true), or all others (false). |
| `adoptable` | boolean | Only patients with a symbolic adoption (true), or all others (false). |
| `tracked` | boolean | Only patients with a satellite tracking map (true), or all others (false). |
| `admitted_from` | date | Admitted on this day or later. |
| `admitted_to` | date | Admitted on this day or earlier. |
| `released_from` | date | Released on this day or later. |
| `released_to` | date | Released on this day or earlier. |
| `updated_since` | string | Changed on the website at this time or later. A day, or a time in UTC. |
| `sort` | string | What to sort by. Patients without that value come last. One of: `admitted_on`, `released_on`, `updated_at`, `name`, `id`, `days_in_care`, `admission_weight_kg`, `release_weight_kg`. |
| `order` | string | Default: asc for name and id, otherwise desc. One of: `asc`, `desc`. |
| `detail` | string | full adds everything from the page of the patient: story, updates, weights, photos. One of: `summary`, `full`. |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/patients?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "id": "PV2684",
      "post_id": 41255,
      "name": "Quadra",
      "nickname": null,
      "species": {
        "slug": "harbour-seal",
        "name": "Harbour Seal"
      },
      "sex": "female",
      "status": "released",
      "is_critical": false,
      "seasons": [
        "2026"
      ],
      "days_in_care": 74,
      "habitat": null,
      "admitted_on": "2026-09-08",
      "found_at": "Cowichan Bay",
      "admission_reason": "Emaciated, Dehydrated",
      "admission_weight_kg": 10.5,
      "readmitted_on": null,
      "released_on": "2026-11-21",
      "release_site": "Salt Spring Island",
      "release_weight_kg": 24.8,
      "release": {
        "slug": "2026-11-21-salt-spring-island",
        "name": "2026/11/21 - Salt Spring Island"
      },
      "transferred_on": null,
      "transferred_to": null,
      "died_on": null,
      "named_by": null,
      "tracking_url": null,
      "adoption_url": null,
      "photo": {
        "url": "https://mmrpatients.org/wp-content/uploads/2026/09/2m9a0007-1024x683.jpg",
        "width": 1024,
        "height": 683,
        "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/09/2m9a0007-380x250.jpg",
        "description": "Photo of Quadra"
      },
      "updates_count": 0,
      "guestbook_entries": 0,
      "updated_at": "2026-11-27T03:40:55Z",
      "url": "https://mmrpatients.org/patient/pv2684-quadra/",
      "markdown_url": "https://mmrpatients.org/patient/pv2684-quadra.md",
      "api_url": "https://mmrpatients.org/api/v3/patients/PV2684"
    }
  ],
  "pagination": {
    "total": 922,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/patients?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /patients/{id}

One patient with story, updates, weights and photos.

Returns `data`: [Patient](#patient)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Patient ID such as PV2658, or the post_id. |

```
curl "https://mmrpatients.org/api/v3/patients/PV2658"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "id": "PV2658",
    "post_id": 40806,
    "name": "BeaverTail",
    "nickname": null,
    "species": {
      "slug": "harbour-seal",
      "name": "Harbour Seal"
    },
    "sex": "female",
    "status": "in-care",
    "is_critical": false,
    "seasons": [
      "2026"
    ],
    "days_in_care": 148,
    "habitat": {
      "slug": "rockfish-pool",
      "name": "Rockfish Pool"
    },
    "admitted_on": "2026-07-30",
    "found_at": "North Vancouver",
    "admission_reason": "Emaciated, Maternal Separation",
    "admission_weight_kg": 6.6,
    "readmitted_on": null,
    "released_on": null,
    "release_site": null,
    "release_weight_kg": null,
    "release": null,
    "transferred_on": null,
    "transferred_to": null,
    "died_on": null,
    "named_by": null,
    "tracking_url": null,
    "adoption_url": "https://vammrs.donorsupport.co/page/beavertailadopt",
    "photo": {
      "url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-1024x683.jpg",
      "width": 1024,
      "height": 683,
      "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-380x250.jpg",
      "description": "Photo of BeaverTail"
    },
    "updates_count": 2,
    "guestbook_entries": 1,
    "updated_at": "2026-10-29T19:46:09Z",
    "url": "https://mmrpatients.org/patient/pv2658-beavertail/",
    "markdown_url": "https://mmrpatients.org/patient/pv2658-beavertail.md",
    "api_url": "https://mmrpatients.org/api/v3/patients/PV2658",
    "received_from": [],
    "original_admission_on": null,
    "original_weight_kg": null,
    "transported_by": [],
    "previous_release": null,
    "readmission": null,
    "progress": {
      "slug": "pre-release",
      "name": "Pre-Release Pool"
    },
    "transfer_reason": null,
    "transfer_comment": null,
    "release_comment": null,
    "death_comment": null,
    "story": null,
    "naming_story": null,
    "live_video_url": null,
    "weights": [],
    "updates": [
      {
        "date": "2026-08-20",
        "text": "BeaverTail is doing great and will soon be weaned onto herring!",
        "photo": {
          "url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-34-1024x683.jpg",
          "width": 1024,
          "height": 683,
          "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-34-380x250.jpg",
          "description": "Photo of BeaverTail"
        },
        "video_url": null
      },
      {
        "date": "2026-08-03",
        "text": "BeaverTail is settling in to life at the rescue centre and doing well!",
        "photo": {
          "url": "https://mmrpatients.org/wp-content/uploads/2026/08/beavertail-1024x683.jpg",
          "width": 1024,
          "height": 683,
          "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/08/beavertail-380x250.jpg",
          "description": "Photo of BeaverTail"
        },
        "video_url": null
      }
    ],
    "photos": [
      {
        "url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-1024x683.jpg",
        "width": 1024,
        "height": 683,
        "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-380x250.jpg",
        "description": "Photo of BeaverTail"
      },
      {
        "url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-1-1024x683.jpg",
        "width": 1024,
        "height": 683,
        "thumbnail_url": "https://mmrpatients.org/wp-content/uploads/2026/07/beavertail-1-380x250.jpg",
        "description": "Photo of BeaverTail"
      }
    ],
    "release_photos": []
  }
}
```

## GET /seasons

Seasons with their numbers, latest first.

Returns `data`: list of [SeasonSummary](#seasonsummary), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/seasons?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "2026",
      "name": "2026",
      "is_current": true,
      "description": null,
      "patients": {
        "total": 87,
        "in_care": 2,
        "released": 71,
        "transferred": 0,
        "disentangled": 0,
        "deceased": 14
      },
      "species": [
        {
          "slug": "harbour-seal",
          "name": "Harbour Seal",
          "patients": 84
        },
        {
          "slug": "california-sea-lion",
          "name": "California Sea Lion",
          "patients": 2
        }
      ],
      "url": "https://mmrpatients.org/list/",
      "markdown_url": "https://mmrpatients.org/season/2026.md",
      "api_url": "https://mmrpatients.org/api/v3/seasons/2026"
    }
  ],
  "pagination": {
    "total": 9,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/seasons?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /seasons/{id}

One season, with statistics.

Returns `data`: [Season](#season)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug such as 2026, or "current". |

```
curl "https://mmrpatients.org/api/v3/seasons/2026"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "2026",
    "name": "2026",
    "is_current": true,
    "description": null,
    "patients": {
      "total": 87,
      "in_care": 2,
      "released": 71,
      "transferred": 0,
      "disentangled": 0,
      "deceased": 14
    },
    "species": [
      {
        "slug": "harbour-seal",
        "name": "Harbour Seal",
        "patients": 84
      },
      {
        "slug": "california-sea-lion",
        "name": "California Sea Lion",
        "patients": 2
      }
    ],
    "statistics": [
      {
        "title": "Heavyweights",
        "measure": "Weight at release",
        "unit": "kg",
        "patients": [
          {
            "place": 1,
            "id": "PV2639",
            "name": "Wolfe",
            "value": 33.95
          },
          {
            "place": 2,
            "id": "PV2679",
            "name": "Saltspring",
            "value": 33.7
          }
        ]
      },
      {
        "title": "Lightweights",
        "measure": "Weight at admission",
        "unit": "kg",
        "patients": [
          {
            "place": 1,
            "id": "PV2631",
            "name": "Toonie",
            "value": 5.1
          },
          {
            "place": 2,
            "id": "PV2661",
            "name": "Rick Mercer",
            "value": 5.7
          }
        ]
      }
    ],
    "url": "https://mmrpatients.org/list/",
    "markdown_url": "https://mmrpatients.org/season/2026.md",
    "api_url": "https://mmrpatients.org/api/v3/seasons/2026"
  }
}
```

## GET /species

Species, by name.

Returns `data`: list of [Species](#species), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/species?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "california-sea-lion",
      "name": "California Sea Lion",
      "description": null,
      "scientific_name": "Zalophus californianus",
      "patients": 6,
      "url": "https://mmrpatients.org/species/california-sea-lion/",
      "api_url": "https://mmrpatients.org/api/v3/species/california-sea-lion",
      "patients_url": "https://mmrpatients.org/api/v3/patients?species=california-sea-lion"
    }
  ],
  "pagination": {
    "total": 9,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/species?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /species/{id}

One species.

Returns `data`: [Species](#species)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug from the list. |

```
curl "https://mmrpatients.org/api/v3/species/harbour-seal"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "harbour-seal",
    "name": "Harbour Seal",
    "description": null,
    "scientific_name": "Phoca vitulina",
    "patients": 900,
    "url": "https://mmrpatients.org/species/harbour-seal/",
    "api_url": "https://mmrpatients.org/api/v3/species/harbour-seal",
    "patients_url": "https://mmrpatients.org/api/v3/patients?species=harbour-seal"
  }
}
```

## GET /habitats

Pools and other habitats, by name.

Returns `data`: list of [Habitat](#habitat), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/habitats?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "antechamber",
      "name": "Ante-chamber (Harbour & Ellie)",
      "description": null,
      "patients": 0,
      "url": "https://mmrpatients.org/habitat/antechamber/",
      "api_url": "https://mmrpatients.org/api/v3/habitats/antechamber",
      "patients_url": "https://mmrpatients.org/api/v3/patients?habitat=antechamber"
    }
  ],
  "pagination": {
    "total": 18,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/habitats?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /habitats/{id}

One habitat.

Returns `data`: [Habitat](#habitat)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug from the list. |

```
curl "https://mmrpatients.org/api/v3/habitats/rockfish-pool"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "rockfish-pool",
    "name": "Rockfish Pool",
    "description": "This is a large pre-release pool that houses many patients. Animals that have already demonstrated that they can eat fish on their own are placed in a larger pool like this where they can learn how to compete for fish and socialize with other harbour seals.",
    "patients": 2,
    "url": "https://mmrpatients.org/habitat/rockfish-pool/",
    "api_url": "https://mmrpatients.org/api/v3/habitats/rockfish-pool",
    "patients_url": "https://mmrpatients.org/api/v3/patients?habitat=rockfish-pool"
  }
}
```

## GET /facilities

Facilities patients were received from, by name.

Returns `data`: list of [Facility](#facility), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/facilities?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "bcspca",
      "name": "BCSPCA",
      "description": null,
      "patients": 2,
      "url": "https://mmrpatients.org/facility/bcspca/",
      "api_url": "https://mmrpatients.org/api/v3/facilities/bcspca",
      "patients_url": "https://mmrpatients.org/api/v3/patients?facility=bcspca"
    }
  ],
  "pagination": {
    "total": 5,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/facilities?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /facilities/{id}

One facility.

Returns `data`: [Facility](#facility)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug from the list. |

```
curl "https://mmrpatients.org/api/v3/facilities/iwncc"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "iwncc",
    "name": "IWNCC",
    "description": "Island Wildlife Natural Care Centre, Salt Spring Island",
    "patients": 297,
    "url": "https://mmrpatients.org/facility/iwncc/",
    "api_url": "https://mmrpatients.org/api/v3/facilities/iwncc",
    "patients_url": "https://mmrpatients.org/api/v3/patients?facility=iwncc"
  }
}
```

## GET /transports

Modes of transport to the rescue centre, by name.

Returns `data`: list of [Transport](#transport), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/transports?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "air-nootka",
      "name": "Air Nootka",
      "description": null,
      "patients": 1,
      "url": "https://mmrpatients.org/transport/air-nootka/",
      "api_url": "https://mmrpatients.org/api/v3/transports/air-nootka",
      "patients_url": "https://mmrpatients.org/api/v3/patients?transport=air-nootka"
    }
  ],
  "pagination": {
    "total": 13,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/transports?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /transports/{id}

One mode of transport.

Returns `data`: [Transport](#transport)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug from the list. |

```
curl "https://mmrpatients.org/api/v3/transports/bc-ferries"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "bc-ferries",
    "name": "BC Ferries",
    "description": null,
    "patients": 11,
    "url": "https://mmrpatients.org/transport/bc-ferries/",
    "api_url": "https://mmrpatients.org/api/v3/transports/bc-ferries",
    "patients_url": "https://mmrpatients.org/api/v3/patients?transport=bc-ferries"
  }
}
```

## GET /releases

Releases, latest first.

Returns `data`: list of [Release](#release), and `pagination`: [Pagination](#pagination)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `limit` | integer | Items per answer, 1 to 100. Default 20. |
| `offset` | integer | Items to skip. Default 0. |

```
curl "https://mmrpatients.org/api/v3/releases?limit=1"
```

Example answer:

```json
{
  "data": [
    {
      "slug": "2026-12-21-tsawwassen-beach",
      "name": "2026/12/21 - Tsawwassen Beach",
      "description": null,
      "date": "2026-12-21",
      "site": "Tsawwassen Beach",
      "patients": 3,
      "url": "https://mmrpatients.org/release/2026-12-21-tsawwassen-beach/",
      "api_url": "https://mmrpatients.org/api/v3/releases/2026-12-21-tsawwassen-beach",
      "patients_url": "https://mmrpatients.org/api/v3/patients?release=2026-12-21-tsawwassen-beach"
    }
  ],
  "pagination": {
    "total": 201,
    "limit": 1,
    "offset": 0,
    "next": "https://mmrpatients.org/api/v3/releases?limit=1&offset=1",
    "previous": null
  }
}
```

## GET /releases/{id}

One release.

Returns `data`: [Release](#release)

| Parameter | Type | Meaning |
| --- | --- | --- |
| `id` | in the address | Slug from the list. |

```
curl "https://mmrpatients.org/api/v3/releases/2026-12-21-tsawwassen-beach"
```

Example answer:

Long lists are cut to 2 entries here.

```json
{
  "data": {
    "slug": "2026-12-21-tsawwassen-beach",
    "name": "2026/12/21 - Tsawwassen Beach",
    "description": null,
    "date": "2026-12-21",
    "site": "Tsawwassen Beach",
    "patients": 3,
    "url": "https://mmrpatients.org/release/2026-12-21-tsawwassen-beach/",
    "api_url": "https://mmrpatients.org/api/v3/releases/2026-12-21-tsawwassen-beach",
    "patients_url": "https://mmrpatients.org/api/v3/patients?release=2026-12-21-tsawwassen-beach"
  }
}
```

## Objects

Every field is always there. `null` means "not known" or "does not apply".

### PatientSummary

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Patient ID, e.g. PV2658. |
| `post_id` | integer | Number of the patient's page on the website. Also works in the address instead of the ID. |
| `name` | string | Name given at the rescue centre. |
| `nickname` | string or null | Second name, if there is one. |
| `species` | [Group](#group) or null | Species of the animal. |
| `sex` | string or null | null if not known. One of: `male`, `female`. |
| `status` | string | Where the patient is now. "disentangled" animals were freed on site and never came into care. One of: `in-care`, `released`, `transferred`, `disentangled`, `deceased`. |
| `is_critical` | boolean | Whether the patient is marked as being in critical condition. |
| `seasons` | list of string | Slugs of the seasons, latest first. More than one if the patient came back. |
| `days_in_care` | integer or null | Counts up to today while the patient is in care. For patients that came back, both stays together. null if a date is missing, and for disentangled animals. |
| `habitat` | [Group](#group) or null | Pool the patient lives in. Only for patients in care. |
| `admitted_on` | date or null | Day of admission. |
| `found_at` | string or null | Place where the animal was found. |
| `admission_reason` | string or null | Reason for admission. |
| `admission_weight_kg` | number or null | Weight at admission. |
| `readmitted_on` | date or null | Day of the second admission, for patients that came back. |
| `released_on` | date or null | Day of release. For patients that came back, only the second release: the first one is in the complete patient, as previous_release. |
| `release_site` | string or null | Place of release. |
| `release_weight_kg` | number or null | Weight at release. |
| `release` | [Group](#group) or null | Release event, often with several animals. |
| `transferred_on` | date or null | Day the patient moved to another facility. |
| `transferred_to` | string or null | Facility the patient moved to. |
| `died_on` | date or null | Day of death. |
| `named_by` | string or null | Person or group that is recognized with the name. |
| `tracking_url` | URL or null | Satellite tracking map. |
| `adoption_url` | URL or null | Page for a symbolic adoption. |
| `photo` | [Photo](#photo) or null | Main photo. |
| `updates_count` | integer | Number of updates. The updates themselves are in the complete patient. |
| `guestbook_entries` | integer | Number of guestbook entries. Their text is only on the website. |
| `updated_at` | time | Last change, in UTC. |
| `url` | URL | Page on the website. |
| `markdown_url` | URL | The same page as plain Markdown, for AI assistants. |
| `api_url` | URL | The complete patient in this API. |

### Patient

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | string | Patient ID, e.g. PV2658. |
| `post_id` | integer | Number of the patient's page on the website. Also works in the address instead of the ID. |
| `name` | string | Name given at the rescue centre. |
| `nickname` | string or null | Second name, if there is one. |
| `species` | [Group](#group) or null | Species of the animal. |
| `sex` | string or null | null if not known. One of: `male`, `female`. |
| `status` | string | Where the patient is now. "disentangled" animals were freed on site and never came into care. One of: `in-care`, `released`, `transferred`, `disentangled`, `deceased`. |
| `is_critical` | boolean | Whether the patient is marked as being in critical condition. |
| `seasons` | list of string | Slugs of the seasons, latest first. More than one if the patient came back. |
| `days_in_care` | integer or null | Counts up to today while the patient is in care. For patients that came back, both stays together. null if a date is missing, and for disentangled animals. |
| `habitat` | [Group](#group) or null | Pool the patient lives in. Only for patients in care. |
| `admitted_on` | date or null | Day of admission. |
| `found_at` | string or null | Place where the animal was found. |
| `admission_reason` | string or null | Reason for admission. |
| `admission_weight_kg` | number or null | Weight at admission. |
| `readmitted_on` | date or null | Day of the second admission, for patients that came back. |
| `released_on` | date or null | Day of release. For patients that came back, only the second release: the first one is in the complete patient, as previous_release. |
| `release_site` | string or null | Place of release. |
| `release_weight_kg` | number or null | Weight at release. |
| `release` | [Group](#group) or null | Release event, often with several animals. |
| `transferred_on` | date or null | Day the patient moved to another facility. |
| `transferred_to` | string or null | Facility the patient moved to. |
| `died_on` | date or null | Day of death. |
| `named_by` | string or null | Person or group that is recognized with the name. |
| `tracking_url` | URL or null | Satellite tracking map. |
| `adoption_url` | URL or null | Page for a symbolic adoption. |
| `photo` | [Photo](#photo) or null | Main photo. |
| `updates_count` | integer | Number of updates. The updates themselves are in the complete patient. |
| `guestbook_entries` | integer | Number of guestbook entries. Their text is only on the website. |
| `updated_at` | time | Last change, in UTC. |
| `url` | URL | Page on the website. |
| `markdown_url` | URL | The same page as plain Markdown, for AI assistants. |
| `api_url` | URL | The complete patient in this API. |
| `received_from` | list of [Group](#group) | Facilities that cared for the patient before. |
| `original_admission_on` | date or null | Admission at that facility. |
| `original_weight_kg` | number or null | Weight at that facility. |
| `transported_by` | list of [Group](#group) | Modes of transport to the rescue centre. |
| `previous_release` | [PreviousRelease](#previousrelease) or null | First release, for patients that came back. |
| `readmission` | [Readmission](#readmission) or null | Second stay, for patients that came back. |
| `progress` | [Group](#group) or null | Stage of rehabilitation, only for harbour seals in care. |
| `transfer_reason` | string or null | Why the patient was transferred. |
| `transfer_comment` | string or null | Note about the transfer. |
| `release_comment` | string or null | Note about the release. |
| `death_comment` | string or null | Note about the death. |
| `story` | string or null | Introduction of the patient. |
| `naming_story` | string or null | How the name came to be. |
| `live_video_url` | URL or null | Live video of the patient. |
| `weights` | list of [Weight](#weight) | Weight over time. Empty if there is only the weight at admission. |
| `updates` | list of [Update](#update) | News about the patient, latest first. |
| `photos` | list of [Photo](#photo) | Photos from the gallery. |
| `release_photos` | list of [Photo](#photo) | Photos of the release. |

### Group

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |

### Photo

| Field | Type | Meaning |
| --- | --- | --- |
| `url` | URL | Large version. |
| `width` | integer | Width of the large version in pixels. |
| `height` | integer | Height of the large version in pixels. |
| `thumbnail_url` | URL | Small version. |
| `description` | string | Text for people who cannot see the photo. |

### Weight

| Field | Type | Meaning |
| --- | --- | --- |
| `date` | date or null | Day of weighing. |
| `weight_kg` | number | Weight on that day. |

### Update

| Field | Type | Meaning |
| --- | --- | --- |
| `date` | date or null | Day of the update. |
| `text` | string or null | Text of the update. |
| `photo` | [Photo](#photo) or null | Photo of the update. |
| `video_url` | URL or null | Video, usually on YouTube. |

### PreviousRelease

| Field | Type | Meaning |
| --- | --- | --- |
| `date` | date or null | Day of the first release. |
| `site` | string or null | Place of the first release. |
| `weight_kg` | number or null | Weight at the first release. |
| `release` | [Group](#group) or null | Release event, often with several animals. |
| `comment` | string or null | Note about the first release. |
| `days_in_care` | integer or null | Length of the first stay. |

### Readmission

| Field | Type | Meaning |
| --- | --- | --- |
| `date` | date | Day of the second admission. |
| `found_at` | string or null | Place where the animal was found again. |
| `reason` | string or null | Reason for the second admission. |
| `weight_kg` | number or null | Weight at the second admission. |
| `days_in_care` | integer or null | Length of the second stay. |

### SeasonSummary

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `is_current` | boolean | Whether this is the season "current" stands for. |
| `description` | string or null | Text from the website. |
| `patients` | [SeasonCounts](#seasoncounts) | Number of patients by status. |
| `species` | list of [SpeciesCount](#speciescount) | Number of patients by species, most common first. |
| `url` | URL | Page on the website. |
| `markdown_url` | URL | The season as plain Markdown, for AI assistants. |
| `api_url` | URL | The season with statistics in this API. |

### Season

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `is_current` | boolean | Whether this is the season "current" stands for. |
| `description` | string or null | Text from the website. |
| `patients` | [SeasonCounts](#seasoncounts) | Number of patients by status. |
| `species` | list of [SpeciesCount](#speciescount) | Number of patients by species, most common first. |
| `url` | URL | Page on the website. |
| `markdown_url` | URL | The season as plain Markdown, for AI assistants. |
| `api_url` | URL | The season with statistics in this API. |
| `statistics` | list of [Ranking](#ranking) | Top ten lists of released, transferred and current patients. |

### SeasonCounts

| Field | Type | Meaning |
| --- | --- | --- |
| `total` | integer | All patients of the season. |
| `in_care` | integer | Still in care. |
| `released` | integer | Released. |
| `transferred` | integer | Moved to another facility. |
| `disentangled` | integer | Freed on site, never in care. |
| `deceased` | integer | Died. |

### SpeciesCount

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `patients` | integer | Patients of this species in the season. |

### Ranking

| Field | Type | Meaning |
| --- | --- | --- |
| `title` | string | Title to show, e.g. Heavyweights. |
| `measure` | string | What is compared, e.g. Weight at release. |
| `unit` | string | Unit of the values, e.g. kg. |
| `patients` | list of [RankedPatient](#rankedpatient) | Patients, first place first. |

### RankedPatient

| Field | Type | Meaning |
| --- | --- | --- |
| `place` | integer | Patients with the same value share a place. |
| `id` | string | Patient ID. |
| `name` | string | Name of the patient. |
| `value` | number | Weight or number of days, see unit. |

### Species

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `description` | string or null | Text from the website. |
| `patients` | integer | Number of patients. |
| `url` | URL | Page on the website. |
| `api_url` | URL | This item in the API. |
| `patients_url` | URL | List of these patients in the API. |
| `scientific_name` | string or null | Scientific name. |

### Habitat

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `description` | string or null | Text from the website. |
| `patients` | integer | Number of patients. |
| `url` | URL | Page on the website. |
| `api_url` | URL | This item in the API. |
| `patients_url` | URL | List of these patients in the API. |

### Facility

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `description` | string or null | Text from the website. |
| `patients` | integer | Number of patients. |
| `url` | URL | Page on the website. |
| `api_url` | URL | This item in the API. |
| `patients_url` | URL | List of these patients in the API. |

### Transport

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `description` | string or null | Text from the website. |
| `patients` | integer | Number of patients. |
| `url` | URL | Page on the website. |
| `api_url` | URL | This item in the API. |
| `patients_url` | URL | List of these patients in the API. |

### Release

| Field | Type | Meaning |
| --- | --- | --- |
| `slug` | string | Use it in filters and addresses. |
| `name` | string | Name to show. |
| `description` | string or null | Text from the website. |
| `patients` | integer | Number of patients. |
| `url` | URL | Page on the website. |
| `api_url` | URL | This item in the API. |
| `patients_url` | URL | List of these patients in the API. |
| `date` | date or null | Day of the release. |
| `site` | string or null | Place of the release. |

### Pagination

| Field | Type | Meaning |
| --- | --- | --- |
| `total` | integer | Items that match, on all pages. |
| `limit` | integer | Items per answer. |
| `offset` | integer | Items skipped. |
| `next` | URL or null | Next page. null on the last one. |
| `previous` | URL or null | Previous page. null on the first one. |

### Error

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | integer | Same as the HTTP status. |
| `code` | string | For programs. One of: `invalid_parameter`, `not_found`, `method_not_allowed`, `too_many_requests`. |
| `message` | string | For people. |
| `documentation` | URL | Where to read more. |

```json
{
  "error": {
    "status": 400,
    "code": "invalid_parameter",
    "message": "\"limit\" must be a whole number from 1 to 100.",
    "documentation": "https://mmrpatients.org/api/v3/openapi.json"
  }
}
```
