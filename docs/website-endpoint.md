# Website endpoint

## Hosting settings

| Setting | Value |
|---|---|
| Bucket | `nextwork-website-project-cybergeorge` |
| Region | `us-east-1` |
| Hosting type | Host a static website |
| Index document | `index.html` |
| Error document | `error.html` |
| Endpoint | `http://nextwork-website-project-cybergeorge.s3-website-us-east-1.amazonaws.com` |

![Hosting type, index document, and error document](../evidence/static-website-hosting.png)

The endpoint hostname is `s3-website-us-east-1.amazonaws.com`. It is the website endpoint for a bucket in `us-east-1`, and it is served over HTTP. The REST hostname for the same bucket is a different name and is not what the hosting panel publishes.

## How a request is resolved

| Request path | Object S3 looks up |
|---|---|
| `/` | `index.html` |
| `/index.html` | `index.html` |
| `/nextworkprojectlink1.html` | `nextworkprojectlink1.html` |
| A path under the image folder | The image object at that key |

The index document and the uploaded page are different keys. At the time of the object-list capture, the bucket showed two entries: `nextworkprojectlink1.html` and the image folder. The page that rendered is `nextworkprojectlink1.html`. A request for `/` looks up `index.html`.

The error document field is `error.html`. The 403 capture is S3's own access-denied response, returned while the target object was private.

## Objects the page needs

| Object | Role |
|---|---|
| `nextworkprojectlink1.html` | The page. 58.8 KB. |
| `NextWork - Everyone should be in a job they love.files/` | Images referenced by relative path from that HTML. |

![Page and image folder in the object list](../evidence/objects-uploaded.png)

The browser loads the HTML, then requests each image from the folder named in the markup. Both sets of objects have to allow anonymous read. That is the condition that changed between the 403 and the rendered page.

![Rendered page with the image row loaded](../evidence/website-rendered.png)

## Timestamps

| Event | Time (UTC-05:00) |
|---|---|
| Page listed after the first upload | 17 December 2026, 21:11:24 |
| Page listed on the failed delete | 17 December 2026, 21:47:00 |

The size stayed 58.8 KB. The later timestamp is the copy the delete test targeted.

## After the session

A request to the website endpoint after the session returned 403. The endpoint above is the address from this hosting configuration. The rendered capture is the record of the page during the session.
