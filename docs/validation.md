# Validation

Two checks were captured on 17 December 2026, in order. The first is the anonymous read. The second is the delete.

## 1. Anonymous read was denied, then succeeded

Hosting was enabled with index document `index.html` and error document `error.html`. The website endpoint was opened while the objects were still private.

![403 Access Denied](../evidence/endpoint-access-denied.png)

| Field | Value |
|---|---|
| Code | `AccessDenied` |
| Message | `Access Denied` |
| Request ID | `AEF6VP57D95984QY` |

Public read was granted on `nextworkprojectlink1.html` and on the image folder. The page was loaded again.

![Page rendered with images](../evidence/website-rendered.png)

The pass condition for this check is the rendered page, with the image row loaded from `NextWork - Everyone should be in a job they love.files`. That result shows anonymous read of the HTML and of those image objects.

A request to the website endpoint after the session returned 403. This section records the session, not a later state of the bucket.

## 2. Delete of the page was denied

The bucket policy in [policy/deny-delete-page.json](../policy/deny-delete-page.json) denies `s3:DeleteObject` on `nextworkprojectlink1.html` for principal `*`.

`cybergeorge` selected that object and confirmed the delete.

![Failed delete, Access denied](../evidence/delete-denied.png)

| Field | Value |
|---|---|
| Source | `s3://nextwork-website-project-cybergeorge` |
| Successfully deleted | 0 objects |
| Failed to delete | 1 object, 58.8 KB |
| Name | `nextworkprojectlink1.html` |
| Type | html |
| Last modified | 17 December 2026, 21:47:00 (UTC-05:00) |
| Error | Access denied |

The pass condition is that row: the object is still listed, the success count is 0, and the error is Access denied. The console user is the same `cybergeorge` shown in the header, which is the result expected from `Principal: "*"` on an explicit deny.

## Scope of the captured checks

The captures record anonymous read of the published page and a denied delete of `nextworkprojectlink1.html`. A delete of an image object, a write of a new key, and a request for `/` against `index.html` sit outside this statement and outside these two tests.
