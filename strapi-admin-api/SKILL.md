---
name: strapi-admin-api
description: >
  Operate any Strapi 5 instance via the Admin API: put STRAPI_URL, ADMIN_EMAIL,
  and ADMIN_PASSWORD in .env.local, login, inspect schemas, upload media into
  folders, and update/publish entries including dynamic-zone image fields. Use
  when the user mentions Strapi Admin API, content-manager, Media Library
  folders, placeholder images, admin credentials, or runs /strapi-admin-api.
---

# Strapi Admin API

## .env.local

If missing, add to the project `.env.local` (never commit):

```
STRAPI_URL=https://<host>
ADMIN_EMAIL=<admin email>
ADMIN_PASSWORD=<admin password>
```

Host-only values are OK. Prefix `https://` if needed; strip a trailing slash.

## Auth

`POST /admin/login` `{email, password}` → `data.token`. Header: `Authorization: Bearer <token>`. Use admin routes only (`/content-manager`, `/upload`, `/content-type-builder`). `/api/*` rejects this JWT.

## Inspect

- `GET /content-manager/content-types`
- `GET /content-type-builder/components`
- List: `GET /content-manager/collection-types/{uid}?page=1&pageSize=100`
- One: `GET /content-manager/collection-types/{uid}/{documentId}`
- Single: `GET /content-manager/single-types/{uid}`

Media objects have `url`+`mime`+`hash`. Schema `multiple: true` → id array.

## Upload

- `GET /upload/folders?pagination[pageSize]=100`
- `POST /upload/folders` `{name, parent: null}` (reuse matching name)
- `POST /upload` multipart `files` + `fileInfo` JSON `{name, alternativeText, caption, folder}`
- Skip when `GET /upload/files?filters[name][$eq]=<name>` hits

## Update

`PUT /content-manager/collection-types/{uid}/{documentId}` (or `single-types/{uid}`). Keep each dynamic-zone `__component` and nested `id`. Media: `[id]` if multiple, numeric `id` if not. Drop GET-only fields (`formats`, `hash`, `folder`, `createdBy`). `POST .../actions/publish` — PUT writes draft. Re-GET to confirm. Leave placeholders that other entries still use.
