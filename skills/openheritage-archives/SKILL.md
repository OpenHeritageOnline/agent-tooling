---
name: openheritage-archives
description: Search and read OpenHeritage sources, documents, files, pages, XML, table entries, repositories, collections, and exports. Sources may originate from archives, museums, libraries, publications, personal collections, websites, or other providers. Use for source discovery, record coverage, document browsing, repository holdings, and collection hierarchies. Use openheritage-source-import for generic ingestion and openheritage-newspaper-import for complete newspaper issues, and openheritage-catalog-review to review and correct existing Sources and places.
metadata:
  version: 1.12.1
---

# OpenHeritage Sources and Documents

Use the public REST API to discover provenance and document content. An
OpenHeritage source is a general provenance entity: it may represent material
from an archive, museum, library, publication, personal collection, website, or
another provider. Do not assume a source or repository is archival; inspect its
type and metadata.

## Safety and setup

- Prefer anonymous GETs. Authentication expands visibility only when policy permits.
- Separate direct source/document hits from text mentions inside entries.
- Before PUT or PATCH, fetch current state and version. Preserve fields the user did not ask to change.
- Never delete, reassign, reject, unlink, or abort without explicit intent.
- Only an upload-session owner may inspect, complete, or abort that session.
- Never use /api/admin/* or internal assistant tools.
- For Personal API mutations, follow the live OpenAPI operation and send the
  personal token only in the Authorization bearer header.

~~~bash
BASE="\${OPENHERITAGE_BASE_URL:-https://openheritage.online}"
COOKIE_JAR="\${OPENHERITAGE_COOKIE_JAR:-openheritage-cookies.txt}"
~~~

## MCP public search

For public discovery, prefer `https://openheritage.online/mcp` and its
`search_sources`, `search_documents`, and `search_repositories` tools. To find
words, names or phrases inside transcribed pages, use `search_page_text` with a
required `query` and optional `documentId`, `sourceId` and `semantic` (default
true: keyword and meaning-based matches). Each hit names its document, page
number and page key and links to `/documents/{documentId}/pages/{pageKey}`.
After a tool returns an identifier, use `resources/templates/list` and `resources/read`
for public sources, repositories, collections, documents, current pages, XML,
page images, previews, display images, and document files. Resource URIs mirror
the REST URLs below.

MCP resource reads are anonymous, expose current representations only, and
inline at most 10 MiB of binary content by default. If a resource exceeds the
limit, follow the public REST URL from the MCP error and use HTTP Range where
the endpoint supports it. Keep REST for discovery filters, entries, exports,
authenticated visibility, historical versions, and contribution workflows.

Use --get and --data-urlencode for JSON discovery. Add -b "$COOKIE_JAR" only for caller-aware visibility. Send binary responses to files rather than jq.

## Reading a source's documents

A Source holds zero or more SourceDocuments; a document holds ordered pages.
Each page may carry an image, a transcription, a contributor note and research
metadata (title, description, reference links). Read in this order and stop as
soon as you have the answer:

1. **Search first; it is cheap.** Platform search is an index lookup, far
   cheaper than reading pages, images or files. To find a name, place, date or
   phrase inside a source, call `search_page_text` (MCP) or `GET /api/search`
   with `entityTypes=page`, narrowed by `sourceId` or `documentId`, and
   `allPages=true` for every matching page rather than one per document. The
   page index covers transcriptions, PDF text layers, page notes and page
   metadata titles and descriptions. Each hit gives `documentId`, `pageKey`,
   `pageNo` and the matched passage, so you can jump straight to the page.
   Run several narrow searches (spelling variants, Cyrillic and Latin forms,
   `semantic=false` for exact words) before reading pages in sequence.
2. **List the source's documents**: `GET /api/sources/{sourceId}/documents`.
   Each SourceDocumentDto gives `title`, `documentType`, `pageCount`,
   `hasPageImages`, `hasEntries`, `entryCount` and `originalAssets`. Pick the
   document from that metadata. If `hasEntries` is true, query `/entries` with
   filters: it is structured and usually cheaper than reading pages.
3. **Read page metadata to navigate.** `GET .../pages` returns every active
   page in order with `pageNo`, `pageKey`, `metadata.title`,
   `metadata.description`, `note`, `currentImage` (size and dimensions) and a
   `transcription` without its text: `transcription` is present when the page
   has text, with its `source`, but `fullText` is empty and `zones` is empty.
   Add `?includeText=true` only when you need the text of many pages at once;
   for a long document that response runs to megabytes. Project only what you
   need instead of keeping the whole response. When `pageCount` is in the
   thousands (a box of cards can hold tens of thousands of pages), start from
   `GET .../page-outline` instead: one small row per active page in page order
   (`pageKey`, `hasImage`, `fileName`; a row's page number is its position plus
   one), then read single pages by key.

   ~~~bash
   DOC="$BASE/api/sources/$SOURCE_ID/documents/$DOCUMENT_ID"
   curl -sS "$DOC/pages" | jq '[.[] | {pageNo, pageKey,
     title: (.metadata.title // [] | map(.text) | join(" / ")),
     note: .note.text,
     hasImage: (.currentImage != null),
     hasText: (.transcription != null),
     textSource: .transcription.source}]'
   ~~~

   Page titles often name the section, year, parish or register part, so use
   them (and `pageNo`) to find the right range rather than reading every page.
4. **Read the transcription text** of the selected page:
   `GET .../pages/{pageKey}` → `transcription.fullText`, plus `zones` (text
   regions with coordinates) and `transcription.source`: `page-xml`, `ocr`,
   `pdf-text`, `htr` (handwriting recognition made elsewhere and imported
   unchecked; `transcription.producedBy` names the tool and model, such as
   Nyshporka) or `manual` (typed or corrected by a person). Treat `ocr`, `pdf-text`
   and `htr` as machine reading: a name missing there is not proof of absence.
   Use `GET .../pages/{pageKey}/xml` only when the user needs the PAGE XML itself.
   Text may hold **tables**: two or more lines like `| 1 | Іван Петренко | 2 | |`
   are a register's rows, one cell between each pair of bars, with an empty cell
   kept in its column; a `|---|` line marks the row above as column headings, and
   `\|` is a bar inside a cell. A cell holding only `^^` continues the cell above it:
   that text stands beside all those rows. Words between `**` and `**` are underlined,
   larger or bolder on the page; a row holding only such words is a heading for the rows
   after it (a street, a village), not an entry. Read a value by its column, not by its
   place in the line.
   A page's `metadata` may also carry **`facts`** about the page itself: `role` (`content`,
   `cover_front`, `cover_back`, `title_page`, `inventory_sheet`,
   `film_number_frame`, `technical_frame`, `blank`, `other`), `content` (any of
   `handwritten_text`, `printed_text`, `typewritten_text`, `form_structure`,
   `table_grid`, `photo`, `multiple_photos`, `map_or_plan`, `illustration`,
   `stamp_seal`), `pageLabel` (the folio or sheet number written on the page, as
   archives cite it), `heading`, `yearFrom`/`yearTo`. A model reading the image
   fills them and a person may correct them; the latest write stands, so check
   them against the image before you rely on them.
   `GET .../page-outline?facts=true` gives every page's facts in one small list:
   use it to find a folio, a heading or a year range in a long book.
   A page may also have **translations**, kept apart from its transcription:
   `translations` on the page lists them (`language`, `kind`: `human` or
   `machine`, `editedAt`, `stale`, `producedBy`) without their text, and
   `GET .../pages/{pageKey}/translations/{language}` returns one with its `text`
   (404 when the page has none in that language). Quote and cite the
   transcription, not a translation: a translation helps a reader, and a
   `machine` one was checked by nobody. `stale: true` means the transcription
   changed after the translation was made.
5. **Fetch an image only when text is missing or must be checked** against the
   original. Prefer `/preview` (small WebP) to see the layout, then `/display`
   (JPEG derivative; 404 means none exists, fall back to `/image`), and
   `/image` (original, possibly a large TIFF) only when full resolution is
   needed. `currentImage.fileSizeBytes` tells you the cost before you download.
   Pages without an image come from a PDF text layer; see below.
6. **Original files** (`originalAssets`, such as a PDF or an archive) are the
   most expensive read. Fetch them with HEAD first and use Range requests.

Through MCP, the same steps are `search_page_text` → resources
`source-document-pages` → `source-document-page` → `source-document-page-preview`,
`-display` or `-image`. When you cite a page to the user, link
`https://openheritage.online/{locale}/documents/{documentId}/pages/{pageKey}`,
adding `?q=<query>` to highlight the searched words.

## Sources

| Anonymous GET | Parameters | Response |
|---|---|---|
| /api/sources | query, limit; add skip for paged mode; type (book, publication, collection, other, archive-case, webpage, personal-collection or a custom lowercase slug), approvalStatus=Pending\|Approved\|Rejected, repositoryId, repeated authorId (an Author credit, not the account that created the record), onlyMine=true (the caller's own records; needs a session or token, anonymously 401), createdByUserId (records created by that account, within what you may see), visibility=public\|non-public\|private\|limited, hasDocuments, sortBy=createdAt\|updatedAt\|title\|reference (natural fund/opys/case order; sources without a reference last in both directions), sortDesc, review filters (index only; 503 with Retry-After when the index cannot answer): repeated missing=coverage-dates\|coverage-places\|place-link\|tags\|repository-reference, minMissing=1-5, hasLinks, placeId with includeDescendants, yearFrom, yearTo (coverage years), createdAfter, createdBefore, updatedAfter, updatedBefore (ISO 8601), repeated language (content language tags such as uk, la or x-ruthen; any of them), repeated tagId (classification tags from `/api/tags/tree?entityType=source`; any of them), originYearFrom, originYearTo (years the source's own origin date overlaps), facets=true (adds `facets`: per-language and per-tag counts under the other filters, null when the index cannot count), locale (author names), includeCounts=true (adds approvedPhotoCount, the source's approved photos) | SourceDto[] without skip; SourcePagedResponseDto with skip. Paged limit is 1-1000; legacy results are capped at 50. Paged rows also carry documentCount, pageCount and previewDocumentId. A filtered or searched count comes from the search index and stops at 1,000,000: `totalCountIsLowerBound: true` then means there may be more, so page until a short page instead of trusting the total. A value a filter does not know returns 400 `validation_failed` naming the parameter in `errors`; a parameter *name* the API does not know is ignored, so check names against `/api/openapi.json` |
| /api/sources/repository-links | repeated referenceCode (up to 100, any matches), url, repeated repositoryId, referenceType, limit (1-100 per code) | SourceRepositoryLinkLookupDto[]; 400 `validation_failed` without a code or url, over 100 codes or a bad limit |
| /api/sources/{id} | Source GUID; locale | SourceDto or 404/visibility error |

List and detail responses fill `repositoryLinks[].repositoryName`/`repositoryShortName` for repositories you may see, and `authorCredits[].displayName`/`kind`/`placeName`, so there is no need to look each one up.

A Source's detail (`/api/sources/{id}`) carries its title and descriptions in every language: `title` is the original title's text and `descriptions` the original and human versions, while `titleVersions` and `descriptionVersions` give each version with its kind — `{ "uk": { "text": "…", "kind": "original" }, "en": { "text": "…", "kind": "human" } }`. List rows carry only `title` and `descriptions`. `inferred: true` marks a language guessed for a text saved before versions (the title's is the first entry of `languages`, else `uk`). Editing that text in the same language keeps the guess; only a person who knows the language should send `"inferred": false` on the version to confirm it; `kind: machine` is an unreviewed machine translation, never a person's. Quote the original when citing a Source, and say which language a translation is in. `languages` stays the language of the material itself, not of its title.

Author authority records are separate from holding repositories. Discover them with `/api/authors?query=...`, read `/api/authors/{id}` (its `externalIdentifiers` carry Wikidata, VIAF and ISNI ids with their URLs), and use one or more returned UUIDs as repeated `authorId` filters. `/api/authors/{id}/overview?locale=` sums up the author's visible works: source, map, photo and scanned-page counts, credit roles, five-year periods, canonical places, repositories, related authors and the first six sources by date as slim rows; it is cached for a few minutes. Repeated authors use OR semantics and combine with every other source filter.

For authorized creation of catalog-only Sources, repository references,
coverage, and optional SourceDocuments, original files, pages, or PAGE XML, use
`openheritage-source-import`.

For complete newspaper issue preparation, organization authority creation,
automated year collections, issue cataloguing, and ordered image/PAGE XML
uploads, use `openheritage-newspaper-import`. For a standalone newspaper
clipping represented as a PhotoAsset, use `openheritage-photos`.

~~~bash
curl -sS --get "$BASE/api/sources" \
  --data-urlencode "query=metric books Kyiv" \
  --data-urlencode "hasDocuments=true" \
  --data-urlencode "skip=0" \
  --data-urlencode "limit=25" \
  --data-urlencode "sortBy=updatedAt" \
  --data-urlencode "sortDesc=true" | jq .
~~~

## Ukrainian archival call numbers (Фонд–Опис–Справа)

Treat `Фонд 1 Опис 2 Справа 3` (often written `Ф. 1, Оп. 2, Спр. 3` or `1-2-3`) as a **repository-scoped archival reference**, not a global identifier. The same triple may occur in many archives, branches, or revised inventories. Never identify an archive, a source, or a person from a bare `1-2-3`.

1. Keep the supplied wording and every suffix: `спр. 3а`, volume (`т.`), and sheet/page (`арк.`) can distinguish a different unit. Do not drop leading zeroes or silently convert `01-02-003` to `1-2-3`.
2. First establish the holding archive: ask for or use its official name/acronym and city or branch (for example, `ЦДІАК, Київ`). Search `/api/repositories?query=...`, inspect the returned repository, and retain its UUID as `REPOSITORY_ID`. If several repositories match, ask the user to choose; do not search all of them.
3. Try the exact reference-code lookup within that repository. It is an exact stored-value match, so begin with the form the user supplied; if it fails, make only a few deliberate format variants such as `1-2-3` and `Ф. 1, Оп. 2, Спр. 3`, one request at a time. Do not generate a formatting permutation crawl.
4. For each result, follow its `sourceId` with `/api/sources/{sourceId}` and verify the returned repository link, call number, title, dates, locality, and record type. Report it as a possible match until those details agree with the user's case.
5. If no exact code is stored, use `/api/repositories/{REPOSITORY_ID}/sources?query=` with a meaningful textual discriminator such as locality, parish, record type, or year. Avoid broad numeric searches such as `1 2 3`: they are noisy and do not prove a match.

~~~bash
# First find the actual holding archive; keep its UUID, not just its acronym.
curl -sS --get "$BASE/api/repositories" \
  --data-urlencode "query=ЦДІАК Київ" \
  --data-urlencode "limit=10" | jq .

# Exact, archive-scoped lookup for фонд 1, опис 2, справа 3.
curl -sS --get "$BASE/api/sources/repository-links" \
  --data-urlencode "repositoryId=$REPOSITORY_ID" \
  --data-urlencode "referenceCode=1-2-3" \
  --data-urlencode "limit=10" | jq .

# Inspect a candidate before presenting it as the requested archival unit.
curl -sS "$BASE/api/sources/$SOURCE_ID" | jq .

# Only after the exact lookup fails, narrow a repository-local fallback by meaning.
curl -sS --get "$BASE/api/repositories/$REPOSITORY_ID/sources" \
  --data-urlencode "query=метрична книга Київ 1897" \
  --data-urlencode "page=0" \
  --data-urlencode "pageSize=25" | jq .
~~~

## Documents

Cross-source discovery:

| Anonymous GET | Parameters | Response |
|---|---|---|
| /api/source-documents | q, skip, limit 1-100, onlyMine=true, createdByUserId, documentType=GenericDocument\|CaseFile\|Book\|Register\|Directory\|Index\|Spreadsheet\|Table, status=Active\|Deleted, hasPageImages, hasEntries, sourceId, effectiveVisibility=public\|non-public\|private\|limited, sortBy=createdAt\|title, sortDesc | DocumentSearchPagedResponseDto; an unknown filter value is 400 `validation_failed` |
| /api/source-documents/{documentId} | Document GUID | SourceDocumentDto or 403/404 |

Source-scoped reads:

| Anonymous read | Parameters | Response |
|---|---|---|
| GET /api/sources/{sourceId}/documents | Source GUID | SourceDocumentDto[] |
| GET /api/sources/{sourceId}/documents/{documentId} | Source and document GUIDs | SourceDocumentDto |
| HEAD /api/sources/{sourceId}/documents/{documentId}/files/{assetId} | IDs | Content-Length, Content-Type, Accept-Ranges, optional ETag |
| GET /api/sources/{sourceId}/documents/{documentId}/files/{assetId} | IDs; optional single Range: bytes=start-end | Original file; 200 or 206, 416 for invalid range |

~~~bash
curl -sS --get "$BASE/api/source-documents" \
  --data-urlencode "q=revision lists" \
  --data-urlencode "hasEntries=true" \
  --data-urlencode "skip=0" \
  --data-urlencode "limit=25" | jq .

curl -sS -L \
  -H "Range: bytes=0-1048575" \
  "$BASE/api/sources/$SOURCE_ID/documents/$DOCUMENT_ID/files/$ASSET_ID" \
  -o document-part.bin
~~~

Visibility is evaluated for the source and document. A 403 means the record exists but is inaccessible; a 404 can also conceal inaccessible content.

## Pages, XML, and entries

Use the base path /api/sources/{sourceId}/documents/{documentId}.

| Anonymous GET | Parameters | Response |
|---|---|---|
| /pages | Optional includeText=true (the text of every page; large) | DocumentPageDto[], transcription text left out by default |
| /page-outline | Optional facts=true (adds each page's facts) | PageOutlineRowDto[] in page order: pageKey, hasImage, fileName, imageRotation, and facts when asked. Use it for documents of thousands of pages |
| /pages/{pageKey} | Page key | DocumentPageDto, with `translations` (no text) when the page has any |
| /pages/{pageKey}/translations/{language} | Page key; an interface language tag such as uk, en, pl | PageTranslationDto: language, text, kind (human or machine), editedAt, stale, producedBy; 404 when there is none |
| /pages/{pageKey}/image | Optional versionId; optional single Range header | Original page image, 200/206 |
| /pages/number/{pageNo}/preview | One-based page number | WebP preview |
| /pages/{pageKey}/preview | Page key; optional r=90, 180 or 270 | WebP preview, upright unless r names the turn. Pass the page's `imageRotation` as r when it is not 0 |
| /pages/{pageKey}/display | Page key | JPEG display derivative; 404 means fall back to /image |
| /pages/{pageKey}/xml | Optional versionId | application/xml |
| /entries | page, pageSize; repeated sort=column:asc|desc; repeated filter=column:pattern | DocumentEntryPagedResponseDto |

Entry filters combine with AND. Unquoted patterns are regex searches; wrap the pattern in double quotes for an exact value. Multiple sorts apply in order.

~~~bash
DOC="$BASE/api/sources/$SOURCE_ID/documents/$DOCUMENT_ID"
curl -sS "$DOC/pages" | jq .
curl -sS "$DOC/pages/$PAGE_KEY/display" -o page.jpg
curl -sS "$DOC/pages/$PAGE_KEY/xml" -o page.xml
curl -sS --get "$DOC/entries" \
  --data-urlencode "page=1" \
  --data-urlencode "pageSize=50" \
  --data-urlencode "sort=entryNo:asc" \
  --data-urlencode 'filter=surname:"Petrenko"' | jq .
~~~

The path form /pages/{pageKey}/xml/{versionId} is authenticated; do not present it as an anonymous endpoint.

### Pages from a PDF text layer

When an uploaded PDF has a text layer, each PDF page becomes a document page with **no image**:
`currentImage` is `null`, `sourceAssetId` names the PDF original asset, `assetPageNo` is the
one-based page inside that PDF, and `transcription.source` is `pdf-text`. Such page keys look like
`pdf-{first 8 hex digits of the asset id}-{page, 5 digits}`. The `/image`, `/preview` and `/display`
endpoints return 404 for these pages; read the text from the page's transcription, and fetch the PDF
itself from `/files/{sourceAssetId}` (single Range requests are supported). A browser opens it at
the page with the `#page={assetPageNo}` fragment. A PDF without a text layer produces no pages.

### Searching page text

Page transcriptions (from PAGE XML uploads, from `PUT /pages/{pageKey}/transcription`, and
from the text layer of uploaded PDFs), page notes and page titles are indexed for search within
seconds of being saved. Hits from a PDF text layer carry `transcriptionSource: "pdf-text"`.
Search them through the global search endpoint with `entityTypes=page`:

~~~bash
curl -sS --get "$BASE/api/search" \
  --data-urlencode "q=Петренко" \
  --data-urlencode "entityTypes=page" \
  --data-urlencode "documentId=$DOCUMENT_ID" \
  --data-urlencode "allPages=true" | jq '.hits[].page'
~~~

Page hits carry `page.documentId`, `page.pageKey`, `page.pageNo` and the matched
passage in `highlights.text`. Without `allPages=true`, global search returns one
hit per document (its best-matching page); with it, one hit per matching page.
Link a reader to `/documents/{documentId}/pages/{pageKey}?q=<query>` to open the
page with the searched words marked.

## Repositories

| Anonymous GET | Parameters | Response |
|---|---|---|
| /api/repositories | query (matches the name, the short name and other-language names), limit; add skip for paged mode; type, visibility, country, onlyMine, sortBy, sortDesc | RepositoryDto[] or RepositoryPagedResponseDto |
| /api/repositories/selectable | query, limit | Repositories visible for source linking |
| /api/repositories/{id} | Repository GUID | RepositoryDto; `profile` holds the optional facts an archive page shows: other-language names, founding year, kind, locality, reading-room hours, copy-request note and holdings as the archive states them (all optional) |
| /api/repositories/selectable/{id} | Repository GUID | Selectable RepositoryDto |
| /api/repositories/{id}/sources | query, page zero-based, pageSize 1-100, sortBy, sortDirection=asc|desc | RepositorySourceReferenceListResponseDto; items carry referenceCode, url and referenceType, and totalCount counts only sources the caller may see |
| /api/repositories/{id}/summary | Repository GUID | RepositorySummaryDto: public sources, pages scanned, fonds, first and last year, transcribed and scanned source counts, the ten largest fonds. Served from a cache and rebuilt in the background; `ready` is false until the first build |
| /api/repositories/{id}/collections | parentId (a collection GUID of the repository), limit | RepositoryCollectionNodeListDto: child fonds or opys with source counts and years |
| /api/repositories/{id}/collections/{collectionId}/cases | limit | RepositoryCaseListDto: the first public sources of the collection |
| /api/repositories/{id}/sources/export/csv | Repository GUID | text/csv |
| /api/repositories/{id}/sources/export/jsonl | Repository GUID | newline-delimited JSON |

~~~bash
curl -sS --get "$BASE/api/repositories/$REPOSITORY_ID/sources" \
  --data-urlencode "query=parish" \
  --data-urlencode "page=0" \
  --data-urlencode "pageSize=50" | jq .
curl -sS "$BASE/api/repositories/$REPOSITORY_ID/sources/export/csv" \
  -o repository-sources.csv
~~~

## Collections

| Anonymous GET | Parameters | Response |
|---|---|---|
| /api/collections | query, parentCollectionId, onlyMine, visibility, origin, contains=maps (only collections holding historical maps, themselves or in a collection below), sortBy, sortDirection, page, pageSize 1-100, locale (orders a Title sort by that language's titles) | CollectionListResponse; each item carries `sourceCount`, `mapCount` and `childCollectionCount` |
| /api/collections/{id} | Collection GUID, locale | CollectionDetailsDto with parentCollectionChain and the automation's author and repository names |
| /api/collections/{id}/sources | query, page, pageSize 1-100; view=rows with group=case\|year\|place and locale for slim rows | CollectionSourceMembersResponse (`rows` for view=rows) |
| /api/collections/{id}/stats | Collection GUID | CollectionStatsDto: visible sources and child collections, year span, repositories, scanned pages. Public figures are counted in the background and can lag an edit; `pending: true` means not counted yet (counts 0, no years) |
| /api/collections/{id}/children | scope=Direct|Descendants, query, page, pageSize 1-100, locale | CollectionListResponse |
| /api/collections/by-source/{sourceId} | page, pageSize 1-100 | Collections containing an accessible source |
| /api/collections/by-map/{mapId} | page, pageSize 1-100 | Collections containing an accessible historical map, with their path |
| /api/collections/{id}/map-sheets | Collection GUID | CollectionMapSheetsResponse: every visible map of the collection and of the collections below it (`mapId`, `title`, `dateExpression`, `footprint` as longitude and latitude pairs, empty until the map is georeferenced), `placedCount`, and `truncated` past 5,000 sheets |
| /api/maps?collectionId={id} | sortBy=Title\|Date\|CreatedAt\|UpdatedAt, sortDirection, page, pageSize 1-100, locale | MapListResponseDto: the maps directly in the collection |
| /api/maps | query, yearFrom, yearTo, kind (repeatable: map, town-plan, land-plan, aerial, satellite; a map nobody classified is found under map; ignored with `collectionId`), sortBy, sortDirection, page, pageSize 1-100, locale | MapListResponseDto; each item carries its `kind`, null when not classified |
| /api/maps/in-view?collectionId={id} | west, south, east, north, zoom, year, picked (repeated map GUID, at most 20, latest first) | The ready sheets of the collection (and of those below it) reaching into the view, one for each place: `items` the chosen ones (the picked map, else the closest to `year`, else the latest), at most 40, best last; `alternatives` the other maps of those places, each naming the chosen one in `sharesPlaceWith`; `places` how many places there are, `total` how many sheets. Without `collectionId` the answer lists single maps (`q` filters by title, `take` 1-100, `kind` narrows to kinds and may repeat, `matching` counts the matches, `kinds` how many the view has of each kind) and its `collections` names the collections whose sheets reach into the view, with `yearFrom` and `yearTo` |

A map collection is an ordinary collection whose members are historical maps: the sheets of a survey, with sub-collections for its editions. `hasMaps` on a collection's details says it holds maps itself or below.

Visibility values are Public, Unlisted, Private. Origin values are Manual, Imported, SystemGenerated. Sort by CreatedAt, UpdatedAt, Title, or ItemCount; direction is Ascending or Descending. Titles sort with numbers compared as numbers ("Fund 127" before "Fund 1000"). Slim rows in `group=case` follow the reference code in the same natural order; `year` and `place` put rows without a year or place last. Collection lists name no owner accounts. Supplying parentCollectionId, including an empty value, activates parent filtering.

onlyMine requires an authenticated identity; it never exposes another caller's private repository or collection.

~~~bash
curl -sS --get "$BASE/api/collections/$COLLECTION_ID/children" \
  --data-urlencode "scope=Descendants" \
  --data-urlencode "page=1" \
  --data-urlencode "pageSize=25" | jq .
~~~

## Record coverage by place

Answer "which records survive for this place, and when" with the coverage endpoints, which read the
source availability index (it fills a moment after a source is saved). Selections take 1-20
repeated `placeId` (catalog place UUIDs from `/api/canonical-places?query=`), optional repeated
`facet=root:value` (prefix `!` to exclude, for example `record-kind:census`) and
`includePossible=true|false` (sources whose locations only name the place).

| Endpoint | Parameters | Returns |
|---|---|---|
| /api/source-coverage/matrix | placeId..., facet..., includePossible | SourceCoverageMatrixDto: `decades`, one row per record kind (`code`, `counts` per decade, `before`, `after`, `undated`, `total`), `decadeTotals`, `distinctTotal`, `places` (per place `key`, `count`, `minYear`, `maxYear`, `kindCount`). Every number counts distinct sources; a source spanning decades counts in each decade but once in a row total. Cached for a minute |
| /api/source-coverage/summary | placeId..., facet..., includePossible | Linked/possible totals, open-ended buckets and the facet vocabulary (record-kind names per language) |
| /api/source-coverage/results | placeId..., repeated year (a decade is ten values) or bucket=before|after|undated, optional group=record-kind:... (omit for every kind), page, pageSize 1-100 | SourceCoverageResultsDto; items carry `firstYear`/`lastYear` clipped to the selected years, `pageCount`, `documentCount`, `digitised`, `hasEntries`; page 1 adds `placeCounts` |
| /api/source-coverage/suggested-places | limit 1-12 | Catalog places with the most public coverage |
| POST /api/source-coverage/export/csv | JSON: placeIds, locations, facets, includePossible, years or bucket or allFiniteYears | text/csv |

An empty matrix cell means nothing is catalogued yet, not that the records were lost. A 503 means
the index is rebuilding; retry after the `Retry-After` seconds.

The same data is the people-facing metrical books catalogue at `/{locale}/sources/coverage`. When a
user asks where to find metrical books, parish registers or other records for a village, link it:
`?placeId={uuid}` (repeatable) opens a catalog place, and `?q={settlement name}` types the name into
its place search and chooses the place when the catalog has exactly one match. The short links
`/metrical-books/{settlement}` and `/catalog/{settlement}` redirect there with `q` set.

```bash
curl -sS --get "$BASE/api/source-coverage/matrix" \
  --data-urlencode "placeId=$PLACE_ID" | jq '{decades, rows: [.rows[] | {code, total}], distinctTotal}'
```

## Rate limits and request pacing

- Keep one archive request in flight. Fetch pages, entries, files, and exports sequentially; never crawl or prefetch an entire repository, collection, or document.
- Searches are cheap: prefer several narrow `search_page_text` or `/api/search` calls to reading a document page by page.
- Use the narrowest filters and smallest practical page. Download a file, page image, XML, CSV, or JSONL only after the user selects it; reuse the response instead of re-downloading it.
- On 429, stop issuing calls. Honor Retry-After or a server-provided delay; otherwise use full-jitter backoff with ceilings of 1, 2, then 4 seconds and make at most three retries.
- Do not automatically retry 409 or 422. Retry a mutation after 429 only with the original idempotency/session identifier and explicit user intent; never retry an unkeyed mutation.
- A 429 during login may be an account lockout. Do not retry credentials; wait for the server-directed delay or ask the user to retry later.

## Authenticated contributions

Use `openheritage-source-import` for generic Source and SourceDocument creation,
including Source-only catalog/reference records with no digital files. The
summary below identifies available contribution areas but is not an import
workflow.

Prefer a personal API token for operations published in
`$BASE/api/openapi/v1.json`. Send it as `Authorization: Bearer
$OPENHERITAGE_API_TOKEN`, never in the URL, and verify each operation's
`x-api-required-scopes`. For a protected workflow that specifically requires a
browser-compatible session, set OPENHERITAGE_USERNAME and
OPENHERITAGE_PASSWORD, POST JSON fields username and password to
/api/users/login-password, save the response cookie, reuse it with the cookie
jar, and verify GET /api/users/me before mutation.

- Sources: POST /api/sources; PATCH /api/sources/{id} with `version` and only the fields to change (preferred), PUT to replace the whole Source (arrays left out are cleared), DELETE /api/sources/{id}. Approval/rejection requires moderator access; a non-moderator's change to an Approved or Rejected Source returns it to Pending. Besides the creator and moderators, any signed-in member may correct a `public` `archive-case` Source that is Pending or Approved, without changing its type or visibility; to review and correct Sources and places for a member, use `openheritage-catalog-review`.
- Coverage locations (and author locations, `PUT /api/authors/{id}` `locations`) keep the place name as the record writes it in `name`, with `canonicalPlaceId` when a gazetteer place is proven. A name that cannot be matched yet may join the shared "Places to match" queue: send `unresolved` `{area?, reason: ambiguous|vanished|renamed|other, candidates?: [placeId], note?}` on that location. Reads return its `unresolvedPlaceId`; send it back (or leave it out — the stored entry is kept while the name stays the same). A moderator's match later sets `canonicalPlaceId` and keeps `name` unchanged.
- Documents: POST under a source; PATCH or DELETE a document; add/remove original files; report documents. Before creating a document or uploading pages, check the Source's documents and the same film, DGS number or URL under other Sources, and keep a case Source's document to that one case: see `openheritage-source-import`, "Check what OpenHeritage already holds". Pages already here get their missing text, not a second copy.
- Pages: upload images/XML, complete upload sessions, reserve pages, reorder pages, or bulk-delete only with explicit intent. These change the document's page set and are allowed to the document's creator and to moderators only; anyone else gets 403. Notes and transcriptions (`PUT .../note`, `PUT .../transcription`) stay open to signed-in members.
- `PUT .../pages/{pageKey}/transcription` takes `{"fullText", "zones"?, "source"?, "producedBy"?, "keepHumanText"?}`. `source` is `manual` (the default: text a person typed or checked) or `htr` for machine handwriting recognition made elsewhere and not checked, which requires `producedBy: {"tool": "...", "model": "..."}` (model optional). Never send machine output as `manual`. With `"keepHumanText": true` a page whose text outranks yours stays as it is and the answer is 409 `source-document.transcription-protected`: typed text outranks PAGE XML, and both outrank machine text. `POST .../pages/{pageKey}/xml?keepHumanText=true` (and `.../xml/complete?keepHumanText=true`) does the same for PAGE XML. Use the flag whenever you import text in bulk onto existing pages, and count 409s as kept pages, not failures. Write a table as one `| cell | cell |` line per row with every empty cell kept (`|---|` under a heading row, `\|` for a bar in the text): the site draws it as a table and search reads its cells.
- `PUT .../pages/{pageKey}/translations/{language}` takes `{"text", "kind"?, "producedBy"?}` and stores the page's text in that language beside its transcription, which it never changes. Allowed to a signed-in member who may view the document; `language` is one of the site's interface languages (uk, en, de, es, fr, it, hu, pl, pt, ro, sk, tr, cs, kk, ka, he) and never Russian. `kind` is `human` (the default: a person translated or checked it) or `machine` for a model's translation nobody checked, which requires `producedBy: {"tool": "...", "model": "..."}` (model optional). Never send your own or another model's translation as `human`. A `machine` write never replaces a person's translation: the answer is then 409 `page_translation_protected`, and the page keeps what it had. Translate what the page says and add nothing; keep names in the target language's script without modernising them (Joannes → Йоаннес, not Іван), with the original spelling in brackets after the first mention; keep a table row for row and cell for cell. `DELETE` on the same address removes a translation and is for the document's editors and the author of a person's translation; do it only when the user asks.
- The platform's own model translates a page on request, when an administrator has turned machine translation on (`GET /api/configuration` → `machineTranslation.enabled`): `POST /api/translations/document-page/{pageId}/transcription/{language}` with the page's `id` (not its key) answers 200 with `status: "ready"` when the page already has a translation in that language (a person's, or a model's of the transcription as it is now) and 202 with `status: "pending"` while the model works; then `GET` the same address every few seconds until it is `ready` or `failed` (a dense page is translated part by part and may take minutes). Read the result with `GET .../pages/{pageKey}/translations/{language}`: it is stored as `machine`. A page without a transcription is 404; 422 `translation_too_long` means the page is too long for the model, and a failed attempt with `failureCode: "table-changed"` means the model's answer broke a table and was not kept. Ask once per page and language, do not ask in bulk for a whole document, and prefer writing your own checked translation with the `PUT` above when the user wants quality. It is free and limited to 60 requests an hour.
- Someone who may edit the document (its owner, or a sources moderator) may instead have a paid cloud model translate the page, at the cost of the platform's OCR budget: send the body `{"provider":"<id>","model":"<model>"}` with the same `POST`, where the provider is one `GET /api/ocr/providers` lists with the `text` capability (its `defaultModel` when you name no model), and poll with `GET ...?provider=<id>&model=<model>`. A personal API token needs the documents scope for it. Do this only when the user asks for a paid translation of particular pages; a paid engine's translation replaces the free model's, never a person's. 403 `translation_engine_forbidden` means the user may not spend on this document, 503 `translation_engine_unavailable` that the provider has no key or budget now. A failed attempt with `failureCode: "answer-lost"` may have been charged: tell the user and ask before trying again. With the user's own key (`"apiKey"` in the body, only when they give it to you for this call) the translation comes back with the request, for pages of up to four parts.
- Before a paid OCR run, estimate it and try one page. `POST .../ocr/estimate` (a document) and `POST .../pages/{pageKey}/ocr/estimate` (one page) take the same body as the run, read nothing and cost nothing: they answer `pages`, `skipped` and, for each `imageSize` (`minimum`, `low`, `medium`, `high`, `max`), the pixels sent, `costPerPage` and `totalCost` in `currency`, and for one page `existingAttemptId` when it was already read that way. Omit `imageSize` for the default (`defaultSize`). To find the size a document needs, read one typical page at two sizes with `"compareOnly": true`, which adds a result to `GET .../pages/{pageKey}/ocr/attempts` and leaves the page's text, facts and translation as they are; compare the texts with the scan, then run the document with the cheaper size that reads as well. Each size is a separate paid reading: tell the user the total cost and get their agreement before reading a whole document.
- An OCR run can ask for the read pages' translation too: add `"translateTo": "<language>"` to the body of `POST .../ocr` (a document) or `POST .../pages/{pageKey}/ocr` (one page), while machine translation is on. Each page read is then translated from its present transcription (a person's text included) once its reading is applied; a reading with no text is not translated, and nothing is read again because of it. A whole document or a list of `pageKeys` is translated only by the run's own cloud model (name a provider with the `text` capability and the platform's key), paid from the OCR budget; otherwise the run is refused with 400 and the reason. A single page falls back to the platform's free model. A run with the user's own key ignores `translateTo`: ask for that page's translation afterwards with the key, as above. Ask for it only when the user wants translations.
- `PUT .../pages/{pageKey}/metadata` takes `{"title"?: [{"language", "text"}], "description"?: [{"language", "text", "format"}], "referenceLinks"?: [...], "facts"?: {"role"?, "content"?: [...], "pageLabel"?, "heading"?, "yearFrom"?, "yearTo"?}}`. Each member sent replaces what the page has and a member left out stays as it is, so `{"facts": {...}}` alone corrects a page's facts without touching its titles. `facts` is replaced as a whole (send every fact that should stay; `{}` clears them), with the names listed above. A later reading of the page by a model replaces facts too, whoever wrote them. Allowed to whoever may edit the document. An unknown name, a label over 40 or a heading over 160 characters, years outside 1000–2100 or a range that runs backwards is 400 `validation_failed`, and so is a request with no member at all.
- A new page key is placed among the pages by key, numbers counting as numbers (`2` before `10`, `1-2` before `10-2`); a key sorting after the last page's key goes last. To declare an order instead, `POST .../pages/reserve` with `{"pageKeys": [...], "placement": "AtEnd"}` creates the new pages after the last one in the order listed, then upload their images in any order; `"checkOnly": true` only reports which listed keys the document already has (deleted pages keep their keys for good).
- A page scanned on its side is turned, not re-uploaded: `POST .../pages/rotate` with `{"pageKeys": [...], "quarterTurns": 1}` (1 right, -1 left, 2 upside down) adds to each page's rotation, reported as `imageRotation` (0, 90, 180, 270) on the page and in the outline. The image file, `/image`, `/display` and PAGE XML coordinates stay as uploaded; viewers turn the picture. The call is not repeatable: sent twice it turns twice, so after a lost answer read `imageRotation` instead of retrying. OCR reads a turned page as shown; to read turned pages again, run document OCR with `"pageKeys": [...]` (pages already read the same way at their present rotation are not read or charged again).
- To split a document (one film roll holding several archive cases), `POST .../pages/move` with `{"pageKeys": [...], "targetDocumentId": "..."}` moves at most 5,000 pages per request to the end of another document, under any source; create the target document first (POST under its source) when it is new. You need edit rights on both. The answer lists the pages' keys in the target (`targetPageKeys`; a key the target already used gets a suffix such as `0003-2`). Transcriptions and OCR attempts go with the pages; sending the same request again after a lost answer finishes the move without duplicating pages. `GET .../pages/{pageKey}/moved-to` on the old document says where a moved page is now.
- `PUT .../pages/reorder` takes every active page key in the wanted order; send `"returnPages": false` unless you need the full page list back. `POST .../pages/bulk-delete` is a soft delete: the pages keep their files, text and old numbers, and `POST .../pages/restore` with the same `pageKeys` puts them back where they were (keys that are active again are skipped). A 409 means another request is renumbering the document's pages: nothing was changed, wait a moment and send the same request again.
- Multipart uploads: create POST /api/source-documents/uploads; PUT numbered application/octet-stream parts starting at 1; complete or abort. Reuse the session and upload every part before completion.
- Repositories and collections: create/update only owned or authorized records; link/unlink sources and child collections explicitly.
- Collection titles and descriptions are multilingual: reads return `titleVersions` and `descriptionVersions` (`{tag: {text, kind: original|human|machine, by?, from?, inferred?}}`, the original first) beside `title`, `description` and the known `originalTitle`/`originalDescription`. On create or PUT, send versions with exactly one `original` (any BCP 47 tag; the API accepts Russian, as the original or as a human version beside another original — the interface and machine translation never create Russian translations) or the language → text fields with `originalTitle`/`originalDescription` naming the real original language — never key a title `uk` when it is not Ukrainian. Versions win when both are sent. A PUT that leaves out `originalTitle`, `originalDescription`, `description` or the versions, or sends an empty `title`, keeps what is stored; an empty `descriptionVersions` clears the description. Only moderators move a settled original.
- Several sources into one collection: POST /api/collections/{id}/sources with `{"sourceIds": [...]}` (at most 500); the response lists `added`, `alreadyPresent` and `notFound`.
- A historical map's kind: `kind` in POST /api/maps and PUT /api/maps/{id} is one of map, town-plan, land-plan, aerial, satellite. Left out of an update it keeps the stored kind; an empty text clears it; another word is a 422.
- Historical maps into a collection: POST /api/collections/{id}/maps with `{"mapIds": [...]}` (at most 500 per request; the same `added`, `alreadyPresent`, `notFound` answer); DELETE /api/collections/{id}/maps/{mapId} takes one out. A map may sit in several collections. Put every edition of a series under one root collection and group editions (reprints, a later revision) in sub-collections of it, so the root's index map and "whole series" overlay take them all in.
- CSV of sources (signed in): POST /api/sources/export/csv with `{"sourceIds": [...]}`, or with the /api/sources filters (query, type, approvalStatus, repositoryId, visibility, hasDocuments, authorIds, hasLocationName, hasCoordinates, hasCanonicalPlace, hasNoLocation, the review filters, sortBy, sortDesc) and no ids; at most 5,000 rows.

For reads, correct malformed parameters on 400, authenticate only when needed on 401, skip the inaccessible resource on 403, verify IDs and visibility on 404, and honor rate limits on 429. Record the 403 and continue with other accessible resources; do not treat it as a reason to stop the whole search, evidence that the record is absent, or permission to bypass access controls. Do not repeatedly retry the denied resource without a relevant change in access. On mutation 409, re-fetch and reconcile versions; on 422, correct validation. Logout when finished.
