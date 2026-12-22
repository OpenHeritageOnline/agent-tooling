# OpenHeritage SourceDocument ingestion

Read this reference only when the requested import includes a meaningful
digital or external-only document representation. A catalog/reference Source
without documents is already a valid completed outcome.

## Decide whether to create a document

Create a SourceDocument when at least one of these exists:

- an original digital file to preserve;
- an ordered set of page images;
- PAGE XML, transcription, or structured entries tied to those pages;
- a meaningful external-only representation with evidenced rights metadata; or
- a distinct digital part that needs its own title, rights, visibility, or processing.

Do not create an empty placeholder document. Do not create one document per
page or scan unless each is genuinely an independent document. A Source may
receive documents later without changing its citation identity.

## Check what OpenHeritage already holds

Run this check before creating any document or uploading any page, including
uploads to a Source that already exists. Many cases already carry their scans,
often from a FamilySearch film.

1. **The target Source's documents.** `GET /api/sources/{sourceId}/documents`.
   Compare each document's title, `description`, `pageCount`, `hasPageImages`
   and `rights.sourceReference` / `rights.originalUrl` (they name the film,
   DGS number or URL the pages came from). For a long document read
   `GET .../page-outline` and compare `fileName`. The same film, scan set or URL
   means the images are already here: do not upload them again.
2. **The same material under another Source.** For every film, DGS number,
   image group and catalog URL your material comes from, query
   `GET /api/sources/repository-links` with the digital repository (FamilySearch
   links carry `referenceType` `dgs` and the film number as `referenceCode`;
   repeat `referenceCode` to check a batch in one request), and
   `GET /api/source-documents?q=<film number or reference>`. Check the archive
   reference as in [source-model.md](source-model.md) "Duplicate search". A hit
   under another Source is the same material: report it, never copy it.
3. **Stay inside the case.** A document under an `archive-case` Source holds
   only that case's pages. Compare your page count with the sheet or page range
   the catalog gives for the case (for example `стр. 1010-1051`) and with the
   existing documents; far more pages than the case has means you hold more
   than the case. One film, volume or compilation often holds several cases,
   povits or parishes, and one case can span several films. Split such material
   by case first, then put each case's pages under that case's own Source,
   running steps 1–2 for each. Never upload a whole film or compilation under
   one case.
4. **When the material is already here**, add only what is missing:
   - Page text goes onto the existing pages: `PUT .../pages/{pageKey}/transcription`
     with `source: htr`, `producedBy` and `"keepHumanText": true` (open to any
     signed-in member), or PAGE XML with `?keepHumanText=true`. Count 409
     `source-document.transcription-protected` as kept pages.
   - Missing pages go into the existing document only when you may edit it
     (its creator or a moderator); otherwise report them.
   - Do not create a second document for the same images.
   Upload a separate document only for a genuinely different representation (a
   new reading-room scan, clearly better images) and only after the user
   confirms; say in its `description` how it differs from the existing ones.
   Stop and ask when a match is partial or several candidates fit.
5. **Report the check**: the lookups you ran, what matched, and what you
   reused, skipped or added.

## Document metadata and rights

Current document types include `GenericDocument`, `CaseFile`, `Book`,
`Register`, `Directory`, `Index`, `Spreadsheet`, and `Table`. Select the closest
live value supported by the material; do not infer a specialized type merely
from a filename.

Create with `POST /api/sources/{sourceId}/documents` and `api:documents`:

~~~json
{
  "title": "${DOCUMENT_TITLE}",
  "description": "${DIGITAL_REPRESENTATION_AND_COMPLETENESS}",
  "documentType": "CaseFile",
  "visibility": "public",
  "rights": {
    "declarationType": "OpenLicenseOrPublicDomain",
    "sourceReference": "${EVIDENCE_FOR_DECLARATION}",
    "uploaderConfirmedResponsibility": true,
    "originalUrl": "${ORIGINAL_URL}",
    "authorOrRepository": "${RIGHTS_HOLDER_OR_REPOSITORY}",
    "license": "${VERIFIED_LICENSE_CODE}",
    "rightsNote": "${FACTUAL_NOTE}"
  }
}
~~~

Include rights values only after the user confirms them or supplies evidence.
Supported declaration types currently include `OwnWork`, `PermissionGranted`,
`OpenLicenseOrPublicDomain`, and `ExternalLinkOnly`; verify the live schema.
`license` is one code of the list photos share: `PublicDomain`, `CC0`, `NotProtectedByLaw` (official documents, folklore, news of the day), `NoKnownCopyright`, `NoCopyrightNonCommercial`, `NoCopyrightInUs`, `NoCopyrightContractual`, `NoCopyrightOtherRestrictions`; every Creative Commons licence as `Cc` + elements + version (elements `By`, `BySa`, `ByNd`, `ByNc`, `ByNcSa`, `ByNcNd`; versions `4`, `3`, `25`, `2`, `1`: `CcBy4`, `CcBySa3`, `CcByNcNd25`); `NoReuse` (in copyright, all rights reserved), `InCopyrightNonCommercial`, `InCopyrightEducational`, `UsedWithPermission`, `RightsHolderUnlocatable`, `OrphanWork`; `CopyrightNotEvaluated` (no rights stated anywhere), `Unknown` (checked but undetermined); or `Other`, named in
`licenseLabel`. Send `licenseLabel` only for `Other`; a label alone is read into
the list when it names one of its licences. Use `CopyrightNotEvaluated` when
neither the source nor the archive states any rights, and `NoKnownCopyright`
only when the holder says so. On an update, `license: ""` clears the licence.
Document visibility cannot be more public than its parent Source. Do not claim
public-domain or license status from age alone.

