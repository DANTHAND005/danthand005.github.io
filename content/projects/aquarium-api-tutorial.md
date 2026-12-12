---
title: "Aquarium API Tutorial"
date: 2026-12-10
description: "Every endpoint of the Laravel aquarium API with a request and a response"
draft: false
---

This API keeps track of aquarium tanks, their water readings, and their plants. It has 10 resource endpoints under `/api`. Three of them need a Bearer token from Sanctum: `POST /api/tanks`, `DELETE /api/tanks/{id}` and `POST /api/readings`. I wrote it first in plain PHP for Project 1 and rebuilt it with Laravel for Project 2. The stack runs in Docker, see the [deployment guide](/projects/docker-deployment/).

## What changed from Project 1

| Project 1 (PHP) | Project 2 (Laravel) |
|---|---|
| `http://localhost:8080/tanks` | `http://localhost:8000/api/tanks` |
| One fixed `API_TOKEN` from the environment | Token from `POST /api/login` (Sanctum) |
| Plain PHP, PDO and SQL | Routes, controllers and Eloquent models |
| Invalid input returns `400` | Invalid input returns `422` with an `errors` object |
| Bad id such as `/tanks/abc` returns `400` | Returns `404` |
| `schema.sql` | Migrations and a seeder |

## Setup for the examples

```bash
export BASE_URL=http://localhost:8000
curl -s -X POST "$BASE_URL/api/login" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","password":"demo-password"}'
```

Copy the token from the response and set it:

```bash
export TOKEN='paste-the-token-here'
```

Send `Accept: application/json` and `Content-Type: application/json` on every request. The ids below are examples; use the ids your own requests return. MySQL decimals appear as JSON strings.

## Endpoints

| # | Method | Endpoint | Token |
|---|---|---|---|
| 1 | GET | `/api/tanks` | no |
| 2 | GET | `/api/tanks/{id}` | no |
| 3 | POST | `/api/tanks` | yes |
| 4 | PUT | `/api/tanks/{id}` | no |
| 5 | DELETE | `/api/tanks/{id}` | yes |
| 6 | GET | `/api/tanks/{id}/readings` | no |
| 7 | POST | `/api/readings` | yes |
| 8 | DELETE | `/api/readings/{id}` | no |
| 9 | GET | `/api/tanks/{id}/plants` | no |
| 10 | POST | `/api/plants` | no |
| - | POST | `/api/login` | no, returns a token |
| - | POST | `/api/logout` | yes |

## POST /api/login

Request:

```bash
curl -X POST "$BASE_URL/api/login" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","password":"demo-password"}'
```

Response `200`:

```json
{"token":"1|abcdef..."}
```

Wrong password returns `401` with `{"error":"Invalid credentials"}`. Missing fields return `422`.

## POST /api/logout

Deletes the token used for the request.

```bash
curl -X POST "$BASE_URL/api/logout" -H 'Accept: application/json' -H "Authorization: Bearer $TOKEN"
```

Response `200`:

```json
{"message":"Logged out"}
```

## 1. GET /api/tanks

```bash
curl "$BASE_URL/api/tanks" -H 'Accept: application/json'
```

Response `200`:

```json
[{"id":1,"name":"Living room","gallons":"55.00"},{"id":2,"name":"Shrimp tank","gallons":"10.00"}]
```

## 2. GET /api/tanks/{id}

```bash
curl "$BASE_URL/api/tanks/1" -H 'Accept: application/json'
```

Response `200`:

```json
{"id":1,"name":"Living room","gallons":"55.00"}
```

An unknown id returns `404` with `{"error":"Tank not found"}`.

## 3. POST /api/tanks (token)

```bash
curl -X POST "$BASE_URL/api/tanks" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name":"Office tank","gallons":20}'
```

Response `201`:

```json
{"id":3,"message":"Tank created"}
```

Without a valid token the response is `401`. An empty name returns `422`:

```json
{"errors":{"name":["The name field is required."]}}
```

## 4. PUT /api/tanks/{id}

Send both `name` and `gallons`.

```bash
curl -X PUT "$BASE_URL/api/tanks/3" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"name":"Office tank","gallons":25}'
```

Response `200`:

```json
{"message":"Tank updated"}
```

## 5. DELETE /api/tanks/{id} (token)

Deletes the tank and its readings and plants.

```bash
curl -X DELETE "$BASE_URL/api/tanks/3" \
  -H 'Accept: application/json' -H "Authorization: Bearer $TOKEN"
```

Response `200`:

```json
{"message":"Tank and its readings and plants deleted"}
```

## 6. GET /api/tanks/{id}/readings

```bash
curl "$BASE_URL/api/tanks/1/readings" -H 'Accept: application/json'
```

Response `200`:

```json
[{"id":1,"tank_id":1,"ph":"7.20","temperature_c":"25.50","recorded_at":"2026-12-10 23:00:00"}]
```

## 7. POST /api/readings (token)

pH must be 0 to 14 and temperature 0 to 50 degrees Celsius. The tank must exist.

```bash
curl -X POST "$BASE_URL/api/readings" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"tank_id":1,"ph":7.1,"temperature_c":24}'
```

Response `201`:

```json
{"id":3,"message":"Record created"}
```

## 8. DELETE /api/readings/{id}

```bash
curl -X DELETE "$BASE_URL/api/readings/3" -H 'Accept: application/json'
```

Response `200`:

```json
{"message":"Reading deleted"}
```

An unknown id returns `404` with `{"error":"Reading not found"}`.

## 9. GET /api/tanks/{id}/plants

```bash
curl "$BASE_URL/api/tanks/1/plants" -H 'Accept: application/json'
```

Response `200`:

```json
[{"id":1,"tank_id":1,"name":"Java fern"}]
```

## 10. POST /api/plants

```bash
curl -X POST "$BASE_URL/api/plants" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"tank_id":1,"name":"Anubias"}'
```

Response `201`:

```json
{"id":3,"message":"Record created"}
```

## Status codes

| Status | Meaning |
|---|---|
| 200 / 201 | Success / record created |
| 401 | Missing or invalid token, or wrong login |
| 404 | Route or record not found |
| 405 | Method not allowed |
| 422 | Validation failed |

## Testing

From the `code/` folder run `bash test_curl.sh`, or open `http://localhost:8000/test_client.html` in a browser while the stack is running.
