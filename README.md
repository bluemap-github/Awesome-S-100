# Awesome S-100 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated guide to IHO S-100 product specifications, feature and portrayal catalogues, implementation tools, and test data.

## Contents

- [Start here](#start-here)
- [Strategy and implementation roadmap](#strategy-and-implementation-roadmap)
- [Product specifications](#product-specifications)
- [Feature and portrayal catalogues](#feature-and-portrayal-catalogues)
- [Tools and test data](#tools-and-test-data)
- [Working groups, meetings and further reading](#working-groups-meetings-and-further-reading)

## Start here

- [S-100 Universal Hydrographic Data Model](https://iho.int/en/s-100-universal-hydrographic-data-model) - Start with the common framework for describing, encoding and portraying hydrographic data.
- [IHO product specification directory](https://iho.int/en/s-100-based-product-specifications) - Find a product by its identifier or subject, and see which organization maintains its series.
- [IHO GI Registry](https://registry.iho.int/) - Open a product's edition record to find its specification, catalogues and associated files.

## Strategy and implementation roadmap

| Practical question | Where to look |
| --- | --- |
| What is the IHO working towards over the next six years? | [IHO Strategic Plan 2027–2032 and annual Work Programme](https://iho.int/en/iho-sp-wp). Start with the short overview for the six-year goals, then use the annual programme to see which activities the IHO has assigned for a given year. |
| Which products come first, and how can producers supply both S-57 and S-101 ENCs during the transition? | [S-100 Implementation Roadmap 2020–2030](https://iho.int/en/s-100-implementation-strategy). Open Annex 2 for the implementation phases, timelines and parallel chart production options. |
| How can I follow upcoming changes to an individual product? | [S-101 Project Team documents](https://iho.int/en/basic-pt-documents-4). The work plan and cumulative actions show what the team is working on. The same page links to feature catalogue, portrayal and validation issues. |

In the [July 2025 edition of Annex 2](https://iho.int/uploads/user/About%20IHO/Council/S-100_ImplementationStrategy/S-100%20Roadmap_Annex_2_v5.0_July2025.pdf), Phase 1 prioritizes route monitoring. It brings together S-101 charts, S-102 bathymetry, S-104 water levels, S-111 currents, S-124 navigational warnings and S-129 under-keel clearance management. Phase 2 turns to route planning, including protected areas (S-122) and harbour infrastructure (S-131). Use the roadmap to understand priorities and the Registry below to check which editions have been published.

## Product specifications

Selected published editions in the [IHO Document Register](https://registry.iho.int/document/list.do), checked on 8 December 2026. For the catalogue files associated with a particular edition, use the edition records below.

| Product | Subject | Published edition |
| --- | --- | --- |
| S-101 | Electronic Navigational Chart | 2.1.0 |
| S-102 | Bathymetric Surface | 3.0.0 |
| S-104 | Water Level Information for Surface Navigation | 2.0.0 |
| S-111 | Surface Currents | 2.0.0 |
| S-121 | Maritime Limits and Boundaries | 1.0.0 |
| S-122 | Marine Protected Areas | 2.0.0 |
| S-123 | Marine Radio Services | 2.0.0 |
| S-124 | Navigational Warnings | 2.0.0 |
| S-125 | Marine Aids to Navigation | 1.0.0 |
| S-127 | Marine Traffic Management | 2.0.0 |
| S-128 | Catalogue of Nautical Products | 2.0.0 |
| S-129 | Under Keel Clearance Management | 2.0.0 |
| S-130 | Polygonal Demarcations of Global Sea Areas | 2.0.0 |
| S-131 | Marine Harbour Infrastructure | 2.0.0 |
| S-201 | Aids to Navigation Information | 2.0.0 |
| S-421 | Route Plan | 1.0.0 |

The [IHO product directory](https://iho.int/en/s-100-based-product-specifications) also lists S-126 (Marine Physical Environment) and S-211 (Port Call Message Format).

## Feature and portrayal catalogues

A Feature Catalogue (FC) defines the features, attributes and relationships a product can encode. A Portrayal Catalogue (PC) supplies the rules and resources for displaying the data. Select a product specification edition, follow its source link, and use the **Feature Catalogue** and **Portrayal Catalogue** rows to download the corresponding files.

| Product | Specification edition | S-100 edition used | FC edition | PC edition | Official source |
| --- | --- | --- | --- | --- | --- |
| S-101 | 2.1.0 | 5.2.0 | 2.1.0 | 2.1.0 | [Edition record and signed catalogues](https://registry.iho.int/testbed/view.do?category=product_ID&domainS=ALL&idx=234&product_ID=S-101&statusS=ALL) |
| S-101 | 2.0.0 | 5.2.0 | 2.0.0 | 2.0.0 | [Edition record and signed catalogues](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=214&product_ID=S-101&statusS=5) |
| S-101 | 1.2.0 | 5.1.0 | 1.2.3 | 1.2.3 | [Implementation and testing edition](https://registry.iho.int/productspec/view.do?idx=203) |
| S-124 | 2.0.0 | 5.2.0 | 2.0.0 | 2.0.0 | [Edition record and signed catalogues](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=218&product_ID=S-124&statusS=5) |

For S-101 Edition 1.2.0, the Registry explicitly pairs PC 1.2.3 with FC 1.2.3. For other products, the [IHO implementation resource table](https://iho-ohi.github.io/S100Resources/) provides a starting point for locating edition records.

## Tools and test data

- [NOAA s100py](https://github.com/noaa-ocs-s100/s100py) - Python utilities with worked examples for creating S-102, S-104 and S-111 HDF5 datasets.
- GDAL product drivers - Check the [S-102](https://gdal.org/en/stable/drivers/raster/s102.html), [S-104](https://gdal.org/en/stable/drivers/raster/s104.html) and [S-111](https://gdal.org/en/stable/drivers/raster/s111.html) driver pages for supported editions and operations.
- [IHO S-100 Resources](https://iho-ohi.github.io/S100Resources/) - Use **Product Software Support** to compare viewers and production tools, and **Test Datasets** to locate samples by product.
- [IHO standards and publications](https://iho.int/iho-publications) - Look up S-158 for validation checks and S-164 for S-100 ECDIS test data. Check the product and edition a test covers before using it.

## Working groups, meetings and further reading

- [IHO Meetings and Events Calendar](https://iho.int/en/iho-meetings-and-events-calendar) - Find meeting dates and follow the relevant working group or project team.
- [IHO S-97 and related publications](https://iho.int/en/s-100-based-product-specifications) - Consult S-97 when developing a product specification and S-98 for interoperability in navigational systems.
- [IEC 63173-2 (SECOM)](https://webstore.iec.ch/en/publication/64543) - Reference for secure exchange and communication of maritime information.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for submission guidelines. When proposing a catalogue update, link the publisher's edition record and identify the product specification, FC and PC editions separately.
