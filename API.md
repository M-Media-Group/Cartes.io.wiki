# Introduction

Cartes.io is built atop a powerful API. You can use this API to create maps and markers, as well as get up to date info.

API base:
```http
https://cartes.io/
```

## Use Cases

There are many reasons to use the Gophish API. The most common use case is to gather report information for a given campaign, so that you can build custom reports in software you're most familiar with, such as Excel or Numbers.

However, automating the creation of campaigns and campaign attributes such as templates, landing pages, and more provides the ability to create a fully automated phishing simulation program. This would allow campaigns to be run throughout the year automatically. This also allows the Gophish administrator to be included in the campaigns, since they wouldn't know exactly which day it would start!

## Authorization

You can use the API without authorisation. When you create a marker or a map, each will return a token. You must use this token for further actions on the resource.

### Authorization for maps

You do not need an API key to create maps. When you create a map via API, it will return the map object with a token field. This token will only be returned once, and is required to edit or delete the resource you just created.

### Authorization for markers

| Map setting | Required parameter | Type | Description |
| :--- | :--- | :--- | :--- |
| Anyone can create markers | - | - | - |
| Only logged in people can create markers | `api_key` or `map_token` | `string` | - |
| Only the map owner can create markers | `map_token` | `string` | - |

If the map settings allow anyone to create markers, you do not need an API key to create markers.

If the map settings allow only logged in people to create markers, you need an API key to create markers. To authenticate an API request, you should provide your API key in the `Authorization` header.

Regardless of the map settings, you can create markers if you have the map token.

When you create a marker via API, it will return the marker object with a token field. This token will only be returned once, and is required to edit or delete the resource you just created.

### Other authorization info

```http
GET /api/campaigns/?api_key=12345678901234567890123456789012
```

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `api_key` | `string` | **Required**. Your Gophish API key |

## Responses

Many API endpoints return the JSON representation of the resources created or edited. However, if an invalid request is submitted, or some other error occurs, Gophish returns a JSON response in the following format:

```javascript
{
  "message" : string,
  "success" : bool,
  "data"    : string
}
```

The `message` attribute contains a message commonly used to indicate errors or, in the case of deleting a resource, success that the resource was properly deleted.

The `success` attribute describes if the transaction was successful or not.

The `data` attribute contains any other metadata associated with the response. This will be an escaped string containing JSON data.

## Status Codes

Gophish returns the following status codes in its API:

| Status Code | Description |
| :--- | :--- |
| 200 | `OK` |
| 201 | `CREATED` |
| 400 | `BAD REQUEST` |
| 404 | `NOT FOUND` |
| 500 | `INTERNAL SERVER ERROR` |

## Endpoints

### Maps

#### Get all public maps

```http
GET /api/maps
```

#### Create a map

```http
POST /api/maps
```

Parameters to pass:
```json
{
  "title": "nullable|string|max:191",
  "slug": "nullable|string|max:255",
  "description": "nullable|string",
  "privacy": "nullable|in:public,unlisted,private",
  "users_can_create_incidents": "nullable|in:yes,only_logged_in,no"
}
```

#### Get a single map

```http
GET /api/maps/{map-id}
```

#### Edit a single map

```http
PUT /api/maps/{map-id}
```

#### Delete a single map

```http
DELETE /api/maps/{map-id}
```

### Markers

#### Get all markers on a map

```http
GET /api/maps/{map-id}/markers
```

#### Create a marker on a map

```http
POST /api/maps/{map-id}/markers
```

#### Get a single marker on a map

N/A

#### Edit a marker on a map

N/A

#### Delete a marker on a map

```http
DELETE /api/maps/{map-id}/markers/{marker-id}
```