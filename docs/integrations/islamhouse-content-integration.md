# IslamHouse, QuranEnc and HadeethEnc integration plan

Status: preparation started; no external religious content has been bulk-imported.

## Objective

Extend MIFASK Islamic Encyclopedia with source-preserving, multilingual content from QuranEnc, HadeethEnc and IslamHouse. Keep the existing Qur'an and classical Hadith readers intact. Treat each provider as a distinct source and content family.

## Provider interfaces verified

### QuranEnc

Base URL: `https://quranenc.com/api/v1`

Documented endpoints:
- `GET /translations/list/{language}/?localization={locale}`
- `GET /translation/sura/{translation_key}/{sura_number}`
- `GET /translation/aya/{translation_key}/{sura_number}/{aya_number}`

The language segment in the translations-list endpoint is optional as documented by QuranEnc. Confirm the exact response schema against the live API before implementing a parser.

Republication requirements:
- Do not modify, add to, or remove content from a translation.
- Clearly identify QuranEnc and the publisher.
- Display the translation version.
- Notify QuranEnc of translation notes.
- Keep translations updated to the latest published version.
- Do not place inappropriate advertising alongside translations.

### HadeethEnc

Base URL: `https://hadeethenc.com/api/v1`

The documented REST API is JSON, requires no API key, and supports language discovery, category discovery, Hadith retrieval and search. Numeric identifiers/counts may be returned as strings; clients must not assume numeric JSON types. Check HTTP status before parsing responses, including 404 responses.

Republication requirements:
- Preserve translated text faithfully and do not alter its intended meaning.
- Clearly credit HadeethEnc.com.
- Keep applicable version metadata.
- Downloaded content may be stored for offline use.
- Keep the translated Hadith freely accessible; do not put it behind a paywall.
- Do not display inappropriate advertising alongside the content.

### IslamHouse

The IslamHouse API v3 and its authentication details should be taken from the provider's current official developer documentation and/or the partner's direct instructions. Do not commit an API key, embed credentials in browser code, or assume a key found in third-party examples is authorized for this project.

Potential content families include books, articles, fatwas, audio and video. Confirm endpoint schemas, authentication, pagination, rate limits, reuse conditions and attribution with the provider before ingestion.

## Product structure

1. **Qur'an**
   - Retain the current Arabic text and existing Saheeh English translation.
   - Add a translation/language selector backed by QuranEnc's translation catalogue.
   - Preserve the provider's translation text exactly.
   - Store translation key, language, direction, publisher, version, source URL and update timestamp.
   - Keep tafsir as a separately labelled resource; do not present a translation as tafsir.

2. **Hadith**
   - Keep the existing classical collection readers and their collection/narration references.
   - Add a separate **Hadith Explanations (HadeethEnc)** library.
   - Support language selection, category navigation, search and individual Hadith detail pages.
   - Preserve Arabic/original text, translation, explanation, grading and references as separate provider fields when supplied.
   - Never infer a grading, narrator, source collection or reference that the API does not provide.

3. **Explore**
   - Add a distinct IslamHouse resources area for books, articles, fatwas, audio and video after the provider confirms API access and content reuse requirements.
   - Retain each item's author, publisher, language, category, source link and media metadata when supplied.

## Data integrity and provenance

Every imported record must retain:
- provider/source name and canonical source URL;
- provider record ID and source edition/collection where applicable;
- language and direction;
- version/revision and source update timestamp where supplied;
- import timestamp and synchronization status;
- original text without editorial alteration.

Do not merge records from different providers solely because their text or subject appears similar. Do not silently overwrite existing records. Keep provider content distinguishable from MIFASK-authored editorial material.

## Safe implementation sequence

1. Confirm live endpoint schemas and representative responses for English and Arabic.
2. Add server-side provider clients with timeouts, status validation, schema validation and caching.
3. Add provider-specific database tables or clearly namespaced records; avoid changing existing Qur'an/Hadith records.
4. Build a small test import and compare stored text byte-for-byte with provider responses.
5. Add visible source/version attribution to the reader UI.
6. Add scheduled incremental synchronization only after update semantics and rate limits are confirmed.
7. Add IslamHouse content only after receiving its current API access instructions and any required public key from the provider.

## Explicitly not done yet

- No full dataset has been downloaded or imported.
- No new API key or secret has been added.
- No existing religious text has been replaced or edited.
- No claim of scholarly review or approval is made by this integration plan.

## Primary references

- QuranEnc developer and republication information: https://quranenc.com/en/home#devs_api and https://quranenc.com/en/home/about/publishing
- HadeethEnc developer API: https://hadeethenc.com/en/api-docs
- IslamHouse developer hub: https://dev.islamiccontent.org
- Provider's API hub repository: https://github.com/IslamHouse-API/multilingual-quran-hadith-islamic-content-database-api-hub
