---
title: "Improved OpenMRS DHIS2 Integration"
description: "Google Summer of Code 2020 Project — Final Report"
---

## Google Summer of Code 2020 Project — Final Report

![](/assets/img/thoughts/improved-openmrs-dhis2-integration/01.webp)

- **Project Title:** Improved OpenMRS DHIS2 Integration
- **Primary mentor:** [Akshika Wijesundara](https://www.linkedin.com/in/akshika/)
- **Backup mentor:** [Sai Sandeep Mutyala](https://www.linkedin.com/in/sai-sandeep-mutyala/)
- **Student:** [Jayasanka Weerasinghe](https://www.linkedin.com/in/jayasanka-sack/)
- **Project Link: **[GSoC 2020 : Improved OpenMRS DHIS2 Integration](https://wiki.openmrs.org/display/projects/GSoC+2020+%3A+Improved+OpenMRS+DHIS2+Integration)

## Overview

DHIS is a world-known open-source software platform for reporting, analysis, and dissemination of data for all health programs. OpenMRS DHIS2 integration is a crucial requirement in the COVID-19 pandemic, HIV, and other diseases. Many OpenMRS implementing partners have developed short-term solutions to DHIS2 integration, but the need for a robust solution is critical. The purpose of this project is to provide an extensible way for OpenMRS DHIS2 integration to help implementers prepare for and respond to the need for quality data in COVID-19 pandemic and future ones.

## Objectives

1. Gather requirements by communicating with the teams who have currently deployed the OpenMRS to understand the problems using the current DHIS2 Integration module — *COMPLETED*
2. Upgrade the module to work with the latest version of the DHIS2 data model — *COMPLETED*

## Contributions

**Repository:**

[openmrs/openmrs-module-dhisreport](https://github.com/openmrs/openmrs-module-dhisreport)

**Pull Requests:**

[openmrs/openmrs-module-dhisreport](https://github.com/openmrs/openmrs-module-dhisreport/pulls)

**Issues:**

[OpenMRS-ADX-DHIS Reporting Module :OpenMRS Issues](https://issues.openmrs.org/browse/DRM-64)

**Talk Threads:**

[GSoC 2020 | Improvement to OpenMRS DHIS2 Integration](https://talk.openmrs.org/t/gsoc-2020-improvement-to-openmrs-dhis2-integration/27380)

[GSoC 2020: Improving OpenMRS DHIS2 Integration](https://talk.openmrs.org/t/gsoc-2020-improving-openmrs-dhis2-integration/28623)

[Support ADX disaggregations with DHIS2 Reporting Module](https://talk.openmrs.org/t/support-adx-disaggregations-with-dhis2-reporting-module/29154)

[GSoC 2020: Improving OpenMRS DHIS2 Integration - Requirement gathering](https://talk.openmrs.org/t/gsoc-2020-improving-openmrs-dhis2-integration-requirement-gathering/28378)

[How to create a report with disaggregated data?](https://talk.openmrs.org/t/how-to-create-a-report-with-disaggregated-data/29392)

**Other talk threads:**

[Search results for '@jayasanka' - OpenMRS Talk](https://talk.openmrs.org/search)

## Weekly Blog Posts

**Community Bonding Period:**

[Get Set! Ready! Code!](https://medium.com/@jayasanka_sack/get-set-ready-code-efd7cc4cbe1a)

**Week 1:**

[Code is on Fire. Literally & Figuratively!](https://medium.com/@jayasanka_sack/code-is-on-fire-literally-figuratively-dc1d3db4078b)

**Week 2:**

[Don’t just sit there. Do something. The answers will follow.](https://medium.com/@jayasanka_sack/dont-just-sit-there-do-something-the-answers-will-follow-193f7411e206)

**Week 3:**

[To understand something, visualize it!](https://medium.com/@jayasanka_sack/to-understand-something-visualize-it-39f641baf678)

**Week 4:**

[Taming the beast](https://medium.com/@jayasanka_sack/taming-the-beast-4c7722997a67)

**Week 5:**

[To commit or not to commit](https://medium.com/@jayasanka_sack/to-commit-or-not-to-commit-e40c5f77869c)

**Week 6:**

[The Breakup](https://medium.com/@jayasanka_sack/the-breakup-f0db46659b71)

**Week 7:**

[The Blueprint](https://medium.com/@jayasanka_sack/the-blueprint-184e23be9363)

**Week 8:**

[This is the better one. It’s identical.](https://medium.com/@jayasanka_sack/this-is-the-better-one-its-identical-43fceb99db0)

**Week 9:**

[Sam’s Patrol is not Sam’s Patrol!](https://medium.com/@jayasanka_sack/sams-patrol-is-not-sam-s-patrol-a0502026ba31)

**Week 10:**

[How did my keyboard save lives during the COVID-19 Pandemic?](https://medium.com/@jayasanka_sack/how-did-my-keyboard-save-lives-during-the-covid-19-pandemic-9eca015f8172)

**Week 11:**

[Comparison between OpenMRS DHIS2 integrations](https://medium.com/@jayasanka_sack/comparison-between-openmrs-dhis2-integrations-9742272bb8b6)

## Resources

- [Progress thread](https://talk.openmrs.org/t/gsoc-2020-improving-openmrs-dhis2-integration/28623)
- [Project’s wiki page](https://wiki.openmrs.org/display/projects/GSoC+2020+%3A+Improved+OpenMRS+DHIS2+Integration)
- [COVID-19 Public Health Response — Improving OMRS to DHIS2 Integration](https://wiki.openmrs.org/display/projects/Improving+OMRS+to+DHIS2+Integration)
- [COVID-Squad notes](https://notes.openmrs.org/covidsquad2020)
- [Demo of the work done so far](https://drive.google.com/file/d/15MwS5km_z_MDjmeQuMyRyTj4D2AVDooN/view)
- [ADX specification](https://ihe.net/uploadedFiles/Documents/QRPH/IHE_QRPH_Suppl_ADX.pdf)
- [ADX-HIV content profile](https://ihe.net/uploadedFiles/Documents/QRPH/IHE_QRPH_Suppl_ADX-HIV.pdfhttps://medium.com/@jayasanka_sack/comparison-between-openmrs-dhis2-integrations-9742272bb8b6)
- [Dive into DHIS2 Integration work: What’s done, and gaps to know](https://docs.google.com/presentation/d/1QkyaN9L14fu_iSjURZ5F4hlDj7viz6ufQtaKfLwN9kw/edit?usp=sharing)
- [Comparison between the DHIS2 Connector Module, DHIS2 Reporting Module branches, and UgandaEMR approach](https://medium.com/@jayasanka_sack/comparison-between-openmrs-dhis2-integrations-9742272bb8b6)
- [Summary: Comparison between OpenMRS DHIS2 integrations](https://docs.google.com/presentation/d/16-20-UgZLnU2KuMps2HXMzu9ZEmdIRVWmY1qXz-pOG4/edit?usp=sharing)
- [Summary: Reconcile DHIS2 Reporting module branches](https://docs.google.com/presentation/d/1IdN2mo1acBKrBDV3cIGCNpy0__lQldQbgn9ZCO1lrJ4/edit?usp=sharing)

## Future Work

1. **Reconcile DHIS2 Reporting module branches**
To make the module available in production, the `adx` and `adx-disaggregations` branches should be merged to master to ensure the module has the following,
- Use CODE values instead of UIDs
- Use DHIS2 friendly terms at the dataset level
- Define a standard set of concepts/terms to use
- Import datasets using a connected DHIS2 instance
- Support multiple Period Types
- Map OMRS locations with DHIS2 Organisation Unit codes
2. **Develop the UI using Micro Frontends**
3. **Add custom SQL Queries support**
4. **Add Export functionality (export SQL-mapped dataset from the module)**
5. **Push data to DHIS2 automatically**
6. **Store multiple DHIS2 connections**

## Final Words

I can proudly say that GSoC is one of the turning points of my life! I have not only improved my programming skills but also developed my soft skills such as communication skills and presentation skills. I found an amazing community at OpenMRS. I had to work with people around the world, which led me to build a great network. Moreover, I’m so happy for being able to contribute to the world to save lives during the COVID-19 pandemic through this project.

I would like to thank my mentor [Akshika Wijesundara](https://www.linkedin.com/in/akshika/) from Open University, UK, for guidance and support. He was truly a great inspiration for me. I am also very grateful to [Grace Potma](https://www.linkedin.com/in/gracepotma/), the Director of Product at OpenMRS, [Ian Bacher](https://www.linkedin.com/in/ian-bacher-933598176/) from Brown University, USA, [Daniel Kayiwa](https://talk.openmrs.org/u/dkayiwa/summary) from Makerere University, UG, and [Jennifer Antilla](https://www.linkedin.com/in/jennifer-antilla-4689754/), the Director of Community at OpenMRs for always being there for me. I also like to thank my backup mentor, [Sai Sandeep Mutyala](https://www.linkedin.com/in/sai-sandeep-mutyala/), and [Suthagar Kailayapathy](https://www.linkedin.com/in/ksuthagar/), the GSoC org admin of OpenMRS for supporting and helping me to point the project in the right direction. I must mention my deep sense of appreciation for the OpenMRS community, for being quite supportive throughout this time. A special thanks go to [Ruwan Yatawara](https://www.linkedin.com/in/ruwan-yatawara/) who has been mentoring me since 2017 after selecting me as a WSO2 scholarship student. He groomed me to be sound professionals and made working with him an interesting and memorable experience. And finally, thanks to Google, for providing me this wonderful opportunity!