For an external-only representation, record the supported external URL and
rights/visibility mode from the live contract. Do not download or rehost files
when the evidence or permission supports linking only.

### Long description and table of contents

`advancedDescription` is long-form Markdown shown on the document's description
tab, the place for a table of contents, an abstract, or a finding aid. The create
request has no such field: send it afterwards with
`PATCH /api/sources/{sourceId}/documents/{documentId}`, including the document's
`currentVersion` and leaving the other fields null. Link to a page of the same
document with `[[pageKey]]`, which shows the key, or `[[pageKey|label]]`, which
shows the label (for example `[[pdf-1a2b3c4d-00007|p. 5]]`). Take page keys from
`GET .../pages` after page extraction finishes; pages derived from a PDF are
keyed `pdf-{first 8 characters of the asset ID}-{PDF page number, 5 digits}`,
which is the position in the file, not the printed page number.

## Original files and page representations

An original asset preserves the supplied document-level file, such as a PDF,
TIFF, spreadsheet, or archive. Page images support ordered viewing and
page-level XML, metadata, or transcription. They serve different purposes and
may coexist.

- Upload a document original through `/api/sources/{sourceId}/documents/{documentId}/files` when its size and type fit the live direct-upload contract.
- For large content, use a chunked upload only when the operation is present in the live Personal API for the caller. Never invent or call an unpublished session endpoint with a Personal API token.
- Hash every local input before upload. After upload, verify filename, MIME type, byte length, asset ID, and downloadable bytes or hash when available.
- Preserve originals. Normalize derivative page images separately and record the transformation.

## Ordered pages

Use stable page keys such as `001`, `002`, … in intended display order. Retain
covers, blank pages, inserts, and duplicates when they are part of the object;
record exclusions explicitly rather than silently renumbering evidence.

For each page:

1. Upload the image to `/pages/{pageKey}/image` using the multipart fields from the live schema.
2. Set localized page metadata only when evidenced.
3. Upload PAGE XML to `/pages/{pageKey}/xml` only after offline validation.
4. Checkpoint the page key, returned page ID, image/XML version IDs, sizes, and hashes.

After all pages are present, list them and reorder only when the returned order
differs from the complete intended key list. Never bulk-delete or replace pages
as part of an ordinary retry.

Uploading, reserving, reordering and deleting pages need the right to edit the
document: its creator or a moderator. An import account that did not create the
document gets 403 and must not retry; report it instead. For a document of
thousands of pages read `GET .../page-outline` (one small row per page, in
order) rather than the full page list, and pass `"returnPages": false` to
`/pages/reorder`.

## PAGE XML and derived text

Use the schema version accepted by the live endpoint. Coordinates must match
the uploaded image dimensions and remain within page bounds. Preserve Unicode,
reading order, region/line/word structure, and source-language text. Tesseract
TSV or plain text is not PAGE XML.

Before a large batch, upload one representative image/XML pair and verify:

- schema acceptance and version;
- image dimensions and coordinate bounds;
- parsed transcription text and reading order;
- correct page association; and
- absence of TSV headers or other conversion artifacts.

If PAGE XML is unavailable, page images alone are valid. Do not generate empty
XML merely to mark OCR as complete. Structured entries or manual transcriptions
are separate representations and should be added only when requested and
supported by the live Personal API.

When you send page text (`PUT .../pages/{pageKey}/transcription`), keep a
register's columns: write each row as `| cell | cell |` with every empty cell
kept, a `|---|` line under a heading row, and `\|` for a bar in the text. Write a
note that stands beside several rows (up the column, or joined by a brace) in its
column in the first of them, and only `^^` in that column in the others. Put `**` round
words the page underlines or writes larger, and give a heading between the rows
(a street, a village) a row of its own with the other cells empty. The
site draws such rows as a table and search reads the cells. Write each paragraph
of running text as one line and a word split at a line end whole.

What the source says about a page itself (its kind, the folio or sheet number
written on it, its heading, the years it covers) goes into the page's metadata
as `facts` (`PUT .../pages/{pageKey}/metadata` with `{"facts": {...}}`), not into
the text: see `openheritage-archives` for the names it accepts. A later OCR
reading of the page replaces them, so send them after any OCR you run.

## Resume and verification

Checkpoint after document creation and every successful upload. On restart:

1. Read the current SourceDocument and page list.
2. Match originals by asset ID plus filename, size, and hash where available.
3. Match pages by stable page key and current representation metadata.
4. Resume from the first absent or unverified item.
5. Stop on conflicting content instead of overwriting it.

For updates, fetch the document and include `currentVersion` where supported.
On 409, reload and reconcile. On 422, correct the payload. On 429, honor
`Retry-After`; retry a mutation only when stable upload/session identity and a
state read prove it was not already applied.

Finish by verifying the Source-to-document relationship, document type,
visibility, rights, original assets, page count/order, images, XML, and parsed
text. Report missing representations honestly. A document import can be
complete without OCR, and a Source import can be complete without any document.
