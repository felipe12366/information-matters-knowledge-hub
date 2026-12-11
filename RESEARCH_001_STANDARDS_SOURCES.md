# Research Dossier 001 — Standards & Frameworks: authoritative starting points

**Date checked:** 11 December 2026  
**Scope:** Establish a source-led starting directory for the standards/frameworks section.  
**Status:** Research seed created. URLs are candidate entry points; individual standard editions and publication records must be verified before a detailed claim is made.

## Editorial conclusion

The hub should not reproduce standards or position secondary guidance as normative. It should provide a navigation layer that directs users to the authoritative publisher or recognised framework, records jurisdiction and access conditions, and adds original plain-language explanations only where those explanations can be supported.

## Initial source register

| ID | Publisher / resource | Role | Jurisdiction | Access and handling |
|---|---|---|---|---|
| R001 | ISO 19650 series catalogue | Official standards publisher catalogue | International | Public catalogue; full standards are licensed/purchased. Never reproduce. |
| R002 | UK BIM Framework | Implementation guidance | UK | Public guidance; check document-specific dates and reuse terms. |
| R003 | NSAI | Irish national standards body | Ireland | Public entry point; verify Irish adoption and purchase/access. |
| R004 | buildingSMART International | OpenBIM standards/specifications | International | Verify current release and each specification's licence. |
| R005 | CEN | European standards organisation | Europe | Verify exact EN designation and Irish national adoption. |

The machine-readable records are stored in `data/resources.json`.

## Verified source notes from this research pass
- NSAI's Search/Buy Standards catalogue says it includes Irish Standards, adopted European Standards and adopted international standards; it also provides a way to confirm availability, latest edition and price. This makes NSAI the correct Irish catalogue starting point. (Source: https://www.nsai.ie/standards/search-buy-standards/)
- UK BIM Framework publishes a standards schedule and identifies the relevant ISO 19650 parts for its Information Management framework. Treat this as UK framework guidance and standards mapping, not as Irish legal advice. (Source: https://ukbimframework.org/standards/)
- buildingSMART's official standards server lists IFC, IDS, BCF and openCDE APIs and distinguishes final, draft and withdrawn versions. Its current listing shows IFC 4.3 ADD2 (4.3.2.0) as final and IFC 4.4 as in development. (Source: https://standards.buildingsmart.org/)
- buildingSMART's IFC page identifies IFC 4.3.2.0 as the latest official IFC version and links it to ISO 16739-1:2024. The technical documentation page states a CC BY-ND 4.0 licence for IFC materials; verify the licence on the specific asset before reuse. (Sources: https://www.buildingsmart.org/standards/bsi-standards/industry-foundation-classes/ and https://technical.buildingsmart.org/standards/ifc/)
- ISO catalogue search is retained as the authoritative publisher entry point; this research pass did not confirm an individual ISO 19650 part record or edition. Do not publish a specific edition claim from this generic search page.

## Important distinctions

1. **Normative standard vs. guidance:** ISO/EN/IS standard text and official requirements must be distinguished from implementation guidance, commentary, vendor documentation and training material.
2. **Jurisdiction:** A UK guidance document may be useful in Ireland but does not automatically establish Irish legal or contractual requirements.
3. **Edition control:** Do not write a fixed edition number into a generic landing page. Verify the live publisher record for each part before publishing a technical article.
4. **Copyright:** Link to legitimate sources. Do not upload, mirror, transcribe or redistribute licensed standards or paid publications.
5. **Vendor neutrality:** Standards and professional tasks are the navigation structure. Software products are listed separately by capability and use case.

## Recommended first content page

**“Where to find authoritative Information Management standards and guidance”**

Sections:
- How to identify the applicable standard and edition.
- ISO catalogue and national standards-body routes.
- Irish adoption and NSAI checks.
- UK BIM Framework guidance and its jurisdictional context.
- buildingSMART openBIM specifications and version control.
- How to cite sources, record edition/version and avoid using superseded documents.
- Copyright and licensed-document handling.

## Acceptance criteria for the page

- Each resource has publisher, title, type, URL, jurisdiction, access status, edition/version note, last-checked date and licensing note.
- The page distinguishes standards from guidance and open technical specifications.
- No unsupported claim that a particular edition is current unless its publisher record has been checked.
- No copyrighted standard text is reproduced.
- External links are tested immediately before public deployment.

## Next build task

Create the first standards source directory page using the five records in `data/resources.json`, with a clear warning that exact editions must be checked at the publisher record. Then begin a separate original explainer on the relationship between ISO 19650, national guidance and project-specific information management procedures.

## ISO 19650 revision watch — material finding
The ISO catalogue records checked on 11 December 2026 show:
- ISO 19650-1:2018 remains the published first edition and ISO says it was last reviewed and confirmed in 2024. ISO/DIS 19650-1 is a second-edition draft under development and is intended to replace it.
- ISO 19650-2:2018 remains the published first edition and ISO says it was last reviewed and confirmed in 2024. ISO/DIS 19650-2 is a second-edition draft under development; ISO's draft record says it is intended to replace ISO 19650-2:2018 and ISO 19650-3:2020, combining information management activities into a unified lifecycle process.
- These drafts must not be represented as published requirements. The hub should display a clear status badge and link to the ISO record, with a last-checked date.

Official records:
- https://www.iso.org/standard/19650-1
- https://www.iso.org/standard/89703.html
- https://www.iso.org/standard/19650-2
- https://www.iso.org/standard/89704.html
