# Awesome S-100 [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> IHO S-100 specifications, catalogues, tools and test data.

## Contents

- [Start here](#start-here)
- [Strategy and roadmap](#strategy-and-roadmap)
- [Product specifications](#product-specifications)
  - [Phase 1 · Route monitoring](#phase-1)
  - [Phase 2 · Route planning](#phase-2)
  - [Phase 3 · Route planning](#phase-3)
  - [Critical framework](#critical-framework)
  - [Other products](#other-products)
- [Viewers](#viewers)
- [Tools and test data](#tools-and-test-data)
- [Further reading](#further-reading)

## Start here

- [IHO product directory](https://iho.int/en/s-100-based-product-specifications) - Product names and responsible organizations.
- [IHO Geospatial Information Registry](https://registry.iho.int/) - Open **GI Registers → Product Specification** to find product editions and their feature and portrayal catalogues.

## Strategy and roadmap

- [IHO Strategic Plan 2027–2032](https://iho.int/en/iho-sp-wp) - Six-year priorities and annual work programmes.
- [S-100 Implementation Roadmap 2020–2030](https://iho.int/en/s-100-implementation-strategy) - Implementation timelines and parallel S-57/S-101 production.
- [S-101 Project Team](https://iho.int/en/basic-pt-documents-4) - Work plan, actions and catalogue issues.

## Product specifications

Phases follow [IHO Roadmap Annex 2, Table A (July 2025)](https://iho.int/uploads/user/About%20IHO/Council/S-100_ImplementationStrategy/S-100%20Roadmap_Annex_2_v5.0_July2025.pdf). Edition links lead to the official Feature Catalogue (FC) and Portrayal Catalogue (PC) records. Edition records are published releases. GitHub links lead to working materials. Checked 8 December 2026.

### Phase 1

**Route monitoring**

- **S-101** Electronic Navigational Chart
  - **Editions**
    - [Ed. 2.1.0](https://registry.iho.int/testbed/view.do?category=product_ID&domainS=ALL&idx=234&product_ID=S-101&statusS=ALL) — FC 2.1.0, PC 2.1.0 (S-100 5.2.0)
    - [Ed. 2.0.0](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=214&product_ID=S-101&statusS=5) — FC 2.0.0, PC 2.0.0 (S-100 5.2.0)
    - [Ed. 1.2.0](https://registry.iho.int/productspec/view.do?idx=203) — FC 1.2.3, PC 1.2.3 (S-100 5.1.0, testing)
  - **GitHub**
    - [Product specification](https://github.com/iho-ohi/S-101-Product-Specification-Development)
    - [Documentation and feature catalogue](https://github.com/iho-ohi/S-101-Documentation-and-FC)
    - [Portrayal catalogue](https://github.com/iho-ohi/S-101_Portrayal-Catalogue)
    - [Validation checks](https://github.com/iho-ohi/S-101-Validation)
    - [Test datasets](https://github.com/iho-ohi/S-101-Test-Datasets)
  - [S-65 conversion guidance](https://iho.int/en/standards-and-specifications)
    - [S-57 → S-101 (Annex B, for S-101 Ed. 2.1.0)](https://iho.int/uploads/user/pubs/standards/s-65/S-65%20Annex%20B_Ed%202.1.0_FINAL.pdf)
    - [S-101 → S-57 (Annex C, for implementation and testing)](https://iho.int/uploads/user/pubs/standards/s-65/S-65%20Annex%20C_Ed%201.0.0_FINAL.pdf).
- **S-102** Bathymetric Surface
  - [Ed. 3.0.0](https://registry.iho.int/productspec/view.do?idx=215&product_ID=S-102) — FC 3.0.0, PC 3.0.0 (S-100 5.2.0)
  - **GitHub**
    - [Product specification](https://github.com/iho-ohi/S-102-Product-Specification)
    - [Portrayal catalogue](https://github.com/iho-ohi/S-102-Portrayal-Catalogue)
  - [NOAA S-102 data on AWS](https://registry.opendata.aws/noaa-s102/) - Bathymetric surfaces in HDF5 for U.S. waters and the Great Lakes.
- **S-104** Water Level Information for Surface Navigation
  - [Ed. 2.0.0](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=209&product_ID=S-104&statusS=5) — FC 2.0.0, no PC for water level adjustment (S-100 5.2.0)
  - **GitHub**
    - [Product specification](https://github.com/iho-ohi/S-104-Product-Specification-Development)
    - [Working group](https://github.com/iho-ohi/TWCWG)
  - [NOAA S-104 data on AWS](https://registry.opendata.aws/noaa-s104/) - Static collection of water-level forecast tiles in HDF5.
- **S-111** Surface Currents
  - [Ed. 2.0.0](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=210&product_ID=S-111&statusS=5) — FC 2.0.0, PC 2.0.0 (S-100 5.2.0)
  - **GitHub**
    - [Product specification](https://github.com/iho-ohi/S-111-Product-Specification-Development)
    - [Working group](https://github.com/iho-ohi/TWCWG)
  - [NOAA S-111 data on AWS](https://registry.opendata.aws/noaa-s111/) - Surface-current forecast tiles in HDF5.
- **S-124** Navigational Warnings
  - [Ed. 2.0.0](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=218&product_ID=S-124&statusS=5) — FC 2.0.0, PC 2.0.0 (S-100 5.2.0)
  - [Specification on GitHub](https://github.com/iho-ohi/S-124-Product-Specification-Development)
- **S-129** Under Keel Clearance Management
  - [Ed. 2.0.0](https://registry.iho.int/productspec/view.do?category=product_ID&domainS=ALL&idx=219&product_ID=S-129&statusS=5) — FC 2.0.0, PC 2.0.0 (S-100 5.2.0)
  - **GitHub**
    - [Product specification](https://github.com/iho-ohi/S-129-Product-Specification-Development)
    - [Project team issues](https://github.com/iho-ohi/S-129-Project_Team_Workspace)

### Phase 2

**Route planning**

Includes the Phase 1 products above.

- **S-122** Marine Protected Areas (Ed. 2.0.0). [Specification](https://github.com/iho-ohi/S-122-Product-Specification-Development)
- **S-123** Marine Radio Services (Ed. 2.0.0). [Specification](https://github.com/iho-ohi/S-123-Product-Specification-Development)
- **S-125** Marine Aids to Navigation (Ed. 1.0.0). [Specification](https://github.com/iho-ohi/S-125-Product-Specification-Development)
- **S-127** Marine Traffic Management (Ed. 2.0.0). [Specification](https://github.com/iho-ohi/S-127-Product-Specification-Development)
- **S-131** Marine Harbour Infrastructure (Ed. 2.0.0). [Specification](https://github.com/iho-ohi/S-131-Product-Specification-Development)
- **S-411** Ice Information (WMO). [Draft specification](https://github.com/iho-ohi/S-411-Product-Specification)
- **S-412** Weather and Wave Hazards (WMO). [Draft specification](https://github.com/iho-ohi/S-412-Product-Specification)

### Phase 3

**Route planning**

Includes Phase 1 products. Annex 2 gives no fixed development timeline for these additional products.

- **S-126** Marine Physical Environment. [Specification](https://github.com/iho-ohi/S-126-Product-Specification-Development)
- **S-413** Marine Weather and Wave Conditions (WMO).
- **S-414** Marine Weather and Wave Observations (WMO).

- [WMO S-41X series repository](https://github.com/wmo-im/S-41X-PS)
- [Product development status](https://community.wmo.int/site/knowledge-hub/programmes-and-initiatives/marine-services/s-41x)

### Critical framework

- **IHO Geospatial Information Registry** - Reference registers for S-100 concepts and portrayal items.
- **S-98** S-100 ECDIS and Interoperability Specification. [Specification](https://github.com/iho-ohi/S-98-Product-Specification-Development)
- [S-100 Universal Hydrographic Data Model](https://iho.int/en/s-100-universal-hydrographic-data-model) - Common framework for all products. [Standard development](https://github.com/iho-ohi/S-100-Standard-Development).
  - [Published XML schemas](https://schemas.s100dev.net/)
  - [Pre-release XML schemas for review and testing](https://staging.s100dev.net/)
- **S-128** Catalogue of Nautical Products (Ed. 2.0.0). [Specification](https://github.com/iho-ohi/S-128-Product-Specification-Development)
- **S-158:xxx** Validation checks by product. [Validation development](https://github.com/iho-ohi/S-100-Validation-Checks).
- **S-164** Test data sets for S-100 ECDIS type approval. [Test datasets and manual](https://github.com/iho-ohi/S-164-Sub-Group)

### Other products

- **S-121** Maritime Limits and Boundaries (Ed. 1.0.0). [Registry record](https://registry.iho.int/productspec/view.do?idx=177&product_ID=S-121).
- **S-130** Polygonal Demarcations of Global Sea Areas (Ed. 2.0.0).
  - [Specification](https://github.com/iho-ohi/S-130-Product-Specification)
  - [Project team](https://github.com/iho-ohi/S130PT)
- **S-201** Aids to Navigation Information (Ed. 2.0.0). [IALA revision discussions](https://github.com/IALA-IGO/S-201_AtoN-Information)
- **S-211** Port Call Message Format. [IALA product page](https://www.iala.int/technical/data-modelling/iala-s-200-development-status/s-211/).
- **S-421** Route Plan (Ed. 1.0.0).
  - [IEC publication](https://webstore.iec.ch/en/publication/32931)
  - [Community Java implementation](https://github.com/ChristianDenker/s421)

## Viewers

- [OpenS100](https://github.com/S-100ExpertTeam/OpenS100) - C++ source and Windows reference viewer for S-101 ENC and S-102, S-104 and S-111 grids. Build with Visual Studio.
- [KHOA S-100 Viewer](https://github.com/S-100ExpertTeam/khoa-s100-viewer) - Windows installer, sample cells and English/Korean manuals. Opens products including S-101 and S-124. The bundled S-101 PC is 1.1.1. [Releases](https://github.com/S-100ExpertTeam/khoa-s100-viewer/releases).
- [NIWC S100Viewer and ShoreECDIS](https://github.com/iho-ohi/NIWCSoftwareTestbed) - Testbed installers and documentation. The IHO lists viewer support for S-101, S-102, S-104, S-111, S-124 and S-129. [Releases](https://github.com/iho-ohi/NIWCSoftwareTestbed/releases).
- [EncDotNet.S100](https://github.com/philliphoff/EncDotNet.S100) - Community desktop viewer for Windows, macOS and Linux. Opens exchange sets or individual files, including S-101 ENC and S-124 warnings. [Releases](https://github.com/philliphoff/EncDotNet.S100/releases).
- [NOAA Bathymetry UI](https://github.com/noaa-ocs-hydrography/noaabathymetry-ui) - Map browser for NOAA bathymetry. Select an area and download S-102 tiles (2.1, 2.2 or 3.0). [Releases](https://github.com/noaa-ocs-hydrography/noaabathymetry-ui/releases).

## Tools and test data

- [NOAA s100py](https://github.com/noaa-ocs-s100/s100py) - Python utilities and HDF5 examples for S-102, S-104 and S-111.
- GDAL drivers - [S-102](https://gdal.org/en/stable/drivers/raster/s102.html), [S-104](https://gdal.org/en/stable/drivers/raster/s104.html) and [S-111](https://gdal.org/en/stable/drivers/raster/s111.html).
- [IHO Feature Catalogue Builder](https://iho.int/en/feature-catalogue-builder) - Create feature catalogues from GI Registry content. [Toolkit issues](https://github.com/iho-ohi/S100Infrastructure/issues).
- [IHO Portrayal Catalogue Builder](https://iho.int/en/portrayal-catalogue-builder) - Build XSLT portrayal catalogues. [Toolkit issues](https://github.com/iho-ohi/S100Infrastructure/issues).
- [IHO S-100 Resources](https://iho-ohi.github.io/S100Resources/) - Software support by product and test datasets.
- [Canadian Hydrographic Service sample datasets](https://www.cartes-charts.gc.ca/data-gestion/s-100/products-services-produits-eng.html) - Download the unencrypted S-100 sample ZIP for viewer testing.
- [UKHO trial dataset test scripts (PDF)](https://assets.admiralty.co.uk/public/documents/2026-04/S-100%20trial%20data%20sets_Test%20scripts.pdf?VersionId=uB5fXpaxGf13owgqmtGCFGCqcAs9mUf_) - Follow the S-101, S-102, S-104 and S-111 checks using the UKHO trial datasets.

## Further reading

- [IHO meetings calendar](https://iho.int/en/iho-meetings-and-events-calendar) - Working group and project team meetings.
- [IHO publications](https://iho.int/iho-publications) - Standards and guidelines, including S-97 for developing product specifications.
- [IEC 63173-2 (SECOM)](https://webstore.iec.ch/en/publication/64543) - Secure communication of maritime information.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). For catalogue updates, cite the edition record and give the specification, FC and PC versions.
