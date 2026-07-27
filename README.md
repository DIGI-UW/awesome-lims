# Awesome LIMS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source Laboratory Information Management Systems (LIMS), Laboratory Information Systems (LIS), and related laboratory informatics tools.

Maintained by contributors from the [OpenELIS Global](https://openelis-global.org) community. We aim for **fairness and accuracy across all projects** — corrections and additions via PR are very welcome, especially from the projects listed.

## Contents

- [Clinical & Public Health LIS](#clinical--public-health-lis)
- [General-Purpose / Analytical LIMS](#general-purpose--analytical-lims)
- [Biobanking & Specimen Management](#biobanking--specimen-management)
- [Related Tools & Standards](#related-tools--standards)
- [Resources](#resources)

## Clinical & Public Health LIS

- [OpenELIS Global](https://github.com/DIGI-UW/OpenELIS-Global-2) — Open-source LIS for clinical and public-health laboratories, used in 25+ countries. Java/Spring backend, React (Carbon Design System) frontend, native FHIR R4 (embedded HAPI), OpenHIE-aligned, Docker deployment. MPL-2.0. Digital Square Global Good and verified Digital Public Good. [Website](https://openelis-global.org) · [Docs](https://docs.openelis-global.org)
- [Bahmni](https://github.com/Bahmni) — Open-source hospital system (OpenMRS-based) that integrates SENAITE as its laboratory module via HL7. MPL-2.0 components.
- [OpenMRS](https://github.com/openmrs) — Open-source EMR platform; pairs with lab systems via FHIR (Lab on FHIR). Not itself a LIMS, but central to many lab integrations.

## General-Purpose / Analytical LIMS

- [SENAITE](https://github.com/senaite/senaite.core) — Open-source LIMS for analytical laboratories (environmental, food, industrial QC; clinical via add-ons such as senaite.patient). Python/Plone stack, worksheet-centric QC, client portal, JSON API. GPL-2.0. [Website](https://www.senaite.com)
- [Bika LIMS](https://github.com/bikalims/bika.lims) — The original open-source LIMS SENAITE forked from; still maintained for ISO/IEC 17025 laboratories. GPL-2.0. [Website](https://www.bikalims.org)
- [LabKey Server (Community)](https://github.com/LabKey/server) — Platform for scientific data management and analysis; community edition open source (Apache-2.0).

## Biobanking & Specimen Management

- [OpenSpecimen](https://github.com/krishagni/openspecimen) — Open-source biobanking LIMS for collecting, tracking, and distributing biospecimens. GPL-3.0.
- [Baobab LIMS](https://github.com/hocinebendou/bika.wine) — Bika/SENAITE-based biobanking LIMS developed for African biobanks.

## Related Tools & Standards

- [HAPI FHIR](https://github.com/hapifhir/hapi-fhir) — Java FHIR implementation used by several LIS for interoperability. Apache-2.0.
- [OpenCR](https://github.com/intrahealth/client-registry) — Open-source client registry for patient matching/dedup in health information exchanges. Apache-2.0.
- [OpenHIM](https://github.com/jembi/openhim-core-js) — Health information mediator for OpenHIE architectures. MPL-2.0.
- ASTM E1381/E1394 & HL7 v2 — the wire protocols most lab analyzers still speak; see each LIMS's interface docs.

## Resources

- [LIMSWiki](https://www.limswiki.org) — Encyclopedia of laboratory informatics, including open-source LIMS profiles.
- [OpenHIE](https://ohie.org) — Reference architecture for national health information exchange, including the lab workflow specifications.
- [Digital Square Global Goods](https://digitalsquare.org/digital-health-global-goods) — Vetted digital health tools including LIS/LIMS.
- [Digital Public Goods Alliance Registry](https://www.digitalpublicgoods.net/registry) — Verified digital public goods.

## Contributing

PRs welcome. Criteria: the project must be open source (OSI license), laboratory-informatics-related, and actively maintained (a release or meaningful commit activity within ~24 months). Descriptions must be factual and neutral — this list exists to help labs find the right tool, including when that tool isn't ours.
