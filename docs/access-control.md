# Access control

Two controls are in use, and they answer different questions. The object ACL decides who can read a website object. The bucket policy decides who can delete the page.

## Account

| Item | Value |
|---|---|
| Account | `515020253665` |
| Console user | `cybergeorge` |
| Region | `us-east-1` |
| Bucket | `nextwork-website-project-cybergeorge` |

`cybergeorge` is the identity in the console header for the create, the hosting change, and the delete attempt.

## Public read

New objects are private. With the objects still private, the website endpoint returned 403 and `Code: AccessDenied`. Request ID `AEF6VP57D95984QY`. Hosting was already enabled when that response was returned, so the failure was authorization on the object, not a missing endpoint.

Public access is permitted on the bucket. That is the setting the hosting form calls out: content at the website endpoint has to be publicly readable. Object ACLs are enabled, so each object can carry its own grant. Public read was granted on `nextworkprojectlink1.html` and on the image objects in `NextWork - Everyone should be in a job they love.files`.

The rendered page is the check. The HTML loaded, and the images referenced from that folder loaded with it. A public grant on the HTML alone would have left those images blocked.

The grant is broad on purpose for this site. The website endpoint has no viewer login. A browser request is anonymous, and anonymous read is what the public-read ACL allows.

## Bucket policy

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
| `Id` | `MyBucketPolicy`. An identifier for the document. |
| `Sid` | `BucketPutDelete`. An identifier for this statement. |
| `Effect` | Deny. |
| `Principal` | `*`. The deny applies to every principal. The bucket owner is included. `cybergeorge` is included. |
| `Action` | `s3:DeleteObject`. Read, list, and upload are outside this statement. |
| `Resource` | The ARN of one key. The image folder is outside this resource. |

An explicit deny overrides an identity policy that would otherwise allow `s3:DeleteObject`. That is why the console user who can open the bucket still received Access denied on this key.

The resource is a single object. Replacing the page means writing a different key, or removing this statement and then deleting this key. The statement was in effect at 21:47 (UTC-05:00), when the delete was attempted.

## What each control covers

| Capability | Page object | Image objects |
|---|---|---|
| Anonymous read, before the public grant | Denied. 403 on the endpoint. | Denied with the page. |
| Anonymous read, after the public grant | Allowed. The page rendered. | Allowed. The images loaded. |
| `s3:DeleteObject` while the bucket policy is attached | Denied for every principal. | Outside this statement. |

## Scope

The policy file in this repository is the statement that matches the delete test: one action, one key, principal `*`. It is not a full public-read policy. Public read was granted on the objects themselves.

A later request to the website endpoint returned 403. The rendered capture remains the record of the public-read result during the session.
