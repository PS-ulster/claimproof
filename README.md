# ClaimProof

Tamper-evident photo evidence for insurance claims, built on Microsoft Azure.
COM682 Cloud Native Development, CW2 (Ulster University).

**Live site:** https://claimproofprasanga.z1.web.core.windows.net/

## What it does
A policyholder uploads photos of damage against a claim reference. A handler can view the photos, check that a photo has not been altered, edit the note, and request removal. Photos are never changed after upload.

## Architecture
| Layer | Azure service | Purpose |
|---|---|---|
| Front end | Storage static website (`$web`) | Single-page HTML app |
| File storage | Blob Storage, private container `evidence-photos` | Original photos, with a time-based retention policy |
| Metadata | Cosmos DB (serverless, NoSQL), container `evidence` | Claim ref, blob path, SHA-256, upload time, note, status |
| REST API | Four Logic Apps (Consumption) | Create, Read, Update, Delete endpoints |
| Monitoring | Azure Monitor metric alert | Emails on any failed upload run |
| CI/CD | GitHub Actions | Deploys the site on every push to `main` |

## REST endpoints (Logic Apps)
| Operation | Logic App | Method | What it does |
|---|---|---|---|
| Create | `claimproof-iups` | POST | Saves the photo to Blob Storage and the metadata to Cosmos DB |
| Read | `claimproof-rai` | GET | Returns the records for a claim with a 15-minute read-only SAS link per photo |
| Update | `claimproof-update` | POST | Edits the note and sets status `updated` (metadata only) |
| Delete | `claimproof-delete` | POST | Sets status `removal requested`; the file stays under retention |

The URLs contain access signatures, so they are not stored in this repository. The page reads them from the browser's local storage via its Connection settings panel. Edit and delete use POST with `text/plain` so the browser needs no CORS preflight.

## Security and integrity
- The browser computes a SHA-256 hash of each photo before upload; the "Verify hash" button recomputes it from the stored file.
- Blob container is private; photos are shared only through short-lived read-only SAS links.
- Time-based retention (immutable storage) prevents deletion or overwrite during the retention period.

## CI/CD
`.github/workflows/deploy.yml` runs on every push to `main` and uploads `index.html` to the `$web` container. The storage key is held in the GitHub secret `AZURE_STORAGE_KEY`.

## Use of AI
Claude (Anthropic) assisted with the implementation steps, the page code and this README. Acknowledged in the coursework declaration.
