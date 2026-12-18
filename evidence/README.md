# Session evidence

Console captures from 17 December 2026. Read them in this order. The rendered page sits between the 403 and the delete denial.

| File | What it shows |
|---|---|
| [bucket-created.png](bucket-created.png) | `nextwork-website-project-cybergeorge` created. Object count 0. |
| [objects-uploaded.png](objects-uploaded.png) | `nextworkprojectlink1.html` at 58.8 KB, 21:11:24 (UTC-05:00), and the image folder. |
| [static-website-hosting.png](static-website-hosting.png) | Host a static website. Index document `index.html`. Error document `error.html`. Account `515020253665`, user `cybergeorge`, region N. Virginia. |
| [endpoint-access-denied.png](endpoint-access-denied.png) | 403. `Code: AccessDenied`. Request ID `AEF6VP57D95984QY`. |
| [website-rendered.png](website-rendered.png) | The page after public read, with the image row loaded. |
| [delete-denied.png](delete-denied.png) | Delete of `nextworkprojectlink1.html` failed. 0 deleted, 1 failed, Access denied. Last modified 21:47:00 (UTC-05:00). |

The website endpoint was requested again after this session and returned 403. These files are the record of the session.
