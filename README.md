# Static website on Amazon S3

### A public page in us-east-1, with deletion of that page denied

S3 · Static website hosting · Object ACLs · Bucket policy

| | |
|---|---|
| **Account** | `515020253665` |
| **Console user** | `cybergeorge` |
| **Region** | `us-east-1` (N. Virginia) |
| **Bucket** | `nextwork-website-project-cybergeorge` |
| **Website endpoint** | `http://nextwork-website-project-cybergeorge.s3-website-us-east-1.amazonaws.com` |
| **Page object** | `nextworkprojectlink1.html` (58.8 KB) |
| **When** | 17 December 2026 |

The bucket stores one HTML page and the image folder that page references. Static website hosting is on. The index document is `index.html` and the error document is `error.html`. The object that was uploaded, rendered, and covered by the delete denial is `nextworkprojectlink1.html`.

The first request to the website endpoint returned **403 Access Denied** while the objects were still private. After public read was granted on the page and the image folder, the page rendered and the images loaded. A bucket policy then denied `s3:DeleteObject` on that page for every principal. The console delete removed nothing: **0 deleted, 1 failed, Access denied**.

| Document | What it covers |
|---|---|
| [Bucket policy](policy/deny-delete-page.json) | The deny statement attached for the delete test |
| [Access control](docs/access-control.md) | Public read on the objects, and the delete deny on one key |
| [Website endpoint](docs/website-endpoint.md) | Hosting settings, the index document, and the image folder |
| [Validation](docs/validation.md) | The 403, the rendered page, and the failed delete |
| [Session evidence](evidence/README.md) | Where each capture sits |

---

## Result

| Check | Result |
|---|---|
| Create the bucket | `nextwork-website-project-cybergeorge` created in `us-east-1`. Object count was 0. |
| Upload the site | `nextworkprojectlink1.html` at 58.8 KB, plus the image folder. |
| Enable hosting | Host a static website. Index document `index.html`. Error document `error.html`. |
| Open the endpoint | 403. `Code: AccessDenied`. Request ID `AEF6VP57D95984QY`. |
| Grant public read | The page rendered, including the images from the companion folder. |
| Delete the page | Failed. Source `s3://nextwork-website-project-cybergeorge`. 0 deleted. 1 object, 58.8 KB, Access denied. |

```mermaid
flowchart LR
    browser["Browser"] --> endpoint["Website endpoint"]
    endpoint --> bucket["nextwork-website-project-cybergeorge"]
    bucket --> page["nextworkprojectlink1.html"]
    bucket --> images["Image folder"]
    page --> images
    policy["Bucket policy"] --> deny["Deny s3:DeleteObject on the page"]
```

---

## Bucket

S3 bucket names are unique across all AWS accounts. `nextwork-website-project-cybergeorge` was available, and the bucket was created in `us-east-1`. The website endpoint is served from that same region.

The object list was empty immediately after creation.

![Bucket nextwork-website-project-cybergeorge created with no objects](evidence/bucket-created.png)

---

## Objects

Two entries were uploaded. The page is `nextworkprojectlink1.html`, 58.8 KB, last modified **17 December 2026, 21:11:24 (UTC-05:00)**. Beside it is the folder `NextWork - Everyone should be in a job they love.files`.

![Uploaded page and image folder](evidence/objects-uploaded.png)

The HTML refers to images by relative path inside that folder. The page object and the image objects both have to be readable for the page to appear as designed. Public read on the HTML alone leaves the images blocked.

The delete panel later shows the same key, still 58.8 KB, with last modified **21:47:00 (UTC-05:00)**. That is the copy present when the delete was denied.

---

## Static website hosting

Hosting type is **Host a static website**. The index document is `index.html`. The error document is `error.html`.

![Static website hosting with index.html and error.html](evidence/static-website-hosting.png)

The website endpoint for this bucket is:

```text
http://nextwork-website-project-cybergeorge.s3-website-us-east-1.amazonaws.com
```

That hostname is the website endpoint, and it is served over HTTP. A request for `/` resolves to the index document, `index.html`. A request for `/nextworkprojectlink1.html` resolves to the uploaded page. The index document and the uploaded page are different keys. The object list at upload contained the page and the image folder.

The banner on the hosting form states that content at this endpoint has to be publicly readable, and it points at Block Public Access. Public access is permitted on this bucket so the website objects can carry a public-read grant.

Settings and the relationship between the two keys are in [docs/website-endpoint.md](docs/website-endpoint.md).

---

## Access denied, then the rendered page

The first visit returned S3's access-denied response.

![403 Access Denied from the website endpoint](evidence/endpoint-access-denied.png)

| Field | Value |
|---|---|
| Code | `AccessDenied` |
| Message | `Access Denied` |
| Request ID | `AEF6VP57D95984QY` |

Hosting was already enabled, so the endpoint existed. The objects were still private. S3 denied the read.

Public read was then granted on the page and on the image folder. The capture below is the page after that grant. The images are loaded from the companion folder, so those image objects were readable as well.

![Rendered page with images loaded](evidence/website-rendered.png)

A request to the website endpoint after this session returned 403. The capture above is the record of the rendered page.

---

## Bucket policy

The object ACL answers who can read the page. The bucket policy answers who can delete it.

```json
{
    "Version": "2012-10-17",
    "Id": "MyBucketPolicy",
    "Statement": [
        {
            "Sid": "BucketPutDelete",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:DeleteObject",
            "Resource": "arn:aws:s3:::nextwork-website-project-cybergeorge/nextworkprojectlink1.html"
        }
    ]
}
```

| Element | Role in this statement |
|---|---|
| `Version` | Policy language `2012-10-17`. |
| `Id` | `MyBucketPolicy`. |
| `Sid` | `BucketPutDelete`. |
| `Effect` | Deny the call when the rest of the statement matches. |
| `Principal` | `*`. Every principal, including `cybergeorge` and the account that owns the bucket. |
| `Action` | `s3:DeleteObject` only. |
| `Resource` | One key: `nextworkprojectlink1.html`. |

Public read stays on the object ACL. This statement covers deletion of one key. An explicit deny overrides an allow, so the console user cannot delete that object while the statement is attached. Image objects and any other key sit outside this resource.

Statement-level detail is in [docs/access-control.md](docs/access-control.md).

---

## Delete test

`cybergeorge` selected `nextworkprojectlink1.html` and confirmed the delete. S3 rejected it.

![Delete of nextworkprojectlink1.html denied](evidence/delete-denied.png)

| Field | Value |
|---|---|
| Source | `s3://nextwork-website-project-cybergeorge` |
| Successfully deleted | 0 objects |
| Failed to delete | 1 object, 58.8 KB |
| Object | `nextworkprojectlink1.html` |
| Last modified | 17 December 2026, 21:47:00 (UTC-05:00) |
| Error | Access denied |

The page was still in the bucket after the attempt. The pass is written up in [docs/validation.md](docs/validation.md).

---

## Boundaries

Public read is what makes the website endpoint usable. Anyone who can reach a publicly readable object can fetch it. The delete deny covers `nextworkprojectlink1.html` and leaves every other key out of that statement. The website endpoint for this bucket is HTTP. The index document is `index.html`; the page that was rendered and protected is `nextworkprojectlink1.html`.

A later request to the website endpoint returned 403. These captures are the record of the session.
