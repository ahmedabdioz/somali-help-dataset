# Somali.help Public Services Directory Dataset

**Version 1.0.0 | 31 December 2026 | Maintainer: Ahmed Saleban Abdi, Somali.help**

A small, source-labelled directory snapshot for public-information discovery in Somalia. This dataset is intended to help researchers prototype multilingual search, source-grounded retrieval, information classification and link-quality monitoring in a low-resource environment. It is a directory of information references, not a census of services or a record of actual beneficiaries.

## Dataset contents

| Measure | Count |
|---|---:|
| Directory records | 38 |
| Service information records | 20 |
| Regional information gateways | 14 |
| Organization information records | 2 |
| General information resources | 1 |
| Employment information resources | 1 |
| Normalized source groups | 27 |
| English descriptions | 38 |
| Somali descriptions | 20 |
| Missing Somali descriptions | 18 |

The original public-directory export from Somali.help contained 55 records (30 services, 3 organizations, 20 resources, 2 employment resources). Of those, 11 were excluded because substantive source-page content could not be retrieved, and 6 additional records were consolidated into overlapping entries with the same normalized URL. The remaining record IDs were preserved. Fourteen regional gateway labels are included; these do not establish local presence, actual service delivery, or political jurisdiction. This is English–Somali data with partial Somali coverage, not a complete four-language corpus. No Arabic or Af-Maay fields are included in this version.

## Files

- `somali_help_dataset.csv`: UTF-8 CSV with one row per retained public directory entry.
- `somali_help_dataset.json`: equivalent UTF-8 JSON array of records; missing values represented by null.
- `LICENSE.md`: license and scope.
- `CITATION.cff`: suggested attribution and citation metadata.
- `SHA256SUMS.txt`: checksums of the data files and documentation.

## Provenance and construction

Source: Somali.help's public directory endpoint, https://somali.help/api/directory. Snapshot date: 31 December 2026. Descriptions are original Somali.help editorial descriptions or independently generated for the project, as confirmed by its maintainer; no third-party page articles or private application data are distributed. Category labels are editorial classifications derived from the descriptions, not verified government classifications. Existing Somali descriptions have not been independently checked by a language reviewer.

All 38 distinct source URLs in the original snapshot were checked using web retrieval on the snapshot date. Content returned for 28 literal URLs, with 44 associated records. Retrieval of indexed/cached content is not proof of current HTTP availability, source accuracy, local service availability, or that each editorial claim has been independently validated. A trailing slash is removed solely to derive a stable source grouping identifier; the original source URL is preserved. A source_group_id links records sharing that normalized URL. The retained dataset has 27 source groups. Overlap between regional gateways is deliberate and not evidence of independent sources.

## Schema

| Field | Meaning |
|---|---|
| record_id | Stable record identifier retained from Somali.help |
| record_type | Type of information reference; regional gateways are labelled explicitly |
| name_en, name_so | Original English and Somali directory labels; Somali may be missing |
| category | Editorial classification based on record title and description |
| region_label | Region as recorded in the original directory, not a verified provider location |
| coverage_scope_label | Original geographic coverage label; may be missing |
| provider_name | Provider name as recorded in the source export; may be missing |
| description_en, description_so | Original directory descriptions; Somali may be missing |
| source_url | Original link to the referenced information provider |
| source_group_id | First 16 SHA-256 hexadecimal digits of the URL with its trailing slash removed |
| source_retrieval_date | Date of the web-index retrieval check, not a full record-validation date |
| source_retrieval_status | Indicates retrievable page content from a web index |
| record_verification_status | Explicit limitation of directory record validation |
| somali_text_status | Presence and independent-review status of the Somali editorial text |
| regional_scope_note | Caution for regional gateway labels |

## Intended and unsuitable uses

Appropriate: experimental bilingual information retrieval, category classification, source-grounded search, link-review workflows, training/demonstration of data engineering, and exploration of underrepresented language resources.

Inappropriate: automatic health, legal, migration, emergency, financial or eligibility decisions; determining local service availability or coverage; claiming geographic comprehensiveness or representative sampling; asserting official endorsement. Verify essential information with the corresponding provider.

A retrieval benchmark is not included: a separate human-reviewed evaluation set and relevance labels should be created before reporting model performance. Split future experiments by source_group_id (or provider) to reduce leakage. The sample is small and not balanced across domains or languages.

## Ethics and privacy

Directory metadata references public websites and information providers. No accounts, credentials, private database records, beneficiary-level data, private contact lists or external copyrighted articles are included. Public links identify sources but do not license the content of the linked websites. This release should be periodically refreshed, with new versions and an audit trail. Contact the maintainer through https://somali.help for corrections.

## License and attribution

The maintainer has approved CC BY 4.0 for Somali.help's original editorial contributions and, to the extent owned, compilation rights. Referenced provider information, names, marks, websites and third-party content are not relicensed. See LICENSE.md.

Suggested citation: Abdi, Ahmed Saleban (2026). *Somali.help Public Services Directory Dataset*, version 1.0.0. Somali.help. https://somali.help/
